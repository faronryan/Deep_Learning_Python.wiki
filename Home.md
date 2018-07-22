Welcome to the Deep_Learning_Python wiki!

Enclose is a handy little notebook that demonstrates using BucketedRandomProjectionLSH. This BucketedRandomProjectionLSH implements Locality Sensitive Hashing functions for Euclidean distance metrics.

The input is dense or sparse vectors, each of which represents a point in the Euclidean distance space. The output will be vectors of configurable dimension. Hash values in the same dimension are calculated by the same hash function (reference from spark.apache.org).

In this notebook, I walk through the implementation of a pretty cool demo I saw online. We can call this example "in search of similar shoes", give that we won't use labels but classifying images of shoes in 1-dimensional vector space and finding their nearest neighbor (similar shoes). 

Below is a quick snapshot of the first few sections in my notebook. As you can see I'm running version 2.3.0 of spark.
[[https://github.com/faronryan/Deep_Learning_Python/blob/master/images/section1.png|alt=Section 1]]

In section 3 you will notice that I have a helper function to plot my images (input and results).
[[https://github.com/faronryan/Deep_Learning_Python/blob/master/images/section3.png|alt=Section 3]]