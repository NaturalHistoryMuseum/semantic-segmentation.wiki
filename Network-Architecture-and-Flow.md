# Network Architecture

[[https://github.com/NaturalHistoryMuseum/semantic-segmentation/blob/master/network.svg]]

The network consists of two main branches: the primary, segmentation branch (right, in blue) and the reconstruction branch for regularizing by way of semi-supervised learning (left, in grey). Both of these also contain an identical sub-branch with shared weights (in red). The difference between them being that noise is injected before each layer in the reconstruction side. The upsampling part of this branch then tries to reconstruct these inputs to be as they were before the noise was added. This is the same idea as in [ladder networks](https://arxiv.org/abs/1507.02672), where it is explained in more detail. 

These sub-networks correspond to the code in [`network.py`](https://github.com/NaturalHistoryMuseum/semantic-segmentation/blob/e2306f41b46447e2c2b878c23a094dc7d99f8226/segmentation/network.py): `DenseEmbedding` is the shared embedding network (red) and `Reconstruction` is the denoising network (green). The entire network is then contained by the `SemanticInstanceSegmentation` module.

### Layers

In the diagram, **f<sup>(1)</sup>** and **f<sup>(2)</sup>** represent smaller networks consisting of the lowest layers of a ResNet model that has been pretrained on ImageNet; they are divided up to enable denoising losses. **f<sup>(3)</sup>** is also a network, this time consisting of atrous convolution layers of decreasing sizes - an architecture described in [Rethinking Atrous Convolution for Semantic Image Segmentation](https://arxiv.org/abs/1706.05587). The branches **h<sup>(1)</sup>** and **h<sup>(2)</sup>** are simple two-layer CNNs.

## Data flow

### Training and testing
The network is used slightly differently depending on the type of input:
* For **labelled data** - images with corresponding class maps and instance maps - the entire network is used. Input data *x* is fed forward through the network such that there are outputs y<sub>classes</sub>, y<sub>instances</sub>, and x̂ which represent the predicted class map, predicted instance map, and denoised input respectively. These can be compared with the ground truth data to find the costs - including C<sub>1</sub> and C<sub>2</sub>.
* For **unlabelled data** - only images - then only the reconstruction branch is used, and the only costs are C<sub>1</sub> and C<sub>2</sub>.

### Inference
For predicting classes and instances for a new image, only the segmentation branch is necessary and so there is less computation than at training time. This is the done using the `forward_clean(self, x)` method of `SemanticInstanceSegmentation`.