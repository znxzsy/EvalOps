# EvalOps

**Measuring Accuracy and Finding Grading Errors Under One Review Budget**

EvalOps is a research project on how to allocate limited human review time in educational AI grading. A review team needs to answer two questions. How often does the grader make mistakes? Which skills would benefit from closer inspection?

## Review design

EvalOps divides a review budget between two samples.

- A **reference panel** uses probability sampling to estimate overall grading accuracy.
- A **diagnostic panel** prioritizes likely grading errors and seeks examples across curriculum topics.

Both panels contribute examples for diagnosis. The reference panel provides the sample for estimating accuracy.

## What we study

- How much measurement precision changes as more reviews go toward diagnosis.
- How often reviewers find multiple examples of the same failure across distinct questions.
- How policy comparisons change when the budget counts whole questions or individual answer slots.

## Repository status

This repository currently contains a project overview only. It includes no student work, datasets, predictions, model weights, training code, or internal infrastructure details.
