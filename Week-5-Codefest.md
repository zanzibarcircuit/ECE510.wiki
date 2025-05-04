# Update on algorithm
I think I now have the general idea for my algorithm. It's an STFT based variational autoencoder that does a good job with reconstruction and soudns weird with a random latent space which is exactly what I wanted. Now I can focus on reducing the network and using some toy examples for the next few codefests as AI had a hard time generating system verilog for such a complicated network. Today's focus in on getting openlane up and running though.

# Openlane Newcomers and Colab Notebook
My background is a strange mix of high level hardware and low level fabrication process stuff so this is somewhat new to me. EFfectively what we want to do is use open source tools to translate our HDL code to silicon. I'm just going to go the colab route today as I've been more successful at that but based on how long this is taking it may be wise to do this on my computer. Openlane takes a long time to download and I don't want to have to do this everytime.

I got the the output of the example and it looks like this. 
![image](https://github.com/user-attachments/assets/d13ff658-135c-412f-8b5b-cd3679586109)

# Running a version of my algorithm
I had AI generate a sligthly dumbed down version of my decoder network. 
```python
class SimpleDecoder(nn.Module):
    def __init__(self, latent_dim=4):
        super().__init__()
        # 1) Fully-connected layer (4→4) with ReLU
        self.fc     = nn.Linear(latent_dim, latent_dim)
        # 2) ConvTranspose1d (1→1 channel) kernel=4, stride=2, pad=1
        self.deconv = nn.ConvTranspose1d(1, 1, kernel_size=4, stride=2, padding=1)
        # 3) Conv1d (1→1 channel) kernel=1
        self.conv1d = nn.Conv1d(1, 1, kernel_size=1)
```

I've attached my test bench and module code in my CF5 folder. Things were running well but It said I needed to increase my die size. I had a very hard time finding out how to do this. I'm giving up on this and doing an easier network like this MLP. 

```verilog
module spm (
  input  wire signed [15:0] in0,
  input  wire signed [15:0] in1,
  input  wire signed [15:0] in2,
  input  wire signed [15:0] in3,
  output reg  signed [15:0] out0,
  output reg  signed [15:0] out1,
  output reg  signed [15:0] out2,
  output reg  signed [15:0] out3
);

  // intermediates
  reg signed [15:0] h0, h1, h2, h3;
  integer acc;

  always @* begin
    // FC1: identity weights=1, bias=0, then ReLU
    acc = in0 + in1 + in2 + in3;
    h0  = (acc < 0) ? 0 : acc;

    acc = in0 + in1 + in2 + in3;
    h1  = (acc < 0) ? 0 : acc;

    acc = in0 + in1 + in2 + in3;
    h2  = (acc < 0) ? 0 : acc;

    acc = in0 + in1 + in2 + in3;
    h3  = (acc < 0) ? 0 : acc;

    // FC2: again identity weights=1, bias=0
    out0 = h0 + h1 + h2 + h3;
    out1 = h0 + h1 + h2 + h3;
    out2 = h0 + h1 + h2 + h3;
    out3 = h0 + h1 + h2 + h3;
  end
endmodule
```

But nope, I got the stupid die size issue again. Ive spent about an hour and a half on this issue. I'm just going to calculate the max frequency for the design that came with the colab notebook.

# Max frequency 
The following is the formula for our max frequency. 
![image](https://github.com/user-attachments/assets/72bc7f07-88f1-4a81-9d10-a6d05abce2c3)

In our case it's 0.0534 uS as seen in the following so a max frequency of around 100 Mhz. 
![image](https://github.com/user-attachments/assets/b6b20027-3083-4e0f-84b1-33c97bda3f6c)

#To do in the future
The following will help so I don't have to rely on online tools

1. Get Icarus so I don't have to use edaplayground
2. Get Vivado so I don't have to use openlane. 
3. Anything to avoid colabs weird temporary file structure. 

See you next wednesday. 





