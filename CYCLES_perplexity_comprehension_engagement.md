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

