# Introduction
Years ago, I began writing C++ template libraries with the goal of instantiating and running neural networks and machine learning algorithms within embedded systems. I did not have an FPU (floating point unit), GPU (graphics processing unit), or any vectorized instructions(e.g. SIMD) at my disposal so I needed to ensure I could run these algorithms with only a very simple CPU. Memory to store code and data was also highly constrained in my environment. I didn’t have room to store code and data that I wasn’t going to use.

My inspiration for these libraries was Andrei Alexandrescu’s Modern C++ Design. This book was my first exposure to the power of C++ templates and template metaprogramming. In the book he describes how to design your code using policy classes as template parameters to customize behavior. This fit my needs perfectly since I wanted the code to be scalable from one problem to the next (e.g. resolution, activation function(s), etc.) I also used this technique to make the code within these libraries as small and efficient as possible.

To demonstrate what my neural network library can do, I chose to implement a classic “hello world” kind of program for neural networks (xor.cpp). Here I will demonstrate how to instantiate and train a neural network to predict the outcome of the mathematical XOR function. We will generate and feed known data into the neural network and train it to become an XOR predictor. By inspecting the generated output file during compilation, we can prove to ourselves that the whole neural network and associated code and data occupies a bit under 4KB in the final image, assuming we turn on compiler optimizations.
# Q Format
To make the neural network super small and fast, we can’t afford the luxury of floating point. Plus, my hardware doesn’t have a floating point unit, which makes using floating point even more difficult. We need to use fixed-point numbers to solve this problem. Tinymind contains a C++ template library to help us here, Q Format. See this article for a full explanation of how it works. We declare the size and resolution of our Q-Format type like this
```
// Q-Format value type
static constexpr size_t NUMBER_OF_FIXED_BITS = 8;
static constexpr size_t NUMBER_OF_FRACTIONAL_BITS = 8;
typedef tinymind::QValue<NUMBER_OF_FIXED_BITS, NUMBER_OF_FRACTIONAL_BITS, true> ValueType;
```
We have now declared a signed fixed-point type which can represent the values -128 to 127.99609375. Our resolution is 2^(-8) or 0.00390625 since we are using 8 bits as our fraction part of our q-format number. You’ll see from this example that we’ll have plenty enough dynamic range and resolution to solve this problem without floating point. The fixed and fractional portion of the value are concatenated into a 16-bit field. As an example. the floating point number 1.5 will be represented at 0x180 in the q-format chosen above. This is becase the integer portion (1) is shifted up by the number of fractional bits (8), resulting in 0x100. We the OR in the number which represents half of the dynamic range for 8 bits (128 or 0x80 in hex).
Neural Network
We need to specify our neural network architecture. We do it as follows:
```
// Neural network architecture
static constexpr size_t NUMBER_OF_INPUTS = 2;
static constexpr size_t NUMBER_OF_HIDDEN_LAYERS = 1;
static constexpr size_t NUMBER_OF_NEURONS_PER_HIDDEN_LAYER = 3;
static constexpr size_t NUMBER_OF_OUTPUTS = 1;
```
We want a neural network with 2 input neurons, 1 hidden layer with 3 neurons in it, and 1 output neuron. The 2 input neurons will receive the streams of 1s and 0s from the training data. The output neuron outputs the predicted result of the operation. The hidden layer is the transfer function which learns to predict the result, given the input values and the known result.
A graphical view of the neural network is provided here:
[images/example_xor.png]