:construction:

## The model

Self-Organizing Maps (SOM), also known as Kohonen maps, are a type of artificial neural network that enable unsupervised learning and dimensionality reduction. They were introduced by Finnish scientist Teuvo Kohonen in the 1980s. SOMs are widely used in various fields, including data visualization, clustering, and pattern recognition.

The architecture of a self-organizing map typically consists of a two-dimensional grid of nodes or neurons, which can be visualized as cells. Each neuron is connected to all the input features, forming a dense weight vector. The number of neurons in the grid is determined by the desired resolution and complexity of the problem.

The neurons in a SOM compete among themselves and adapt their weights to input patterns during the learning phase. This competitive process leads to the emergence of a topological map, where nearby neurons in the grid respond similarly to similar input patterns. This property allows SOMs to effectively capture and represent the underlying structure of the input data.

![self_organizing_map](https://github.com/brunomnsilva/UbiquitousNeuralNetworks/assets/16222114/9cba3f15-0763-415f-917e-acbde1432ffc)


Each neuron in the grid is linked to its neighboring neurons, forming a neighborhood relationship. The strength of the connections between the neurons is represented by the weights.

During the training process, input patterns are presented to the SOM, and the winning neuron, also called the Best Matching Unit (BMU), is identified by finding the *closest* prototype for each *input* - this involves the use of some **metric distance**. The weights of the BMU and its neighboring neurons are updated, gradually adjusting to the input patterns. Note that the *neighbors* are dependent of the **lattice structure** of the map. This process iterates until convergence, resulting in a map where similar input patterns are grouped together in the same or nearby neurons.

SOMs offer powerful visualization capabilities. By mapping high-dimensional input data onto a low-dimensional grid, they provide a visual representation of the data's structure and relationships. The trained SOM can be analyzed to identify clusters, outliers, and similarities within the data, aiding in data exploration and understanding.

### Lattice structure 

The *lattice* is a regular, geometric arrangement of the SOM neurons in a grid-like pattern.

The lattice can take various forms, such as a square lattice, hexagonal lattice, or any other regular arrangement. A square lattice consists of a grid of nodes organized in rows and columns, forming a square-shaped grid. This lattice arrangement is often used in self-organizing maps due to its simplicity and ease of implementation.

On the other hand, a hexagonal lattice involves nodes arranged in a hexagonal pattern, resembling a honeycomb structure. The hexagonal lattice offers certain advantages, such as more efficient packing of nodes and better representation of neighborhood relationships compared to a square lattice.

The choice of lattice type depends on the specific application and the nature of the input data. Each lattice configuration has its own properties and can influence the learning dynamics and representation capabilities of the self-organizing map, e.g., while in a rectangular lattice each neuron has 8 neighbors, in a hexagonal lattice it has six.

### Metric distance

When using SOMs, different distance metrics can be employed to measure the similarity between input data and SOM prototypes. Let's discuss the pros and cons of three commonly used distance metrics: Euclidean distance, Manhattan distance, and cosine similarity.

#### Euclidean

Pros:
- Intuitive geometric interpretation as the straight-line distance between two points in space.
- Suitable for continuous data, as it considers both the magnitude and direction of the differences between data points.
- Works well when the dimensions of the input data are comparable and have similar scales.

Cons:
- Sensitive to outliers since it amplifies the effect of large differences in individual dimensions.
- May produce suboptimal results when dealing with high-dimensional data, known as the curse of dimensionality.
- Assumes that the relationships between features are linear, which might not hold true for certain datasets.

#### Manhattan

Pros:
- Suitable for categorical or ordinal data, as it only considers the magnitude of the differences between data points.
- Less sensitive to outliers than Euclidean distance since it does not consider the squared differences.
- Works well when the dimensions of the input data have different scales or units.

Cons:
- Ignores the direction of the differences between data points, which might be important in certain applications.
- Might not be suitable for continuous data where the magnitude and direction of differences are both relevant.
- Like Euclidean distance, it can be affected by the curse of dimensionality.

#### Cosine Similarity

Pros:
- Measures the similarity between vectors based on the cosine of the angle between them, disregarding their magnitudes.
- Robust to the scale of the vectors and invariant to translations and rotations.
- Effective for text analysis, document clustering, and other applications where the direction matters more than the magnitude.

Cons:
- Not suitable for capturing the dissimilarity between vectors with similar directions but different magnitudes.
- Treats the vectors as independent of each other, ignoring the relationships between individual dimensions.
- Can produce suboptimal results if the dataset contains outliers or if the vectors are not normalized.

In practice, the choice of distance metric depends on the characteristics of the data and the specific problem at hand. It is often recommended to experiment with different distance metrics to determine the most suitable one for a particular application.

## Wine dataset - Usage Example

The currently established way of employing the SOM for knowledge discovery is using large maps. This was popularized in (Ultsch, 1990), where the author called them *emergent self-organizing maps*. From such large maps, one can perform exploratory data analysis, e.g., detect clusters of arbitrary shape and non-linear correlations between features, by using specialized visualizations. These visualizations are only possible due to the topological ordering of the prototypes, input density matching and the fixed-sized lattice of the SOM.

The code depicted below allows us to import and normalize the Wine dataset, create a 20x30 SOM model and perform the learning process during the specified number of epochs. The epoch number and learning parameters were derived experimentally to obtain good evaluation metrics  for the obtained map, namely a quantization error of 0,099 and a topographic error of 0,000. 

>
> :bulb: The quantization error measures the quality of the vector quantization process, with 0 (zero) meaning perfect quantization. The topographic error measures the quality of the topological ordering of the obtained model, with 0 (zero) meaning perfect topology preservation of the model in respect to the input space.
>

```java
// Load a dataset and normalize it
Dataset dataset = new Dataset("datasets/wine.data");

DatasetNormalization normalization = new MinMaxNormalization(dataset);
normalization.normalize(dataset);

// Create basic SOM with random initialization of prototypes
int width = 20;
int height = 30;
SelfOrganizingMap som = new BasicSOM(width, height, dataset.inputDimensionality());

// Instantiate an offline training algorithm and train the SOM
// The parameters should be tuned for each variant/dataset in order to get the best results
// The Batch training algorithm does not depend on the alpha (learning rate) parameter.
double iLearningRate = 0.5;
double fLearningRate = 0.1;
double iNeighRadius  = 2 * StrictMath.sqrt( som.getWidth()*som.getWidth() + som.getHeight()*som.getHeight());
double fNeighRadius  = 1;
int orderEpochs      = 100;
int fineTuneEpochs   = 1000;

// Instantiate a training algorithm (classic or batch)
OfflineLearning learning = new ClassicLearning(iLearningRate, fLearningRate, iNeighRadius, fNeighRadius,
                                                orderEpochs, fineTuneEpochs);
learning.train(som, dataset);

// Print statistics for model fitting
SelfOrganizingMapStatistics statistics = SelfOrganizingMapStatistics.compute(som, dataset);
System.out.println(statistics);
```

The learning rate typically assumes a value between 0 (exclusive) and 1. In this example, during the convergence phase of the algorithm the learning rate will decay from 0.5 to 0.1 and the latter value will hold during the convergence phase. Analogously, the neighborhood radius decay refers to the gradual reduction of the radius around the BMU during training. As training progresses, the radius decreases, causing the SOM to focus on fine-tuning the weights of nearby neurons. In this case, during the convergence phase only adjacent neighbors are affected by the fine-tuning process.

The “classic” SOM algorithm is deemed as an offline algorithm in our framework, since it assumes that data can be revisited, as opposed to the UbiSOM, which is considered a streaming algorithm as we shall see later.

The SOM visualizations use colors as a visual representation of data values and different color scales can be used . This makes them available not only to experts, but laymen, when analyzing them and can be easily understood if one is familiar with the representation. The basic visualizations that can be derived from a SOM model are the component planes and the unified distance matrix.

### Component Planes: Discerning complex relationships between features

By using component planes, we can visualize the relative component distributions of the input data. Component planes can be thought of as sliced versions of the SOM. Each component plane has the relative distribution of the values of one feature. In this representation, and using a temperature-like color scale, "cooler" colors represent lower values while "warmer" colors represent higher values. By comparing component planes, we can see if two components correlate. If the outlook is similar, the corresponding features correlate, if they seem like the opposite of each other, then the corresponding features are inversely correlated. Anything in between may signal non-linear correlations.

The method below allows us to combine several visualizations into a single window - it should be called after the previous code with `showVisualizations(som, dataset);`:

```java
private static void showVisualizations(SelfOrganizingMap som, Dataset dataset) {
    int dimensionality = som.getDimensionality();

    // Create a set of panels for U-Matrix + all component planes + hitmap + classes
    JPanel[] panels = new JPanel[dimensionality + 1 + 2];

    // Create the U-Matrix
    panels[0] = SelfOrganizingMapVisualizationFactory.createUMatrix(som);

    // Create the component planes
    int d;
    for(d=0; d < dimensionality; ++d) {
        panels[d+1] = SelfOrganizingMapVisualizationFactory.createComponentPlane(som, d, dataset.inputVariableNames()[d]);
    }

    HitMapVisualizationPanel hitMapViz = SelfOrganizingMapVisualizationFactory.createHitMap(som, dataset);
    TargetOutputVisualizationPanel targetOutputViz = SelfOrganizingMapVisualizationFactory.createTargetOutputProjection(som, dataset);

    panels[d+1] = hitMapViz;
    panels[d+2] = targetOutputViz;

    GenericWindow window = GenericWindowWithSVGExport.gridLayout("U-Matrix and Component Planes", 3, 6, panels);
    window.exitOnClose();
    window.setVisible(true);
}
```

The image below depicts the obtained component planes, labeled with the corresponding feature names. For example, by comparing the component planes of *flavanoids* and *total phenols*, we observe a strong correlation between these two features, suggesting that wines with high flavanoid contents also tend to have high total phenols. Such insights can be invaluable in understanding the underlying data. The reader may try, at this point, to discern other correlations between the features by inspecting the component planes.

![wine_visualizations](https://github.com/brunomnsilva/UbiquitousNeuralNetworks/assets/16222114/3066a0fc-6c3c-43e1-8296-64dc72001ea3)

