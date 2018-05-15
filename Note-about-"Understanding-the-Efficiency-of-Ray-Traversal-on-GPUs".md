### fact
- elementary ray tracing operations: **acceleration structure traversal and primitive intersection**.

### what the paper focus
- what currently limits the performance of **acceleration structure traversal** and **primitive intersection** on GPUs?
  > - whether the performance is primarily limited by computation, memory bandwidth, or perhaps something else?
  > - depend on various aspects, including the scene, acceleration structure, viewpoint, and ray load characteristics.

### What the paper not focused.
- focuses exclusively on the efficiency of trace() on GPUs. 
- not discuss shading, which may or may not be a major cost depending on the application.
- not discuss the important task of building and maintaining acceleration structures.

### Setup
- use bounding volume hierarchy (BVH)
- use Woop’s unit triangle intersection test [Woop 2004]. 
- The ray-box and ray-triangle tests were optimized in CUDA 2.1
- The BVH was built using the greedy surface-area heuristic with maximum leaf node size 8 for all scenes.
 
- use a thread block size of 192.
- Rays were assigned to warps following the Morton order (aka Z-curve). 
- All data was stored as array-of-structures, and nodes were fetched through a 1D texture.

## Reference
- [Understanding the Efficiency of Ray Traversal on GPUs @ Siggraph2009](https://users.aalto.fi/~ailat1/publications/aila2009hpg_paper.pdf)