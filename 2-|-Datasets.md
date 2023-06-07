## Contents

1. [File format](#format)
2. [Importing datasets](#importing)
3. [Displaying and summarizing data](#displaysummary)
4. [Normalizing data](#normalizing)
5. [Splitting train and test data](#split)
6. [Iterating datasets](#iterating)

<a name="format" />

## File format

The file format of a dataset in the framework consists of a traditional CSV, but with a Yaml formatted header at the start, e.g.:

```plaintext
---
header information
---
lines with comma (or other delimiter) separated values
```

The required header fields are:

- `name` (string) - the name of the dataset;
- `description` (string) - a description of the dataset;
- `variables` (list of strings) - a list of variables names of the inputs and target output vectors;
- `inputs` (number &ge; 0) - how many variables/components belong to the input data;
- `outputs` (number &ge; 0) - how many variables/components belong to the target output data.

> Comments are accepted in the header section after a `#` symbol.

:warning: the CSV values must be all *numeric* and with no *missing data*. You may have to preprocess your data to achieve this. 

### IRIS dataset example

```plaintext
---
name: IRIS
description: Iris flower dataset from UCI repository
variables: 
    - sepal length # in cm
    - sepal width # in cm
    - petal length # in cm
    - petal width # in cm
    - setosa # class
    - versicolor # class
    - virginica # class

inputs: 4
outputs: 3
---
5.1,3.5,1.4,0.2,1,0,0
6.6,2.9,4.6,1.3,0,1,0
6.5,3.2,5.1,2.0,0,0,1
...
```

:bulb: You can find the complete dataset in the repository `datasets` folder. The original version was obtained from <https://archive.ics.uci.edu/ml/datasets/iris>.

Each sample in the dataset has 7 values. The first 4 (`inputs`) describe the *septal length*, *sepal width*, *petal length* and *petal width* of each flower; the last 3 (`outputs`) were obtained by "one-hot encoding" the original classes.

> One-hot encoding is a technique used to convert categorical variables into a form that can be used by machine learning algorithms. It involves creating a binary vector for each category in the variable, where each element of the vector represents the presence or absence of the category.  
>
> :bulb: This should be the preferred technique to use for classification tasks.

<a name="importing" />

## Importing a dataset

Having a dataset file in the correct format, it can be imported through the `Dataset` constructor, where you specify the dataset *filePath*:

```java
Dataset dataset = null;
try {
    dataset = new Dataset("datasets/household_power_sensor.data");
} catch (IOException | InvalidDatasetFormatException e) {
    System.err.println(e.getMessage());
    System.exit(1);
}
...
```

:bulb: Alternatively, you can use the `Dataset(String filePath, String delimiter)` constructor to specify a different value *delimiter*.

<a name="displaysummary" />

## Displaying and summarizing data

### Visualizing data

You can print a sample of the dataset with `System.out.println(dataset)`:

```plaintext
--
name: UCI HOUSEHOLD POWER CONSUMPTION
description: https://archive.ics.uci.edu/ml/datasets/Individual+household+electric+power+consumption#
variables: 
    - Global.Active.Power
    - Global.Reactive.Power
    - Voltage
    - Global.Intensity
    - Sub.Metering.1
    - Sub.Metering.2
    - Sub.Metering.3
inputs: 7
outputs: 0
---
input=[4.216, 0.418, 234.84, 18.4, 0.0, 1.0, 17.0], targetOutput=[]
input=[5.36, 0.436, 233.63, 23.0, 0.0, 1.0, 16.0], targetOutput=[]
input=[5.374, 0.498, 233.29, 23.0, 0.0, 2.0, 17.0], targetOutput=[]
input=[5.388, 0.502, 233.74, 23.0, 0.0, 1.0, 17.0], targetOutput=[]
input=[3.666, 0.528, 235.68, 15.8, 0.0, 1.0, 17.0], targetOutput=[]
...
> Limit of 100 reached. Omitting remaining items (Total 2,049,280) 
```

Alternatively, you can display the dataset graphically in a tabular format:

```java
DatasetVisualizationPanel panel = new DatasetVisualizationPanel(dataset);
GenericWindow window = GenericWindow.horizontalLayout(dataset.getName(), panel);
window.exitOnClose();
window.setVisible(true);
```

This will display a window, similar to:

![dataset-visualization](https://github.com/brunomnsilva/UbiquitousNeuralNetworks/assets/16222114/55aaf959-90e3-4be3-b51f-167c8cea8c20)


### Summarizing data

You can print a *summary* of your dataset data through the `DatasetSummary` class:

```java
DatasetSummary summary = new DatasetSummary(dataset);
System.out.println(summary);
```

For the previously imported dataset, this yields:

```plaintext
          Global.Active.Po…(in)	Global.Reactive.…(in)	Voltage(in)         	Global.Intensity(in)	Sub.Metering.1(in)  	Sub.Metering.2(in)  	Sub.Metering.3(in)  	
Min.:     0.076               	0                   	223.2               	0.2                 	0                   	0                   	0                   	
Max.:     11.122              	1.39                	254.15              	48.4                	88                  	80                  	31                  	
Mean:     1.092               	0.124               	240.84              	4.628               	1.122               	1.299               	6.458               	

Total: 2 049 280 observations
```

<a name="normalizing" />

## Normalizing data

Datasets can be normalized through an existing implementation of the `DatasetNormalization` abstract class. Currently, there are two normalization methods available:

- `MinMaxNormalization` - Provides a *min-max normalization* which is one of the most common methods of feature scaling, where the range of the input feature values is rescaled to fall within a specified range, typically between 0 and 1 or -1 and 1, and;

- `MeanNormalization` - Provides a standardization feature scaling, which involves scaling the input feature values to have a mean of zero and a standard deviation of one.

Their usage is relatively simple, e.g.:

```java
DatasetNormalization scaling = new MinMaxNormalization(dataset);
scaling.normalize(dataset);
```

If we were to check again the *summary* of the dataset, it would now yield:

```plaintext
          Global.Active.Po…(in)	Global.Reactive.…(in)	Voltage(in)         	Global.Intensity(in)	Sub.Metering.1(in)  	Sub.Metering.2(in)  	Sub.Metering.3(in)  	
Min.:     0                   	0                   	0                   	0                   	0                   	0                   	0                   	
Max.:     1                   	1                   	1                   	1                   	1                   	1                   	1                   	
Mean:     0.092               	0.089               	0.57                	0.092               	0.013               	0.016               	0.208               	

Total: 2 049 280 observations

```

:warning: Datasets should always be normalized before any machine learning task.

> :bulb: Data normalization is a technique used in machine learning to transform input data to have a common scale, usually between 0 and 1 or -1 and 1, in order to improve the performance and efficiency of the machine learning algorithm. It involves adjusting the values of features (or attributes) in the dataset to a common scale, so that they have equal importance during the learning process.
>
> There are several methods of data normalization, but one common approach is to rescale the data by subtracting the mean value and dividing by the standard deviation of each feature. This ensures that each feature has a mean of 0 and a standard deviation of 1, which can make it easier for the machine learning algorithm to learn the underlying patterns in the data.
>
> Data normalization is important in machine learning for several reasons. First, it can help to prevent the model from being biased towards features with larger values or ranges, which could result in inaccurate predictions. For example, if one feature has values that range from 0 to 100 and another feature has values that range from 0 to 1, the first feature will have a much larger impact on the model's predictions, even if it is not actually more important than the second feature.
>
> Second, data normalization can help to improve the convergence of the optimization algorithm during training, which can result in faster training times and better model performance. This is because features with large ranges can cause the optimization algorithm to take longer to converge, as the weight updates are dominated by the larger features.
>
> Overall, data normalization is an important preprocessing step in machine learning that can help to improve the accuracy, efficiency, and robustness of the model.

<a name="split" />

## Splitting data

The splitting of training and test data can be performed as follows:

```java
DatasetTrainTestSplit split = DatasetTrainTestSplit.split(dataset, 0.7);

Dataset trainingData = split.getTrainingSet();
Dataset testData = split.getTestSet();

System.out.println(trainingData); //check total size
System.out.println(testData);
```

You'll then have two separate instances of `Dataset` to train and test with. Here, the value `0.7` means that 70% of the samples are randomly assigned to the *train set*.

:warning: You should normalize your data and then split it. This order is important, otherwise the feature scaling may be different between sets.

<a name="iterating" />

## Iterating datasets

All learning procedures will either receive a `Dataset` or a `VectorN` instance. The latter is the framework's base representation of a *n-dimensional* data vector.

Dataset entries can be obtained by *indexing* and/or *iterating*:

```java
VectorN firstInput = dataset.get(0).getInput();

// Iterating the dataset:
for(DatasetItem item : dataset) {
    VectorN input = item.getInput();

    ...
}
```

:bulb: Each entry on a `Dataset` is of type `DatasetItem` and has *getters* for the **input** and **targetOutput** portions.

