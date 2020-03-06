Welcome to the learn-cuda wiki!

A normal pipleline in jetson applications: 

1) move one image inside CPU memory from somewhere to GPU
2) a kernel to process the image; 
3) move the image from GPU to CPU.

In real application, the pipeline will move on and on. We will try to improve the performance to handle more images per second from camera. Tricks will be applied to the "original" code and tested on jetson Nano and xavier. The old fashion(clock_gettime) way, event in CUDA and nvprof are used as the profiling tools. As clock_gettime and "event" in CUDA actually have the same number, we only record one set of numbers. nvprof is quite different so that we have to have a separate part to analysis the result.




 





