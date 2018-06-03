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
- [Image-Video-Background-Removal@GTC2012](http://on-demand.gputechconf.com/gtc/2012/presentations/S0052-Fast-High-Quality-Image-Video-Background-Removal-with-CUDA.pdf)