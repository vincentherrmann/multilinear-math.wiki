## comparing PCAs
original MNIST digits:   
![original digits](https://github.com/vincentherrmann/multilinear-math/blob/master/Resources/MNIST_compression_original.jpg)

### Compression with 25 principal components
standard principal components analysis:   
![pca digits](https://github.com/vincentherrmann/multilinear-math/blob/master/Resources/MNIST_compression_pca.jpg)

[multilinear principal component analysis](https://github.com/vincentherrmann/multilinear-math/blob/master/Sources/MPCA.swift):   
![mpca digits](https://github.com/vincentherrmann/multilinear-math/blob/master/Resources/MNIST_compression_mpca.jpg)

[uncorrelated multilinear principal component analysis](https://github.com/vincentherrmann/multilinear-math/blob/master/Sources/UMPCA.swift):   
![umpca digits](https://github.com/vincentherrmann/multilinear-math/blob/master/Resources/MNIST_compression_umpca.jpg)

The multilinear PCAs don't make much sense for these tiny two-dimensional MNIST images. They are designed for very high dimensional, multi-modal data.



