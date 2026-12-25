# Read AI research papers

Start by asking what decision the paper should help you make. You might be choosing a baseline, learning a method, or checking whether a result applies to your problem.

## Learn the reading workflow

- Learn the three-pass method from S. Keshav. [How to Read a Paper](https://cs.uwaterloo.ca/~brecht/courses/Perf-Eval-Shared/readings/keshav-paper-reading.pdf)
- Practice identifying a paper's problem, approach, and evidence with a Stanford course assignment. [CS197C Reading a Paper](https://web.stanford.edu/class/cs197c/assignments/a1.html)
- Explore how your reading changes when you are learning a new area or reviewing a paper. [Harvard CS 260r · On Reading Research Papers](https://read.seas.harvard.edu/cs260r/2022/on-reading/)

## Read in three passes

1. **Orient yourself.** Read the title, abstract, introduction, and figure captions. Summarize the problem and claimed contribution in your own words. Decide whether to continue.
2. **Trace the evidence.** Read the methods and main results. For the central claim, identify the dataset, split, baseline, metric, and exact figure or table. For a theoretical claim, identify the theorem, key assumptions, and scope.
3. **Test your understanding.** For papers central to your work, sketch the algorithm or proof without looking, check the appendix and code, and try rerunning one result when feasible. Record ambiguities and assumptions that might alter the conclusion.

## Ask questions about the evidence

- Does the metric measure what the authors say improved? Did the baselines get comparable data and tuning?
- Could duplicates, preprocessing, or model selection have exposed information from the test set?
- How large is the effect? What varies across runs, datasets, or subgroups? What uncertainty is reported?
- Which assumptions or settings limit where the finding applies? What result would make you revise your interpretation?

Write the authors' claim and your assessment in separate fields of the [paper notes template](../templates/paper-notes.md). Include a figure, table, section, or theorem reference so you can find the evidence again.

## Turn reading into a literature review

1. Start with a focused question and one relevant paper or survey. Save the citation and two or three search terms.
2. Follow references backward to influential work and citations forward to later comparisons, extensions, and critiques. Read public reviews where the venue makes them available. [OpenReview](https://openreview.net/about)
3. Build a small comparison table. Record the version and venue alongside the task, approach, dataset, metric, and limitation. Compare numbers directly only when the protocols are compatible.
4. Synthesize across papers. Write what they agree on, where the evidence differs, and one question your study could answer. Keep a dated record of your search terms and inclusion decisions.

**Practice.** Read one empirical AI paper using all three passes. Then skim two related papers and write a paragraph explaining whether the studies support the same conclusion and how their setups affect that judgment.
