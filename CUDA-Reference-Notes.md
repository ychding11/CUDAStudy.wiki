Welcome to the CUDAStudy wiki!
## Memo
- How PTX are designed? 
- How does nvcc compile cuda source code? 
- Application's choice about how to use cuda.
- What is the "Just-In-Time" compilation for PTX code?
- How about CUDA binary's compatibility?
- How about PTX's compatibility with "compute capability"?
- What's about 64-bit device code? Does it really has any advantage?
- How to check asynchronous errors? _**Clear global error variable, launch asynchronous call, synchronize device, fetch error variable.**_

***

- CUDA has no explicit initialize code, so what happens after launching a kernel? What would CUDA runtime do?
- The concept of "p-rimary context" of CUDA is a kind of abstract. It is shared by all host threads of an application.
- cudaDeviceReset() destroys the primary context.
- "linear memory" and "CUDA array".
- How to interpret "40-bit" device address space.
- "Pitch", size of a row elements in byte.
- "__shared__", shared memory size is determined at compiling stage.
- "page-locked host memory", "write-combing memory", "mapped memory".


## References.
- [CUDA C Programming Guide@Nvidia](http://docs.nvidia.com/cuda/pdf/CUDA_C_Programming_Guide.pdf)
- [**getopt** and **getopt_long** on windows@github](https://github.com/takamin/win-c)
