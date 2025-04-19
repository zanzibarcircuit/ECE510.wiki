# Introduction
I chose to do Challenge #10. Just a quick look at the code shows me it's q learning, where using a q table, an agent navigates through a space as determined by the most prudent action according to the q table. It updates the q table as it goes using the q learning algorithm and the punishment or reward it receives for action. I first gave chatGPT the code and asked for optimization as requested in the challenge. 

# Bottlenecks (SW)
## 1. Full Q-table Copying Each Episode
The issue with copying the whole q table is obvious. As the state-action space grows copying will take longer and longer. ChatGPT says we can edit the q table in place or update the only entry that changes. This seems feasible to me. This is a software issue, not necessarily something that can be optimized in hardware. I suppose it is wise to first see how we can update the algorithm in it's pure form. 

## 2. Dictionaries used instead of 
Dictionaries are used as the data structure for the q table instead of numpy arrays. Dictionary hashing is slow compared to direct memory access which is provided in numpy arrays. Again this is a software issues and it's clear this isn't the goal of the challenge. 

Let's ask it about hardware and see what it thinks. 

# Bottlenecks (HW)
I asked for the bottlenecks that would come up if I were to implement this in hardware and it gave me a different list as one would expect. It gave me a long list and I asked it for the most valuable ways I could accelerate q learning in hardware.

## Replace the dictionary Q-table with 3D BRAM Array
This one is actually similar to the first suggestion in the SW bottleneck in that slow hash based random access is being used when we could use a 3D BRAM. I don't know what a 3D BRAM is so I asked and understood it just as a 3d array stored in RAM with logic to handle 3 dimensions of indexing and not a special RAM block. I think this makes sense and is the most critical speedup we could get according to chatGPT. I also realized I didn't really understand hashing here, which means taking the dict key, making it into a 'big, weird number' and using that number to look in multiple places to see if it's the right one. Sounds a lot more complicated than direct indexing.

## Convert Floating-Point Math to Fixed-Point
Given my real lack of familiarity with computer HW (I'm in the ML/SP track), I understand that this is converting the floating point numbers to integers of some kind. There are apparently a few integer (fixed-point) integer formats to pick from. I learned that this algorithm uses values between -5 and 1 with multipliers alpha = 0.5 and gamma = 0.9. ChatGPT suggested Q4.12. To my understanding this let's the algorihtnm 
`Q(s,a) = (1 - alpha) * Q(s,a) + alpha * (reward + gamma * max(Q(s’,a’)))` be down with a shift, sum, and clip. This is what was discussed in class a bit and should result in a real speedup and makes sense, but would need to be tested on a real dataset to evaluate performance and if resolution is appropriate. 

## Parallel Max Q-value Computation (Reduction Tree)
This is classic HW acceleration thinking. Instead of serially going through each action and evaluating it's impact,  we can parallelize them and check 4 actions at once. Given what I understand about the algorithm, this makes sense given that we're only looking at 4 actions. I wonder what the limit of parallelization would be for more actions. 









