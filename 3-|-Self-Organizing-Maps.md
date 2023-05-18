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