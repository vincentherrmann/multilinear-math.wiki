## feedforward neural network
The architecture of a very simple feedforward neural net can be seen in this graphic:
![Feedforward Net](https://github.com/vincentherrmann/multilinear-math/blob/master/Resources/BackpropGraph.jpg)

Each layer of a neural net implements `ParametricTensorFunction` protocol. As input layer, the `NeuralNetLayer` base class can be used. It has no parameters, it simply feeds the input into the activation function (a property, which must implement the `ActivationFunction` protocol). The result is stored as `currentActivation`, it will be needed when calculating the gradient. The activations are also sent as output of this layer. The gradient with respect to the input is calculated by multiplying the output gradient with the 