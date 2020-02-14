## Probability

We call **probability** `P` to the measure assigned to the chance of an event happening.
For example, in a dice, there are 6 sides, each with the same chance of being on top.

If we consider `0` to be **impossible** and `1` **absolute certain**, we can explain
its probability like this:

```text
Table of values for probability P

 ·    -> 1/6
 :    -> 1/6
 :·   -> 1/6
 ::   -> 1/6
 :·:  -> 1/6
 :::  -> 1/6
```

## Random variable

A **random variable** `X` is a function mapping elements from the sample space
(in our case, the dice sides) into ℝ.

In our case we have:

```text
Table of values for random variable X and their probability P
      X       P
 ·    ->   1  ->  1/6
 :    ->   2  ->  1/6
 :·   ->   3  ->  1/6
 ::   ->   4  ->  1/6
 :·:  ->   5  ->  1/6
 :::  ->   6  ->  1/6
```

## Distribution

A **distribution** is a function that describes the behavior of a **random variable**,
like rolling a dice, and the probability of events related to them.

Usually a distribution is presented as a function F: ℝ -> [0, 1], called the
**cumulative distribution function** or **cdf**, that has the following properties:

* Is strictly **non-decreasing**
* Is **right-continous**
* It's limit to negative infinity exists and is 0.
* It's limit to positive infinite exists and is 1.

Below we can see the cdf of the distribution of rolling a standard, 6 sided, dice:

<img src="https://github.com/sdv-dev/Copulas/raw/master/docs/images/dice_cdf.png" alt="CDF function of a dice"/>

We can see as the cumulative probability raises by steps of 1/6 at each integer between 1 and 6,
as those are the only values that can appear.

## Types of distributions

There are as many different distributions as different random phenomenon, but usually we classify
them using this three aspects:

* Continuity: We call a random variable a **continous random variable** if it's `cdf` is
  continuous, that it have no steps. Otherwise, we call it **discrete random variable**.
  In the example of the dice, we have discrete random variable.
* Dimensionality: When a random variable represents the behavior of a single random phenomenon,
  we call it a **univariate distribution**, analogously we define **bivariate** and
  **multivariate** distributions.
* Type: Most distribution have a type, defined by its behavior, some of the most common types of
  distributions are: **uniform**, **gaussian**, **exponential**,...

## Copulas

Copulas are multivariate distributions whose marginals are uniform. Using them with distributions
to model the marginals they allow us to generate **multivariate random variables** for any kind
of phenomena.