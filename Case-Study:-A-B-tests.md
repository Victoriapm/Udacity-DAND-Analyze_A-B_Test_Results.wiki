A/B tests are used to test changes on a web page by running an experiment where a control group sees the old version, while the experiment group sees the new version. 
A metric is then chosen to measure the level of engagement from users in each group. These results are then used to judge whether one version is more effective than the other. A/B testing is very much like hypothesis testing with the following hypotheses:

* Null Hypothesis: The new version is no better, or even worse, than the old version
* Alternative Hypothesis: The new version is better than the old version

If we fail to reject the null hypothesis, the results would suggest keeping the old version. If we reject the null hypothesis, the results would suggest launching the change. These tests can be used for a wide variety of changes, from large feature additions to small adjustments in color, to see what change maximizes your metric the most.

**A/B testing also has its drawbacks. **
- It can help you compare two options, but it can't tell you about an option you haven't considered. 
- It can also produce bias results when tested on existing users, due to factors like change aversion and novelty effect.
     * Change Aversion: Existing users may give an unfair advantage to the old version, simply because they are unhappy with change, even if it’s ultimately for the better.
     * Novelty Effect: Existing users may give an unfair advantage to the new version, because they’re excited or drawn to the change, even if it isn’t any better in the long run.

**Analyze the results of this A/B test:**
1. Compute the observed difference between the metric, click-through rate, for the control and experiment group.
2. Simulate the sampling distribution for the difference in proportions (or difference in click-through rates).
3. Use this sampling distribution to simulate the distribution under the null hypothesis, by creating a random normal distribution centered at 0 with the same spread and size.
4. Compute the p-value by finding the proportion of values in the null distribution that was greater than our observed difference.
5. Use this p-value to determine the statistical significance of our observed difference.

**!! [The multiple comparisons problem](https://en.wikipedia.org/wiki/Multiple_comparisons_problem)** 
The more metrics you evaluate, the more likely you are to observe significant differences just by chance
- **[The Bonferroni correction](https://en.wikipedia.org/wiki/Bonferroni_correction):** The Bonferroni correction compensates for that increase by testing each individual hypothesis at a significance level of $\alpha$ / m, where $\alpha$ is the desired overall alpha level and m is the number of hypotheses. 

Since the Bonferroni method is too conservative when we expect correlation among metrics, we can better approach this problem with more sophisticated methods
- **[Closed testing procedure](https://en.wikipedia.org/wiki/Closed_testing_procedure)**
- **[Boole-Bonferroni bound](https://en.wikipedia.org/wiki/Boole%27s_inequality)**
- **[Holm-Bonferroni method](https://en.wikipedia.org/wiki/Holm%E2%80%93Bonferroni_method)**

**Considerations in A/B Testing**
* Novelty effect and change aversion when existing users first experience a change
* Sufficient traffic and conversions to have significant and repeatable results
* Best metric choice for making the ultimate decision (eg. measuring revenue vs. clicks)
* Long enough run time for the experiment to account for changes in behavior based on time of day/week or seasonal events.
* Practical significance of a conversion rate (the cost of launching a new feature vs. the gain from the increase in conversion)
* Consistency among test subjects in the control and experiment group (imbalance in the population represented in each group can lead to situations like Simpson's Paradox)