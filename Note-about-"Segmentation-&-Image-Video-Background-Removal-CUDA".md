## Segmentation 
- It is one of the main steps in image processing, dividing a digital image into multiple regions.
  - to analyze those region
  - to distinguish different objects in the image
  - determine the quality of further image processing process
  - Threshold, Edge, and Region based
- Two basic parameters for image segmentation algorithm
   - the property of a pixel in an image
   - information of pixels near to that pixel

## Concepts
- pixel set of Background, pixel set of Foreground.
- spatial constraint
- color constraint
- Gaussian Mixture Model
- RGB Histogram Model

## Segmentation
- Statement
  - input : 
     - Probabilities for colors to belong to FG / BG
     - Some pixels classified as FG / BG by the user
     - A lot of pixels where we don’t know the class
  - output:
    - Classify all pixels as either FG or BG
### Naive Solution
- Max Probability
- Each pixel for itself without context information
- Very noisy
### Edge Aware Segmentation
1. Intuition: Segmentation boundaries should be at image edges
1. Decision depends on neighborhood labels: Similar Color, Different Color
### Graph Cut Segmentation
1. Not clear its statement

## Resources
- [A Survey:Image Segmentation Techniques, pdf](http://ijfcc.org/papers/274-B317.pdf)
- [Interactive Graph Cuts for Optimal Boundary & Region Segmentation of Objects in N-D Images, pdf](http://vision.stanford.edu/teaching/cs231b_spring1213/papers/ICCV03_BoykovJolly.pdf)
- [Image-Video-Background-Removal@GTC2012](http://on-demand.gputechconf.com/gtc/2012/presentations/S0052-Fast-High-Quality-Image-Video-Background-Removal-with-CUDA.pdf)
- [graph-cut-for-image-segmentation@Matlab Implementation](https://ww2.mathworks.cn/matlabcentral/fileexchange/40669-graph-cut-for-image-segmentation)
- [code-for-image-segmentation-of-Computer Vision Research Group@the University of Western Ontario](http://vision.csd.uwo.ca/code/)
- [Software by Vladimir Kolmogorov@IST, Austria](http://pub.ist.ac.at/~vnk/software.html)