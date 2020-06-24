# Introduction
One can design a neural network to learn to predict the outcome of basic logic. I know this because I have done it myself! In this tutorial, I will demonstrate how to instantiate, train and use a tinymind neural network to learn to predict: XOR, OR, AND, as well as NOR. I will also demonstrate storing off the trained neural network parameters for later use in a new instance of the neural network.

For a detailed description of how tinymind implements neural networks see: [Tinymind Neural Networks](https://github.com/intel/cppnnml/wiki/Tinymind-Neural-Networks)
# Neural Network For Logic Prediction
In the neural network unit test, there are a handful of tests which ensure the neural network code is functioning properly by training them to predict: XOR, OR, AND, as well as NOR. There are tests which train and test the network as well as tests which load previously-trained network weights and run new data thru those networks to ensure they are predicting correctly.