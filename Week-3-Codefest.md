# Introduction
After doing some research I looked at attempting to accelerate the wavenet-style autoencoder google uses for their magenta nsynth project. (https://arxiv.org/pdf/1704.01279). Some issues I'm running into early on is that it's an autoregressive model, which means that audio is generated on a per sample basis and is inherently sequential rather than parallelized. I'm wondering if this is a bad project to accelerate given that parallelization is sort of the point of this class. 

![image](https://github.com/user-attachments/assets/c4186808-b1d3-40b3-b7b9-a38c233bcd14)

## 1. 
Regardless I attempted to profile this and found it might be too complicated for what I'm trying to learn here. I asked chatgpt to create a similar network in pytorch that would be easier to understand. After profiling I learned the convolution was the time intensive bottleneck. In the network chatgpt built conv1d was the bottlneck function. In a generation of 1024 samples, it took more than 75% of the time or .163 S of .215 total seconds. Chatgpt estimates I can speed this up by 130x so effectively removing the convolution time from the overall design. If I accelerate the rest (padding/activations/adds), which chat gpt beleives could be sped up by 10-15x, I could make it real time. Right now it takes .215 seconds to generate .0625 seconds of audio. If we were able to just speed the conv block up by 100x, we could effectively generate in real time. I think for the sake of the course though let's plan on doing both to give us a ~10x increase on speed and generate .0625 seconds of audio every .0215m around 3x faster than real time. 

## 2, 3, 4
I have decided to accelerate both the dilated convolution and the additional mathematical operations of the network to an FPGA. As discussed, this should give me a 10x on speed and 3x better than real time. Assuming we're using the PCIe Gen4 and looking at 2 seconds of data (a normal drum sample) @ 16 kB, we'd be offloading a tensor of size (1, 256, 32000) with 4 bytes of resolution so 32.77 MB. THis would be the same to and from the device so 32.77 MB x 2 = 65.54 MB. At a speed of 14 GB/s, we'd have 65.54 MB / 14000 MB/s = 4.68 mS. Given that we're expecting a 10X increase from acceleration, and looking at our baseline of .0215 for 1/16 of a second, we'd be looking at .688 S (2 Seconds of audio data) + .00468 S = .69268 S. The data routing is negligible given the speed up so we should be good!

## 5 
ChatGPT suggested I use a combination of PyMTL3 and MyHDL and in the spirit of the class I decided why not. It's rationale was that I use PyMTL3 to write the convolution module and then use MyHDL to verify that the HW implementation works in the torch model. I then asked chatGPT to help me implement the the convolution block in PyMTL3. 

## 6 and 7
I attempted to get a 1d convolution block
[CF3.transcript.pdf](https://github.com/user-attachments/files/19830438/CF3.transcript.pdf)
 working in MyHDL but after a protracted conversation with chatgpt it couldn't implement this in HDL and match the output. Not sure why. 
`def conv1d_reference(x, w, b=0):
    """
    Naive 1D convolution (no padding, stride=1).
    x: input signal, shape (T,)
    w: kernel weights, shape (K,)
    b: bias term (scalar)
    returns: output signal, shape (T - K + 1,)
    """
    K = len(w)
    T = len(x)
    y = np.zeros(T - K + 1)
    for i in range(T - K + 1):
        y[i] = np.sum(x[i:i+K] * w) + b
    return y
`

Anyway, to test my design flow, I had chatGPT generate a testbench and implement this in HDL. The attached files are in my github and for right now I think that's enough. 