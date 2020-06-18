# Introduction
One can design a neural network to learn to predict the outcome of basic logic. I know this because I have done it myself! In this tutorial, I will demonstrate how to instantiate, train and use a tinymind neural network to learn to predict: XOR, OR, AND, as well as NOR. I will also demonstrate storing off the trained neural network parameters for later use in a new instance of the neural network.
# Tinymind Neural Networks
Neural networks within tinymind are defined thru template parameters, both types as well as policy classes. Since the code is implemented using C++ templates, this allows us to instantiate very small neural networks. You only compile what you want and do not need to lug around a huge runtime library which contains a bunch of code you may never use. You can define a very specific set of neural network(s) for a very specific set of type(s) and that's all you get.
## Neural Network Template Parameters

`template<`       
`typename ValueType,`

`size_t NumberOfInputs,`

`size_t NumberOfHiddenLayers,`

`size_t NumberOfNeuronsInHiddenLayers,`

`size_t NumberOfOutputs,`

`typename TransferFunctionsPolicy,`

`bool IsTrainable = true,`

`size_t BatchSize = 1,`

`bool HasRecurrentLayer = false,`

`hiddenLayerConfiguration_e HiddenLayerConfig = NonRecurrentHiddenLayerConfig,`

`size_t RecurrentConnectionDepth = 0,`

`outputLayerConfiguration_e OutputLayerConfiguration = FeedForwardOutputLayerConfiguration`

`>`

`class MultilayerPerceptron`

`{`

`...`

**ValueType** - The underlying value type used by the neural network. It could be: int, float, or some other user-defined type like a QValue type. Any type will work as long as it supports the required operators.

**NumberOfInputs** - Number of input neurons in the neural network.

**NumberOfHiddenLayers** - Number of neural network hidden layers.

**NumberOfNeuronsInHiddenLayers** - Number of neurons in the hidden layers. At this time all hidden layers must have the same number of neurons.

**NumberOfOutputs** - Number of output neurons in the neural network.

**TransferFunctionsPolicy** - Policy class which provides certain functionality the neural network needs: Random number generation, initial weight values, neural network activation functions, etc.

**IsTrainable** - Compile time flag to indicate whether or not the neural network is trainable. Non-trainable neural networks consume less space as code and data required for trainable neural networks is not compiled into the binary image. Tinymind neural networks can have their weights, biases, etc. loaded from the outside world so that non-trainable neural networks can have their values initialized to trained ones.

**BatchSize** - Batch size for trainable neural networks who want to accumulate a BatchSize amount of samples before training.

**HasRecurrentLayer** - Compile time flag which configures the neural network's hidden as either purely feed-forward or recurrent.

**HiddenLayerConfig** - Hidden layer configuration parameter to choose between: Feed-forward, simple recurrent, GRU, or LSTM hidden layer type.

**RecurrentConnectionDepth** - Recurrent connection depth(i.e. number of backwards time steps to save in the recurrent layer).

**OutputLayerConfiguration** - Output layer configuration which configures the neural network's output layer as either feed forward or classifier type.

## Neural Network Class Diagram
![Neural Network Class Diagram](https://github.com/intel/cppnnml/blob/master/uml/nn/nn_class.png)