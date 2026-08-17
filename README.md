# Causal Inference in R: Exercise Solutions

This repository contains completed solutions to the exercises from the Causal
Inference in R workshop, whose materials live in the
[causal_inference_r_course](https://github.com/malcolmbarrett/causal_inference_r_course)
repository. Each `*-solutions.qmd` file is the corresponding exercise file with
the blanks filled in.

## Setup

Install the workshop packages:

```r
install.packages("pak")
pak::pak("r-causal/causalworkshop")
```

The solutions use five packages that installing causalworkshop does not bring
in:

```r
pak::pak(c(
  "mice",
  "ggmice",
  "sandwich",
  "r-causal/positively",
  "r-causal/balancing"
))
```

## Rendering

`quarto render` renders every solution file. To render a single file, name it:

```bash
quarto render 08-intro-pscores-solutions.qmd
```

Rendering executes all of the code, so install the packages above first. The
machine learning solutions file, `18-bonus-ml-for-causal-solutions.qmd`, takes
several minutes.
