# Introduction
After doing some research I looked at attempting to accelerate the wavenet-style autoencoder google uses for their magenta nsynth project. (https://arxiv.org/pdf/1704.01279). Some issues I'm running into early on is that it's an autoregressive model, which means that audio is generated on a per sample basis and is inherently sequential rather than parallelized. I'm wondering if this is a bad project to accelerate given that parallelization is sort of the point of this class. 

![image](https://github.com/user-attachments/assets/c4186808-b1d3-40b3-b7b9-a38c233bcd14)

## 1. 
Regardless I attempted to profile this and found it might be too complicated for what I'm trying to learn here. I asked chatgpt to create a similar network in pytorch that would be easier to understand. After profiling I learned the convolution was the time intensive bottleneck. In the network chatgpt built conv1d was the bottlneck function. In a generation of 1024 samples, it took more than 75% of the time or .163 S of .215 total seconds. Chatgpt estimates I can speed this up by 130x so effectively removing the convolution time from the overall design. If I accelerate the rest (padding/activations/adds), which chat gpt beleives could be sped up by 10-15x, I could make it real time. Right now it takes .215 seconds to generate .0625 seconds of audio. If we were able to just speed the conv block up by 100x, we could effectively generate in real time. I think for the sake of the course though let's plan on doing both to give us a ~10x increase on speed and generate .0625 seconds of audio every .0215,m around 3x faster than real time. 

## 2.
1 covolution takes .163 seconds / 123 convlutions (per profiler) 




