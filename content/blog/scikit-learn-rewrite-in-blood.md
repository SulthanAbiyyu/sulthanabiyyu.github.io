---
title: "sanguine: A Faster scikit-learn, Rewritten in Blood"
date: 2026-12-27T08:00:00+07:00
draft: false
weight: 1
description: "sanguine is a native rewrite of scikit-learn in Blood. It runs 4.7x faster at the median across 536 benchmarks, and its results are checked against scikit-learn's."
summary: "I rewrote scikit-learn in Blood. It's 4.7x faster at the median across 536 benchmarks, and a random forest with the same seed gives the same result."
keywords: ["scikit-learn alternative", "faster scikit-learn", "scikit-learn benchmark", "machine learning library", "Blood programming language", "sanguine"]
---

I rewrote scikit-learn in [Blood](https://github.com/anomalyco/blood), a young compiled language. The result is [sanguine](https://github.com/SulthanAbiyyu/sanguine), a machine learning library with the same models, parameters and defaults as scikit-learn, but without Python.

Across 536 benchmarks against scikit-learn 1.10, it's 4.7× faster at the median and uses 9.5× less memory. In this post I'll show what it looks like, where the speed comes from, and when you should not use it 😃

## What Does It Look Like?

If you know scikit-learn, you can probably read this already. It trains a random forest on the iris dataset:

```blood
let iris = sanguine.datasets.load_iris()
let parts = sanguine.model_selection.train_test_split(iris.x, iris.y, .Rest, .Share(0.25), .Shuffled(0))?

let forest = sanguine.ensemble.RandomForestClassifier { count: 200 }
forest.fit(parts.x_train, parts.y_train, [])?

let accuracy = forest.score(parts.x_test, parts.y_test)?
```

The accuracy is `0.9736842105263158`. scikit-learn gives exactly the same number for the same data and seed.

That works because sanguine reproduces NumPy's random number generator. The same seed draws the same rows and columns, so the forest grows the same trees. It also made testing much easier: I can compare the outputs with scikit-learn's directly.

![Diagram: with seed 0, scikit-learn and sanguine draw the same random numbers, grow the same trees and reach the same accuracy](/blog/sanguine/same-seed.svg#center)

It covers 523 of scikit-learn's 582 public names, from [linear regression](/blog/unboxing-batch-gradient-descent/) to t-SNE. The other 59 only make sense in Python, like `BaseEstimator` and the warning classes.

## How Much Faster Than scikit-learn?

Here are some of the results, measured on an Apple M4 with 10 cores.

![Bar chart of sanguine's speedup over scikit-learn: mean shift 255×, gradient boosting 40×, random forest 25×, SVC 15×, K-means 2.0×, ridge regression 1.7×](/blog/sanguine/speedup.svg#center)

| Model | scikit-learn | sanguine | Speedup |
| --- | --: | --: | --: |
| Mean shift | 2,370 ms | 9.3 ms | 255× |
| Gradient boosting classifier | 11,607 ms | 290 ms | 40× |
| Random forest classifier | 2,094 ms | 85 ms | 25× |
| Support vector classifier | 323 ms | 21.7 ms | 15× |
| K-means | 15.9 ms | 8.0 ms | 2.0× |
| Ridge regression | 1.6 ms | 0.9 ms | 1.7× |

One thing to keep in mind: sanguine uses all cores where that helps, while scikit-learn runs with its defaults, which for some models means one core. Random forest is one of them, so if you set `n_jobs=-1` in scikit-learn, expect a smaller gap.

Counted in total CPU time, sanguine uses 2.7× less at the median, and more in about one of seven cases. The [full benchmark reports](https://github.com/SulthanAbiyyu/sanguine/blob/main/docs/benchmarks/README.md) list the time, CPU and memory for every case.

## Where Does the Speed Come From?

Mean shift is the clearest example. The algorithm starts from many points and moves each one to the average of its neighbours, again and again, until it stops moving. In scikit-learn that loop is written in Python, so Python has to run again for every step of every point.

In sanguine the whole loop is compiled. Each step looks up the neighbours in a tree and averages them right away, and the starting points are spread over all cores.

![Diagram of the mean shift loop: scikit-learn returns to the Python interpreter at every step on one core, sanguine runs compiled steps on several cores](/blog/sanguine/mean-shift.svg#center)

The rest of the library is faster for the same reasons:

1. There is no interpreter between the steps.
2. The inner loops work on several numbers at once (SIMD).
3. Heavy work runs on all cores where that helps.

Ridge regression is only 1.7× faster, because scikit-learn already does most of that work in optimised native code.

## Are the Results the Same?

Every benchmark also compares the output with scikit-learn's, and fails if the difference is above the tolerance written in its report.

Not everything matches to the last digit. Some models take different steps to a similar answer, such as t-SNE and neighbourhood components analysis, so those are compared on the quality of the result.

## Should You Use It?

Not in production. Blood is pre-alpha, sanguine is young too, and breaking changes will happen.

It's also not a drop-in replacement for scikit-learn, because you call it from Blood and not from Python. There is no GPU support, most models don't accept sparse input yet, and some options are missing. I keep the list of gaps in [the plan](https://github.com/SulthanAbiyyu/sanguine/blob/main/docs/PLAN.md).

But if you want to try machine learning without Python, or you're curious about Blood, give it a try.

## Try It

On Linux or a Mac with Apple Silicon, this creates a new project and installs Blood if you don't have it:

```sh
curl -fsSL https://raw.githubusercontent.com/SulthanAbiyyu/sanguine/main/install.sh | sh -s my_project
```

Then run the iris example:

```sh
cd my_project
blood run
```

The code is [on GitHub](https://github.com/SulthanAbiyyu/sanguine). If you find a result that doesn't match scikit-learn, or a benchmark that looks unfair, please open an issue and let me know 😃
