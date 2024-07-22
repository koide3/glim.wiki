## Installation

###  CMake 3.22 or higher is required.

Install cmake 3.22 or later by following: https://apt.kitware.com/


## Run-time

### CUDA driver version is insufficient for CUDA runtime version

1. Check the compute capability your GPU is supporting : https://arnon.dk/matching-sm-architectures-arch-and-gencode-for-various-nvidia-cards/
2. Check `CMAKE_CUDA_ARCHITECTURES` printed during cmake.
3. Override `CMAKE_CUDA_ARCHITECTURES` if necessary (e.g., `cmake .. -DBUILD_WITH_CUDA=ON -DCMAKE_CUDA_ARCHITECTURES=87`)