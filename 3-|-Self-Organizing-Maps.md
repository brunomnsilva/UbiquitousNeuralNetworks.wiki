:construction:

## The model

...

### Lattice 

...

### Metric distances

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