# Design an AI research study

Begin with a question that evidence could answer. Your methodology explains why the overall design fits the question. Your methods describe the steps another researcher would need to follow. This guide emphasizes empirical ML experiments. A theory project may instead need a precise theorem, explicit assumptions, and a proof or counterexample.

## Learn research design

- Start with research questions, literature reviews, and choosing a study design. [University of London and SOAS · Research Methods](https://www.coursera.org/learn/research-methods/)
- Use lecture 4 to study data partitioning, random seeds, leakage, performance comparisons, and metrics. [Robust and Reproducible Research](https://federicoruggeri.github.io/teaching/r3/)
- Read worked examples of how leakage happens during preprocessing and evaluation. [scikit-learn · Common Pitfalls](https://scikit-learn.org/stable/common_pitfalls.html)
- Use the handbook to record data, dependencies, and the steps needed to reproduce an analysis. [The Turing Way · Guide for Reproducible Research](https://book.the-turing-way.org/reproducible-research/reproducible-research/)

## Plan before you run

1. **State the question and scope.** Name the task, setting, and comparison. For a hypothesis test, describe the expected outcome and what evidence would count against it. Label follow-up analyses that arise after seeing the results as exploratory.
2. **Choose data and splits.** Record where the data came from, who or what it represents, and how it can be used. Choose splits that fit the claim, such as by user for generalization to new users or by time for future predictions. Fit preprocessing on training data, use validation for tuning, and reserve the test data for final evaluation. For pretrained models, consider whether evaluation examples might appear in training data.
3. **Choose fair comparators.** Include a simple baseline and a relevant stronger baseline when feasible. Align the data, evaluation, and tuning conditions. For a claim about one component, change that component while holding the rest of the setup fixed. Document budget differences where the methods require them.
4. **Decide how to measure the outcome.** Pick a primary metric that matches the question. Specify the unit of analysis, number of runs or samples, and how you will report variation or uncertainty. Compare on paired runs or splits where appropriate. State what your uncertainty measure captures.
5. **Start with a small pilot.** Check that the data, baseline, and scoring work on a small run before committing more resources. Save the code revision, data or split version, configuration, seeds, software versions, hardware, commands, and raw scores. Record failed runs and revisions to the plan.

Use the [experiment plan template](../templates/experiment-plan.md) to write down these decisions.

## Practice study on a laptop

**Question.** Does class weighting improve macro-F1 for logistic regression when one class has fewer training examples in a handwritten-digit task?

1. Create stratified train, validation, and test splits first. Make one digit scarce by downsampling it in the training split only. Use the bundled dataset. [scikit-learn · Handwritten Digits](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_digits.html)
2. Compare weighted and unweighted logistic regression on the same training subsets with the same preprocessing and fixed model settings. Specify the weighting rule and a small set of training downsampling seeds before looking at the test results.
3. Run the unweighted baseline once on validation and log the result. Once the setup is fixed, evaluate both models on the held-out test split. Report paired macro-F1 differences across seeds and recall for the downsampled class. The spread describes sensitivity to the downsampling draws on this fixed split.
4. Keep the conclusion tied to the dataset, imbalance setting, and model you evaluated. Discuss the effect of using a single test split and note any trade-off in recall for other classes.
