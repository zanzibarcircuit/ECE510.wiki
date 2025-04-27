# Introduction
This week we're looking at CUDA. I chose to do Challenge 14, implementing the Fibonacci sequence in both normal Python and CUDA. I pay for Colab Premium, which means I have access to multiple GPUs and TPUs. I'm hopefully going to try implementing it on a couple of different accelerators and see which one is fastest.

# Basic Python Implementation
Below is my basic recursive Python implementation.

```python
def fib(n):
    if n <= 1:
        return n 
    else:
        return fib(n-1) + fib(n-2)
```

It's the function you'd use if you’re learning about recursion for the first time. It is **VERY SLOW**. I tested `fib(10)` and `fib(30)` and it took 167 ns and 166 ms, respectively. I also attempted to calculate `fib(50)` and `fib(80)` — and I've been running `fib(50)` for ~5 minutes already with no end in sight. I'll let it run for now while I work on my CUDA version, but I don't expect `fib(80)` to ever complete.

# CUDA Kernel
## Overhead
After asking AI for some help, it looks like the overhead and general flow of the program should be:

1. Allocate memory on GPU
2. Copy inputs to GPU
3. Launch a kernel where `fib` is parallelized across multiple threads
4. Copy results back to CPU

I've never done CUDA coding before. Whenever I've used GPUs in the past, it was as simple as copying my data and network to the GPU, and it handled the parallelization internally. I asked AI if CUDA would just work "as is" in Colab, but it looks like I needed to create a `.cu` file and compile it manually.

## Kernel
The kernel was as follows:

```cpp
__global__ void fib_kernel(int* output, int n) {
    int idx = blockIdx.x * blockDim.x + threadIdx.x;
    if (idx >= n) return;

    if (idx == 0) {
        output[idx] = 0;
    }
    else if (idx == 1) {
        output[idx] = 1;
    }
    else {
        int a = 0, b = 1, c;
        for (int i = 2; i <= idx; i++) {
            c = a + b;
            a = b;
            b = c;
        }
        output[idx] = b;
    }
}
```

It's similar to what we saw in class with matrix operations. We have an `idx` to keep track of which Fibonacci number each thread is calculating. The function simply calculates the Fibonacci numbers from 2 up to `idx`. It’s the **non-recursive** implementation of Fibonacci.

## Implementation
The main function was:

```cpp
int main() {
    const int N = 20;
    int* d_output;
    int* h_output = new int[N];

    cudaMalloc(&d_output, N * sizeof(int));

    int threadsPerBlock = 256;
    int blocks = (N + threadsPerBlock - 1) / threadsPerBlock;
    fib_kernel<<<blocks, threadsPerBlock>>>(d_output, N);

    cudaMemcpy(h_output, d_output, N * sizeof(int), cudaMemcpyDeviceToHost);

    for (int i = 0; i < N; ++i) {
        std::cout << "fib(" << i << ") = " << h_output[i] << std::endl;
    }

    cudaFree(d_output);
    delete[] h_output;

    return 0;
}
```

In the main function, we define the `N` we will calculate and allocate memory on both the CPU and GPU. We then choose 256 threads per block and calculate the number of blocks we need. (In this case, about 1.07 blocks, so we round up to 2.)  
We call the kernel, and after completion, copy the output back to the CPU. Then we free up memory.

## Working in Colab
To get this working in Colab, the above kernel and main had to be compiled as a `.cu` file and compiled using the Nvidia CUDA compiler (`nvcc`).

Unfortunately, **THIS DIDN'T WORK**!

No matter what I tried, I couldn't get this working. I got the following error:

```
GPUassert: CUDA driver version is insufficient for CUDA runtime version
```

This means the CUDA version installed in Colab was too old for the CUDA runtime my program required.

# Switching to CuPy
At this point, I switched over to using **CuPy** at the suggestion of AI. Instead of relying on compiling everything myself (and having that depend on the system's GPU driver), CuPy uses precompiled libraries that match the running driver. 

I don't know exactly how it works behind the scenes, but it **worked** using the following in place of my C++ `main()`:

```python
n = 10
start = time.time()
output = cp.zeros(n, dtype=cp.int32)

threads_per_block = 256
blocks_per_grid = (n + threads_per_block - 1) // threads_per_block
fib_kernel((blocks_per_grid,), (threads_per_block,), (output, n))

cp.cuda.Device(0).synchronize()
end = time.time()

print(f"Time taken: {end - start} seconds")
print(cp.asnumpy(output))
```

This was **a lot easier** than compiling myself. CuPy handled all the overhead, and I was able to calculate the times below for the various Nvidia GPUs.

Note that I also tried running it on TPUs, but that required a different process, and I wasn't able to get it working.

The three GPUs (T4, P100, A100) were comparable for smaller Fibonacci numbers, but for larger calculations like `2^22`, the **A100** was by far the fastest.  
It’s wild how fast these things are! I added my colab notebook into my main directory. 

![image](https://github.com/user-attachments/assets/3a59e18f-e7ec-4c63-bf99-70c4eba1fcbb)
