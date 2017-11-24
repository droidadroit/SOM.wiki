**Self organizing map** is an unsupervised learning algorithm used in reducing the dimensions of data and clustering data. It maintains a topological relationship among the clusters (i.e. similar regions are clustered close to each other).

## Architecture of an SOM  

![](https://ars.els-cdn.com/content/image/1-s2.0-S0026271415301657-gr1.jpg)  
  
Neurons or nodes are organized in an array (or lattice), which is typically 1-D or 2-D. All the neurons are connected fully to the input vector. There are no lateral connections among the neurons. Each node has a unique topological position and a weight vector having same dimension as the input vector.  

**_From the context of image compression using vector quantization, `n` is the dimension of each image block. The number of neurons in the lattice is the number of clusters the image vectors are divided into._**  

## Algorithm  
1. **Weight initialization**  
Each node’s weight is initialized based on the type of data we use.  

2. **Calculate the Best Matching Unit (BMU)**  
Find the weight vector that is closest to the input pattern `x`. The corresponding neuron is called winner neuron. We commonly use Euclidean distance to find the closest vector.  
![eqn1](https://latex.codecogs.com/gif.latex?D%5E%7B2%7D%20%3D%20%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%5Cleft%20%28%20x_i%20-%20w_i%20%5Cright%20%29%5E%7B2%7D)  
where `D` is the euclidean distance.  

3. **Determine the neighborhood of the winning neuron** 
This algorithm features the reduction of neighborhood area with time (or iterations). This decay is exponential.  
![eqn2](https://latex.codecogs.com/gif.latex?%5Csigma%20%28t%29%20%3D%20%5Csigma%20_0%20e%5E%7B-%5Cfrac%7Bt%7D%7B%5Ctau%20%7D%7D)  
where `t`=1,2,3,.., ![](https://latex.codecogs.com/gif.latex?%5Csigma%20_0) = initial width of the lattice and ![](https://latex.codecogs.com/gif.latex?%5Ctau) = time constant.  
Initially, the neighborhood contains most of the nodes of the lattice. Eventually, the neighborhood shrinks to the BMU itself. The amount of influence a node's distance from the BMU has on its learning is given by   
![eqn3](https://latex.codecogs.com/gif.latex?%5Csigma%20%28t%29%3De%5E%7B-%5Cfrac%7Bdist%5E%7B2%7D%7D%7B2%5Csigma%20%5E%7B2%7D%28t%29%7D%7D)   
where `dist` = euclidean distance between a node and the BMU.  
4. **Weight adaptation**  
The weight of nodes in the neighborhood region of the BMU is updated as follow.  
![](https://latex.codecogs.com/gif.latex?W%28t&plus;1%29%20%3D%20W%28t%29%20&plus;%20L%28t%29*%5CTheta%20%28t%29*%28x%28t%29%20-%20W%28t%29%29)  
where `t`=iteration number and ![](https://latex.codecogs.com/gif.latex?L%28t%29) = learning rate.  
Learning rate decreases with time as follow.  
![](https://latex.codecogs.com/gif.latex?L%28t%29%3DL_0%20e%5E%7B-%5Cfrac%7Bt%7D%7B%5Ctau%20%7D%7D)  
where ![](https://latex.codecogs.com/gif.latex?L_0) is the initial learning rate.  

This algorithm can be expressed in terms of encoder-decoder model used in vector quantization. At encoding, we find out the Best Matching Unit (BMU) or the winner neuron. In the lattice of neurons, each neuron is assigned a codeword. The codeword corresponding to the winning neuron is transmitted to the decoder. At decoding, we have to find the reconstruction vector from the received codeword. This reconstruction vector is the weight vector corresponding to
the winning neuron.


