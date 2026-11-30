continuation of yesterday.

I studied how different distance metrics measure similarity between data points and how choosing the wrong metric can affect machine learning results.

Using and :

* L1 Distance: . It measures the total absolute difference.
* L2 Distance: . It measures straight-line distance.
* L-infinity: . It considers only the largest difference.

I also explored cosine similarity. For vectors and , the similarity is approximately . This shows how vectors can be compared by direction without considering their magnitude.

Another important connection is regularization: L1 (Lasso) encourages some weights to become zero, while L2 (Ridge) reduces large weights without usually eliminating them.

I further studied Mahalanobis distance for correlated features, Jaccard for set overlap, edit distance for strings, and Wasserstein distance for comparing probability distributions.

Key takeaway: Distance metrics are not interchangeable. Each measures similarity differently, and the choice directly influences nearest-neighbour search, clustering and machine learning performance.
