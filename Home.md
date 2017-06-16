Working on a solution to this posted problem:
https://www.kaggle.com/c/digit-recognizer

After a lot of offline investigation, the clearest answer to me is a convolutional neural network. The current code here is reflective of my initial investigation and approaches the problem with a non-convolutional neural network.

Work lined up for this repo:
- Clean up the code and create an artificial neural network class (named something like ANN) to handle the operations. The properties on this class should be the specific configurations of the network: number of nodes in the hidden layer, initial random numbers, deltas, ect...
- Create another class for the convolution step. Probably call it something like "convolution". Properties will be the window size (or step size) to use for the convolution.
- Create a class for pooling. Call it "pool". pretty self-explanatory. Again, properties will be details like window size.

In the very end I want the whole instantiation of the convolutional neural network to look something like:
new ANN(new pool(new convolution()))
The convolution gets fed into the pool. The pool gets fed into the neural net. The neural net *hopefully* spits out a nice answer.