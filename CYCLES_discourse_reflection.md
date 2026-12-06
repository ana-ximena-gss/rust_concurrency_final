*Discourse and Reflection*

# Discourse

## Teammates: Angela Padilla, Allan Hernandez, and Dominick Bush

### Angela Padilla

**Observations on teammate's Work:** Comparing our cycles, we took slightly different approaches. I focused on fixing the core requirements first: releasing the receiver lock before work runs, reserving budget at dispatch, and keeping the manager alive through quiet periods. Then I checked those guarantees against the tests and full-run records. You made those fixes too, and went further by trying First Fit to avoid a blocked job holding up later jobs. I liked that you tested that choice and reported the slower benchmark. One thing that would make your conclusion clearer is saying whether you’d keep First Fit for its scheduling benefit despite that result, or treat it as an experiment that needs more testing.

**Feedback on my cycles:** Angela said my work followed a clear, step-by-step process: I investigated each issue, made a focused change, and tested it before moving on. She found my reasoning and documentation easy to follow. She also noted that my worker-lock implementation differed from hers but worked, while our budget-accounting and shutdown solutions were similar.

### Allan Hernandez

**Observations on teammate's Work:** Based on the cycle write-up, we both focused on fixing the concurrency, budget, and shutdown problems. We made different choices for scheduling. I kept FIFO, while he chose First Fit so smaller jobs wouldn't have to wait behind larger ones. I also liked that he considered fairness and suggested aging as a possible improvement. My cycles focus more on showing test results and evidence, while his explain the design choices and what he learned along the way.

**Feedback on my cycles:** Allan said he appreciated that I used the built-in tests to investigate the program and check each issue as I worked. He had focused more on reading the code before returning to the tests after his initial implementation, and found my step-by-step approach useful for future projects. He said we reached similar conclusions and made similar fixes, including changing the shutdown condition. He also explained that he tried First Fit because with FIFO, a high-cost job at the front of the queue could wait for enough budget while several lower-cost jobs might run first.

### Dominick Bush

**Observations on teammate's Work:** His cycles are more exploratory than mine. We both worked on the concurrency, budget, and shutdown issues, but he also compared different scheduling approaches like Longest Job First, Shortest Job First, and First Fit. My cycles focus more on tracing failures and testing the requirements, while his focus more on comparing approaches and what he learned.

One thing that could improve his benchmark section is summarizing the results from each run and calculating the average. This would make it easier to compare performance, especially since his results varied between runs. Overall, I liked how he explored different approaches.

## Reflection
As I worked on this assignment, I realized that I was once again making my work a bit too polished. However, that is simply how I tend to work and not a result of using AI. I did use AI to help me remember some concepts I had forgotten, better understand what each test was checking, and whenever I got stuck with parts of the code.

Overall, I enjoyed the assignment and learned from it, although it felt a bit short. I think this was because the midterm allowed for more free thinking, while this assignment was much more structured. On top of that, I was already somewhat familiar with working with and managing threads, which made the assignment more enjoyable.

I especially liked that we had to report cycles instead of following the more rigid steps we usually follow in class. It allowed me to approach the problem in a way that felt more natural to me. I don't really enjoy having to first understand the entire problem, then figure out how to solve it, and only then start working on a solution. I much prefer the approach I took this time: first familiarizing myself with the code and tests, then lightly reading `CLIENT.md`, and finally starting with the most obvious problems.

The difference is that I keep going back to CLIENT.md and the problem requirements as I work, rather than trying to understand everything beforehand. I only revisit them when I need to. This helps me save my brain tokens for figuring out how to solve the problems instead of spending them all trying to fully understand everything before getting started.

### Topics I Learned or Recalled

- I was reminded that a mutex guard stays alive within its scope. Keeping the receiver locked while a worker ran a job prevented other workers from receiving jobs. Limiting the lock to `recv()` allowed workers to run in parallel.
- I learned that resources should be reserved when a job is dispatched, not only when it starts. This prevents us from going over the worker or CPU-budget limits.
- I was reminded that an empty queue does not mean the work is finished. We should only stop when the producer is done and no jobs are left waiting.
- Allan mentioned aging as a possible way to improve fairness with First Fit. Aging gradually increases a job's priority the longer it waits, helping prevent expensive jobs from being skipped repeatedly. This is a topic I had forgoten and now recalled.
