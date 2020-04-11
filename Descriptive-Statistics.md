- What is Data?
	- Data Types: 
		- Quantitive: Numerical values, allow mathematical operations
			- Continuous Data: can be split into smaller values. Eg. time measures
			- Discrete Data: can''t be split. Most of the data
			Continuous data types are those that can take on decimal values, 
			where discrete data types are those that are countable.
		- Categorical: A group or set of items
			- Ordinal (ordered): values are ranked
			- Nominal (no order)
	- Summary Statistics
	There are four main aspects to analyzing Quantitative data.
		- Measures of center: how the average subject behaves
			- Mean: sum of all values divided by the count of values, not always the best measure of center
			- Median: the middle value of a dataset. Order the values and get the middle value, when the amount of values is odd
					when the amount of values get the 2 middle values and calculate it''s mean
			- Mode: The most frequent value in the dataset.  
					- If all the values appear the same number of times, we say there is no mode. 
					- If two (or more) numbers share the maximum value, then there is more than one mode. 
		- Measures of Spread: how the subjects differ. are used to provide us an idea of how spread out our data are from one another.
			- Range: how spread out is the data. The five number summary:
				- Minimum: The smallest number in the dataset.
				- {Q_1}: The value such that 25% of the data fall below. 
					Median of the first half of the dataset. 
				- {Q_2}: The value such that 50% of the data fall below. 
					Median of the dataset. 
				- {Q_3}: The value such that 75% of the data fall below.
					Median of the second half of the dataset. 
				- Maximum: The largest value in the dataset.
			- Interquartile Range (IQR): the difference between {Q_3} and {Q_1}
			- Standard Deviation: the average distance of each observation from the mean.
				Square root of the variance
			- Variance: average squared difference of each obserbation from the mean
				* The variance is used to compare the spread of two different groups. A set of data with higher variance is more spread out than a dataset with lower variance. Be careful though, there might just be an outlier (or outliers) that is increasing the variance, when most of the data are actually very close.
				* When comparing the spread between two datasets, the units of each must be the same.
				* When data are related to money or the economy, higher variance (or standard deviation) is associated with higher risk.
				* The standard deviation is used more often in practice than the variance, because it shares the units of the original dataset.
		- The Shape of the data.
			From a histogram we can quickly identify the shape of our data, which helps influence all of the measures we learned in the previous concepts. We learned that the distribution of our data is frequently associated with one of the three shapes:
			1. Right-skewed
			2. Left-skewed
			3. Symmetric (frequently normally distributed)
			Summary

| Shape              | Mean vs Median           | Real World applications                                                                                           |
|--------------------|--------------------------|-------------------------------------------------------------------------------------------------------------------|
| Symmetric (Normal) | Mean equals Median       | Height, Weight, Errors, Precipitation                                                                             |
| Right-skewed       | Mean greater than Median | Amount of drug remaining in a blood stream, Time between phone calls at a call center, Time until light bulb dies |
| Left-skewed        | Mean less than Median    | Grades as a percentage in many universities, Age of death, Asset price changes                                    |

The mode of a distribution is essentially the tallest bar in a histogram. There may be multiple modes depending on the number of peaks in our histogram.
[Real world examples of normally distributed quantities](https://www.quora.com/What-are-some-real-world-examples-of-normally-distributed-quantities)
[Important Probability Distributions](https://personal.utdallas.edu/~scniu/OPRE-6301/documents/Important_Probability_Distributions.pdf)
[Real life examples of distributions with negative skewness](https://stats.stackexchange.com/questions/89179/real-life-examples-of-distributions-with-negative-skewness)
[Real life examples of common distributions](https://stats.stackexchange.com/questions/33776/real-life-examples-of-common-distributions)
	
- Outliers
- Notation: Notation is a common language used to communicate mathematical ideas. 
		Think of notation as a universal language used by academic and industry professionals to convey mathematical ideas.
- Histograms: Useful to quickly see the spread of the dataset
- Box plot: Useful for quickly comparing the spread of two datasets