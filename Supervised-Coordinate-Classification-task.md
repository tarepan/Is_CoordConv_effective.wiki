# about task
(x,y) -> one-hot picture  
more precisely,  
(x, y) {整数 0-63} -> 
## data split
* uniform: same train/test data distribution
* quadrant: biased data distribution

# meaning and significance
this task == multi-class classification  
this task ~ high level latent -> pixel  

# Network architecture
## conv CNN
(x,y) => 6x Deconv layer => softmax  
6 Deconv layer (2^6 => 64x64 image)  
N<sub>c</sub>: (input) -> 64*c -> 64*c -> 64*c -> 32*c -> 32*c -> 1   (c= 1 || 2)  

# hyper parameter & training
softmax output with CE loss with Adam optimizer  
minibatch: 16 and 32  
learning rate: 10% drop per 200 epoch from 4 times  

# Results
surprisingly, max test accuracy is 86%!!  
CoordConv is faster and accurate (easily go to 100% test accuracy!!)  
