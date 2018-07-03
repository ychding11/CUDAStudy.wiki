### fact
- elementary operations of ray tracing: **acceleration structure traversal** and **primitive intersection**.

### what the paper focus
- what currently limits the performance of **acceleration structure traversal** and **primitive intersection** on GPUs?
  > - whether the performance is primarily limited by computation, memory bandwidth, or perhaps something else?
  > - The answer depends on various aspects: scene, acceleration structure, viewpoint, and ray load characteristics.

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

### Simulator
- wrote a simulator that can estimate **upper bound** of performance obtainable on NVIDIA GPU or other wide SIMT machine
- dump the sequence of traversal, leaf, and triangle intersection operations required for each ray
- run the ray dump on simulator with a chosen ”scheduling” method and SIMD width, report SIMD efficiency and estimated execution speed
- all memory accesses are assumed to return immediately,therefore simulator provides a hard upper bound for the performance
- Simulators that model the latencies of memory subsystem as well as the latency hiding capabilities of the processor cores have other important uses, especially in guiding decisions about future architectures.

## Reference
- [Understanding the Efficiency of Ray Traversal on GPUs @ Siggraph2009](https://users.aalto.fi/~ailat1/publications/aila2009hpg_paper.pdf)