Welcome to the agentevalrun wiki!

The page has five sections:

Reliability by task type: pass@3 and pass^3 side by side for each kind of task, with a line marking the 80% needed for L3. It shows why “succeeds every time” is the honest measure.
Why runs failed: failed runs grouped by cause. Before the fix, most come from the missing cost center. After it, the top cause is the agent reporting success before provisioning finished, and the next fix is listed.
Every task, every run: all 30 tasks with three dots each, filterable to show only flaky or always-failing tasks. Hover over a dot to see why that run failed.
Can we trust the grader?: how often the AI reviewer agrees with two engineers on each rubric item. One item scores too low, so it goes back to human grading. That item is also the top failure cause, which links the two sections.
Sandbox vs production: test results compared with real agent traffic, plus a note explaining the gap and what was added to the test set because of it.