Welcome to the CUDAStudy wiki!
## Memo
- How PTX are designed? 
- How does nvcc compile cuda source code? 
- Application's choice about how to use cuda.
- What is the "Just-In-Time" compilation for PTX code?
- How about CUDA binary's compatibility?
- How about PTX's compatibility with "compute capability"? "compute capability" == "SM Version"
- What's about 64-bit device code? Does it really has any advantage?
- How to check asynchronous errors? _**Clear global error variable, launch asynchronous call, synchronize device, fetch error variable.**_

***

- CUDA has no explicit initialize code, so what happens after launching a kernel? What would CUDA runtime do?
- The concept of "primary context" of CUDA is a kind of abstract. It is shared by all host threads of an application.
- Host thread maintains "CUDA Context" by a stack.
- "CUDA Context" is analogous to "Process" in OS as a collection of **distinct address space, resources, data and operations**. It is managed by usage count.
- **cudaDeviceReset()** destroys the primary context.
- "linear memory" and "CUDA array".
- How to interpret "40-bit" device address space.
- "Pitch", size of a row elements in byte.
- "__shared__", shared memory size is determined at compiling stage.
- "page-locked host memory", "write-combing memory", "mapped memory".

***

- "Dynamic Parallelism", CUDA kernel can create new kernel.
- "a parent block launchs a child grid." It is not granteed child grid begin executing.
- "cocurrency between blocks" is unsafe.

## References.
- [CUDA C Programming Guide@Nvidia](http://docs.nvidia.com/cuda/pdf/CUDA_C_Programming_Guide.pdf)
- [**getopt** and **getopt_long** on windows@github](https://github.com/takamin/win-c)
- [explaination about **getopt** and **getopt_long**](http://blog.zhangjikai.com/2016/03/05/%E3%80%90C%E3%80%91%E8%A7%A3%E6%9E%90%E5%91%BD%E4%BB%A4%E8%A1%8C%E5%8F%82%E6%95%B0--getopt%E5%92%8Cgetopt_long/)
