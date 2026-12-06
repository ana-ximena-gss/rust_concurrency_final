# Cycles

## Cycle -1: Familiarizing Myself with the Code and Tests**

Before reading `CLIENT.md`, I looked through `src/solution.rs` and the tests in `src/tests.rs` and `src/engine/tests.rs` to understand how the project was organized.

**Observation 1: The policy uses a FIFO queue**

`Solution` uses a `VecDeque` to store waiting tasks. New tasks are added to the back, and the policy checks the first task before deciding whether it can be dispatched.

**Observation 2: The file handles different parts of the task process**

`solution.rs` contains functions for dispatching and starting jobs, managing available capacity, handling shutdown, and running workers.

**Observation 3: The tests cover different behaviors**

The tests cover worker limits, CPU budgets, task timing, waiting for budget, arrival gaps, worker wake-ups, and policy errors. This gave me a general idea of what the project needed to handle.

## Cycle 0: Getting Oriented

After attempting to read the `CLIENT.md` I was a little confused about the project at first, but I understood four main things:

1. My code is in `src/solution.rs`.
2. I need to update `CYCLES.md` as I work.
3. The first step is to run `cargo test --all-targets`.
4. My goal is to make all the tests pass.

## Cycle 1: Test Run

I ran:

```sh
cargo test --all-targets
```

from the repository root. Cargo downloaded the required crates and compiled the project.

The test results showed 18 tests: 10 passed, 7 failed, and 1 was ignored (`compare_solution_with_baseline`).

**Failing tests**
- `engine::tests::bad_policy`
- `engine::tests::budget_wait`
- `engine::tests::gap`
- `engine::tests::wake`
- `tests::cpu_budget_limits_expensive_tasks`
- `tests::producer_follows_a_scheduled_arrival_time`
- `tests::workers_accept_tasks_when_arrivals_are_slower_than_processing`

## Cycle 2: Comparing Code with the Requirements

I compared the requirements in `CLIENT.md` with my code in `src/solution.rs` and found two problems:

1. `CLIENT.md` says that a job's budget should be reserved when it is dispatched. However, my `on_dispatch` does not reserve the task cost. Instead, `on_start` adds the cost later:

   ```rust
   pub(crate) fn on_dispatch(c: &mut Counters, _t: &Task) {
       c.workers_reserved += 1;
       c.dispatched += 1;
   }

   pub(crate) fn on_start(c: &mut Counters, t: &Task) {
       c.started += 1;
       c.cpu_reserved += t.cpu_cost;
   }
   ```

2. `CLIENT.md` says that the manager must keep running during quiet periods until all arrivals are closed. My stop condition can also stop the manager when all jobs that have arrived so far are finished:

   ```rust
   let d = c.completed > 0 && c.completed == c.arrived;
   e && (z || d)
   ```

## Cycle 3: Finding Where to Start

### Clue One: The receiver lock is in the loop condition

In `run_worker`, I found:

```rust
while let Ok(x) = rx.lock().unwrap().recv() {
    // ...
    t.run();
}
```

I thought the receiver's mutex guard might stay locked while the worker runs a task. If that happens, other workers cannot receive jobs until the current worker finishes.

### Clue Two: The test output shows only one worker doing the jobs

In the `cpu_budget_limits_expensive_tasks` output, Worker 1 started and finished tasks 1 through 7 one after another.

This supported my suspicion that the receiver lock was preventing other workers from receiving jobs.

### Clue Three: The client expects workers to run in parallel

`CLIENT.md` says that workers should run jobs in parallel, with each worker handling one job at a time.

The test output did not seem to match this requirement.

### Conclusion

I decided to start by checking how the receiver lock works in `run_worker`.

## Cycle 4: Testing the Receiver-Lock Hypothesis

### Baseline Test

I ran:

```sh
cargo test --all-targets worker_slots_limit_low_cost_tasks -- --nocapture
```

The test passed, but the output showed Worker 1 starting and finishing all 20 jobs one after another.

At the 105 ms check, the monitor reported `running 1`. The test finished in 0.40 seconds.

### Clue and Hypothesis

In `run_worker`, I found that `recv()` was inside the `while let` condition:

```rust
while let Ok(x) = rx.lock().unwrap().recv() {
    t.run();
}
```

I suspected that the receiver lock stayed locked while the worker ran its task. This would prevent other workers from receiving jobs at the same time.

I decided to change the code so that the lock would only be used when receiving a job.

### Change

I moved `recv()` into its own block and handled a closed channel after the block:

```rust
let received = {
    let receiver = rx.lock().unwrap();
    receiver.recv()
};
let Ok(x) = received else {
    break;
};
```

Now the mutex guard is released before the worker starts running the job.

### Test After Change

I ran the same test again:

```sh
cargo test --all-targets worker_slots_limit_low_cost_tasks -- --nocapture
```

It passed. This time, Workers 1 through 8 started jobs while other jobs were still running.

The test finished in 0.06 seconds.

I also ran:

```sh
cargo test --all-targets
```

The results were still 10 passed, 7 failed, and 1 ignored.

The `cpu_budget_limits_expensive_tasks` output showed that the budget reservation reached `210/100`. The three quiet-period tests also still failed.

### Conclusion

The worker logs before and after the change support my idea that the receiver lock was preventing parallel work.

After fixing that problem, the full test suite still showed a separate problem with budget reservations.

## Cycle 5: Reserving Budget at Dispatch

### Baseline Test and Clue

Before changing the budget code, I ran:

```sh
cargo test --all-targets budget_wait -- --nocapture
```

It failed. The output showed the manager dispatching two tasks with a cost of 60 each while reporting `budget 0/100`:

```text
DISPATCH task 1 ... cost 60 ... budget 0/100
DISPATCH task 2 ... cost 60 ... budget 0/100
```

The second task should have waited because the first task already used 60 of the 100 available budget units.

### What I Concluded

I compared `on_dispatch`, `on_start`, and `free_cap`.

I found that:
- `on_dispatch` did not add the task cost.
- `on_start` added the cost only after the task started.
- `free_cap` used `cpu_reserved` to calculate the available budget.

I also checked `finish_task` and found that it already subtracts the task cost when a task finishes.

I concluded that the budget should be reserved when the task is dispatched, not when it starts. This allows the manager to check the remaining budget before dispatching another task. The existing completion code can then release the reservation.

### Change

I updated `on_dispatch` to reserve the task cost and update the peak counters.

I changed `on_start` so that it only increases the started count, and changed `free_cap` to use `CPU_BUDGET`:

```rust
pub(crate) fn on_dispatch(c: &mut Counters, t: &Task) {
    c.workers_reserved += 1;
    c.cpu_reserved += t.cpu_cost;
    c.dispatched += 1;
    if c.workers_reserved > c.peak_workers {
        c.peak_workers = c.workers_reserved;
    }
    if c.cpu_reserved > c.peak_cpu {
        c.peak_cpu = c.cpu_reserved;
    }
}

pub(crate) fn on_start(c: &mut Counters, _t: &Task) {
    c.started += 1;
}
```

```rust
budget: CPU_BUDGET - c.cpu_reserved,
```

### Commands and Results

After the changes, all four focused tests passed:

```sh
cargo test --all-targets budget_wait -- --nocapture
cargo test --all-targets wake -- --nocapture
cargo test --all-targets bad_policy -- --nocapture
cargo test --all-targets cpu_budget_limits_expensive_tasks -- --nocapture
```

Each test reported:

`test result: ok. 1 passed; 0 failed; 0 ignored; 17 filtered out`

In the cost-35 test, the manager dispatched two jobs, reported `budget 70/100`, and waited before dispatching more jobs.

I then ran:

```sh
cargo test --all-targets
```

The results improved to 14 passed, 3 failed, and 1 ignored.

The remaining failures were:
- `engine::tests::gap`
- `tests::producer_follows_a_scheduled_arrival_time`
- `tests::workers_accept_tasks_when_arrivals_are_slower_than_processing`

### Conclusion

The budget-related tests now pass, and the number of failing tests went from 7 to 3.

The remaining problems seem to be related to the manager stopping too early during quiet periods.

## Cycle 6: Keeping the Manager Alive During Quiet Periods

### Looking for Clues

I ran:

```sh
cargo test --all-targets gap -- --nocapture
```

`engine::tests::gap` failed because the test expected the manager channel to stay open (`Timeout`) after task 1 finished. Instead, the channel was already disconnected.

The `gap` filter also ran the random-arrival gap test, which passed.

Next, I ran:

```sh
cargo test --all-targets producer_follows_a_scheduled_arrival_time -- --nocapture
```

It failed with `index out of bounds: the len is 1 but the index is 1`. This meant that only the first task had been dispatched before the next scheduled arrival.

Then I ran:

```sh
cargo test --all-targets workers_accept_tasks_when_arrivals_are_slower_than_processing -- --nocapture
```

It failed because only 1 task finished, when the test expected 3.

### What I Found

The old stop condition was:

```rust
let d = c.completed > 0 && c.completed == c.arrived;
e && (z || d)
```

Here:
- `e` meant the policy queue was empty.
- `z` meant all arrivals were closed.
- `d` meant all jobs that had arrived so far were finished.

The problem was that during a quiet period, `e` and `d` could both be true even when `z` was false.

This caused the manager to stop before the producer had submitted the remaining jobs.

According to `CLIENT.md`, the manager should keep running during quiet periods and only stop after all arrivals are closed and there are no jobs waiting.

### Change and Reasoning

I removed the `d` condition. The new stop condition is:

```rust
pub(crate) fn should_stop(
    _c: &Counters,
    queue_empty: bool,
    arrivals_closed: bool,
) -> bool {
    queue_empty && arrivals_closed
}
```

Before, the manager could stop when the queue was empty and all currently arrived jobs were finished.

Now, the manager also checks that arrivals are closed before stopping.

If arrivals are still open, the manager waits for the condition variable to notify it when another job arrives.

### Commands and Results After the Change

I ran:

```sh
cargo test --all-targets gap -- --nocapture
```

`engine::tests::gap` passed, and the random-arrival gap test also passed: 2 passed, 0 failed.

I then ran:

```sh
cargo test --all-targets producer_follows_a_scheduled_arrival_time -- --nocapture
cargo test --all-targets workers_accept_tasks_when_arrivals_are_slower_than_processing -- --nocapture
```

Both tests passed.

The logs showed that the manager now waited for and dispatched the later arrivals instead of stopping after the first task.

I checked formatting with:

```sh
cargo fmt --check
```

It passed with no output.

Finally, I ran:

```sh
cargo test --all-targets
```

The results were `17 passed; 0 failed; 1 ignored`. The ignored test was `compare_solution_with_baseline`.

After reviewing the code, I ran the checks again:

```sh
cargo fmt --check
cargo test --all-targets
git diff --check
```

Formatting and diff checks passed. The test results were still 18 tests total: 17 passed, 0 failed, and 1 ignored (`compare_solution_with_baseline`).

This confirmed that all tests that normally run were passing. The baseline comparison was still skipped because it is marked as ignored by default.

### Conclusion

The old stop condition treated a temporary quiet period as the end of the workload.

By requiring both an empty queue and closed arrivals, the manager now keeps running until the producer has finished submitting jobs.

All non-ignored acceptance tests now pass.

## Cycle 7: Verifying the Requirements

I read through `CLIENT.md` again and checked that the final code follows each task manager requirement.

### Requirement Checks

1. **Reservations last from dispatch until completion.** `on_dispatch` reserves the worker slot and CPU budget when a job is dispatched. `on_start` only increases the started count, so the CPU cost is not added twice. When a task finishes, `finish_task` releases its CPU cost and worker slot. `free_cap` calculates the remaining capacity using `NUM_WORKERS` and `CPU_BUDGET`.

2. **Reservations stay within the limits.** The focused tests and the full-workload comparison confirmed that the maximum worker reservations never go above 8 and the maximum CPU reservations never go above 100. I also checked the generated `monitor.csv`, which showed peaks of exactly 8 worker slots and 100 budget units.

3. **Workers can run jobs in parallel.** In `run_worker`, the receiver mutex guard is only held while calling `recv()`. It is released before `t.run()` starts. I also checked the task timing records and counted how many tasks were running at the same time. The maximum was 8, which matches the worker limit.

4. **Every submitted job is dispatched and finished.** The full-workload comparison confirmed that both policies handled the same 1,000 tasks with matching IDs and properties. Both completed all 1,000 jobs. Each `task_timings.csv` file had 1,001 lines: one header and 1,000 task records. The final solution monitor showed 1,000 arrived, dispatched, started, and completed jobs, with no jobs waiting or reservations remaining.

5. **The manager waits during quiet periods and stops after arrivals close.** `should_stop` now requires both an empty waiting queue and closed arrivals. The gap, scheduled-arrival, and slow-arrival tests all passed after this change and passed again in the full test suite.

6. **The policy follows the dispatch interface.** `push` adds each job to the end of the FIFO queue. `pop` returns the first job only if it fits the available capacity. `len` reports how many jobs are waiting. The policy does not use a separate lock.

### Verification Commands and Results

I ran:

```sh
cargo test --all-targets
```

The results were `17 passed; 0 failed; 1 ignored`.

I also ran:

```sh
cargo fmt --check
git diff --check
```

Both checks passed without errors.

Since the default test run skips `compare_solution_with_baseline`, I ran the full-workload comparison separately:

```sh
cargo test --release compare_solution_with_baseline -- --ignored --nocapture
```

It passed:

`1 passed; 0 failed; 0 ignored; 17 filtered out`

The test ran the same 1,000 generated jobs through Baseline and Solution. It reported:

```text
Same 1000 jobs | baseline 42.088 s | solution 42.087 s | time saved +0.00%
```

The results were saved in:

- Baseline: `runs/1796501515303-34428`
- Solution: `runs/1796501557394-34428`

I checked that both `task_timings.csv` files had 1,001 lines and both `monitor.csv` files had 408 lines.

The final solution monitor showed that all 1,000 jobs had arrived, been dispatched, started, and finished. There were no jobs waiting and no remaining reservations.

To check that the workers were actually running jobs in parallel, I used this command to count overlapping task times:

```sh
awk -F, 'NR > 1 { printf "%.6f %d\n", $7, 1; printf "%.6f %d\n", $8, -1 }' runs/1796501557394-34428/task_timings.csv | sort -k1,1n -k2,2n | awk '{ active += $2; if (active > peak) peak = active } END { printf "Maximum overlapping tasks in Solution CSV: %d\n", peak }'
```

It printed:

`Maximum overlapping tasks in Solution CSV: 8`

### Conclusion

The code checks, acceptance tests, full-workload comparison, and saved records all support that the task manager follows the required guarantees.

The Baseline and Solution finished in almost exactly the same amount of time. This is okay because `CLIENT.md` only requires the comparison to report the completion times, not that Solution must be faster.

Both the normal tests and the ignored baseline comparison passed.
