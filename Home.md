Welcome to the Deep_Learning_Python wiki!

Enclose is a handy little notebook that demonstrates using BucketedRandomProjectionLSH. This BucketedRandomProjectionLSH implements Locality Sensitive Hashing functions for Euclidean distance metrics.

The input is dense or sparse vectors, each of which represents a point in the Euclidean distance space. The output will be vectors of configurable dimension. Hash values in the same dimension are calculated by the same hash function (reference from spark.apache.org).

In this notebook, I walk through the implementation of a pretty cool demo I saw online. We can call this example "in search of similar shoes", given that we won't use labels but classifying images of shoes in 1-dimensional vector space and finding their nearest neighbor (similar shoes). 

Below is a quick snapshot of the first few sections in my notebook. As you can see I'm running version 2.3.0 of spark.
[[https://github.com/faronryan/Deep_Learning_Python/blob/master/images/section1.png|alt=Section 1]]

In section 3 you will notice that I have a helper function to plot my images (input and results).
[[https://github.com/faronryan/Deep_Learning_Python/blob/master/images/section3.png|alt=Section 3]]

The brunt of the work is performed in section 4. Here we define or model (BucketedRandomProjectionLSH) with pre-defined default inputs. Fit our candidates (other shoes from our shoe repository) to our model and make a request to the model by calling approxNearestNeighbors function. This will retrieve the top 10 shoes closest (similar image composition in a 1-dimensional vector space) to our shoe of interest (key).
[[https://github.com/faronryan/Deep_Learning_Python/blob/master/images/section5.png|alt=Section 5]]

The rest of the notebook is the plotting of the shoe of interest and displaying the results (top 5 candidates):

Section 6 contains my key (shoe of choice).
[[https://github.com/faronryan/Deep_Learning_Python/blob/master/images/section6.png|alt=Section 6]]

Section 7 loops through my file datastore of images. 
[see notebook]

Section 8 calling the function to compute the result (may take a couple of minutes to run). 
[[https://github.com/faronryan/Deep_Learning_Python/blob/master/images/section8.png|alt=Section 8]]

Section 9 display the results calling my plot image helper function.
[see notebook]

<b>Note:</b> You will notice that my shoe database is located on my local file system. You can download the 50k shoe image repository from http://vision.cs.utexas.edu/projects/finegrained/utzap50k/ (Academic use only). 