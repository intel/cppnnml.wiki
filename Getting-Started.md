# Setup
Tinymind has been compiled to run both on PCs, running either Linux or Windows, as well as within embedded systems. To get familiar with the code, I would suggest getting the unit tests building and running successfully. To do this, you will need to download the [Boost C++ Libraries](https://www.boost.org/) and unzip them onto your development system. Once you've done that, you need to ensure that you configure your build system.

Here I will be taking a minimalist approach. I will be documenting how to build each unit test project on the command line under Linux. If you want something fancier like CMake, VSCode, Visual Studio, etc. then you should be able to use this simple example as a guide for how to set up your build system of choice.

For this post I was using g++ (Ubuntu 7.5.0-3ubuntu1~18.04) 7.5.0.

# Include paths
To build the unit tests, you'll need to add the cpp folder within the directory where you've cloned cppnnml to your include path. This folder contains all of the C++ template header files (.hpp) as well as the one .cpp file (lookupTables.cpp) that you will need if you're going to compile and run neural networks unit test. You'll also need to make sure to add the directory where you've placed the Boost C++ libraries to your include path.

# Preprocessor
Depending upon the unit test you're building, you will need to ensure certain preprocessor symbols are defined.
## Q-Format
The [Q-Format](https://github.com/intel/cppnnml/wiki/Q-Format) unit test needs the preprocessor symbol, `ENABLE_OSTREAMS`, defined. This is due to the Boost C++ unit test library. It needs to be able to out expected and actual values during unit tests. Starting at the repo base directory, navigate to unit_test\qformat and issue the following command to compile the unit test:

`g++ -o qformat_unit_test qformat_unit_test.cpp -DENABLE_OSTREAMS -I../../cpp -I~/code/boost_1_73_0`

You can see that I have installed the Boost C++ libraries version 1.73.0 at ~/code. If you have the libraries installed 
elsewhere you will need to specify that path. If you have them install under /usr/include/boost, you can leave this include path off of the command line altogether.

If everything is configured correctly, you should see:

`Running 10 test cases...`

`*** No errors detected`


## Q-Learning
The Q-Learning unit test also needs the preprocessor symbol, `ENABLE_OSTREAMS`, defined. Since the unit tests uses [Q-Format](https://github.com/intel/cppnnml/wiki/Q-Format) types, we need to define the stream operator for the unit test builds. Starting at the repo base directory, navigate to unit_test\qlearn and issue the following command to compile the unit test:

`g++ -o qlearn_unit_test qlearn_unit_test.cpp -DENABLE_OSTREAMS -I../../cpp -I~/code/boost_1_73_0`

Again, you can see that I have installed the Boost C++ libraries version 1.73.0 at ~/code. If you have the libraries installed elsewhere you will need to specify that path. If you have them install under /usr/include/boost, you can leave this include path off of the command line altogether.

If everything is configured correctly, you should see:

`Running 12 test cases...`

`*** No errors detected`
