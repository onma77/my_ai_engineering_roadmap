Norms and Distances

I studied different norms and distance metrics and understood that similarity depends on how distance is measured. Different metrics can produce different results even when comparing the same data.

I learned that L1 (Manhattan distance) measures the total absolute difference between values, while L2 (Euclidean distance) measures the straight-line distance between points. L-infinity focuses on the largest difference in any dimension.

I also understood that cosine similarity compares the direction of vectors rather than their magnitude, making it useful for text and embedding similarity. Mahalanobis distance considers relationships and differences in scale between features, while Jaccard similarity measures the overlap between sets. Edit distance measures the minimum changes needed to transform one string into another.

Another important area was regularization. L1 (Lasso) encourages sparsity by reducing some weights to zero, while L2 (Ridge) reduces weight values without usually eliminating them. Elastic Net combines both methods.

I also learned that KL divergence compares probability distributions but is not a true distance, whereas Wasserstein distance measures the effort required to transform one distribution into another.

Key takeaway: There is no universally best distance metric. The right choice depends on the data and the problem being solved. Choosing the wrong metric can affect similarity searches, clustering and overall machine learning performance.
