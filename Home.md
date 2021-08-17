Welcome to the Vaccine-Myths-from-Reddit wiki!
This dataset is a collection of posts from the subreddit r/VaccineMyths. 
The dataset is unfiltered and may contain phrases that may be considered offensive by some. 

The dataset has eight columns:
    title - relevant for posts
    score - relevant for posts - based on impact, number of comments
    id - unique id for posts/comments
    url - relevant for posts - url of post thread
    commns_num - relevant for post - number of comments to this post
    created - date of creation
    body - relevant for posts/comments - text of the post or comment
    timestamp - timestamp

For this notebook, I will be running the dataset through Non-Negative Matrix Factorisation (NMF) Topic Modelling. NMF is an unsupervised dimensionality-reduction technique by decomposing vectors into lower dimensional representation.