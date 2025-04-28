# Rethinking
After doing some research I found my nsynth style network is probably not the best choice for this class. A more workable network for this class would be RAVE: A variational autoencoder for fast and high-quality neural audio synthesis. Unlike the autoregressive model of NSYNTH which is very (very) slow, this network is a variational autoencoder which encodes an audio sample into 64 latent space variables and decodes them into an audio wav of size 256, or 5.8 ms @ a sampling rate of 44.1 kHz. Typically in VAEs, the encoder network is primarily used training, or live audio processing. Because of this I'm going to just focus on implementing the decoder network.

# Implementing in HW
I'm still working at understanding the overall network, but today I'm going to try and implement the conv1d layer from the residual stack.

![image](https://github.com/user-attachments/assets/3d1d6ea2-58e6-4fe3-934e-1a7f5692569b)

This will be a toy(ish) example related to the real network but it will be essentially be a 1d convolution that will be parallelized for each input channel (latent variable). For each time step, the kernel of size 3 will be applied to the input and the output will be the sum of all inputs. 

## Python implementation
I had AI generate a python version of this first to compare it to. 

