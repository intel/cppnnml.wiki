# Setup
Tinymind has been compiled to run both on PCs, running either Linux or Windows, as well as within embedded systems. To get familiar with the code, I would suggest getting the unit tests building and running successfully. To do this, you will need to download the [Boost C++ Libraries](https://www.boost.org/) and unzip them onto your development system. Once you've done that, you need to ensure that you configure your build system.

# Include paths
To build the unit tests, you'll need to add the cpp folder within the directory where you've cloned cppnnml to your include path. This folder contains all of the C++ template header files (.hpp) as well as the one .cpp file (lookupTables.cpp) that you will need if you're going to compile and run neural networks unit test. You'll also need to make sure to add the directory where you've placed the Boost C++ libraries to your include path.

# Preprocessor
Depending upon the unit test you're building, you will need to ensure certain preprocessor symbols are defined.
## Q-Format
The Q-Format unit test needs the preprocessor symbol, `ENABLE_OSTREAMS`, defined. This is due to the Boost C++ unit test library. It needs to be able to out expected and actual values during unit tests.
## Q-Learning
The Q-Learning unit test also needs the preprocessor symbol, `ENABLE_OSTREAMS`, defined. Since the unit tests uses [Q-Format](https://github.com/intel/cppnnml/wiki/Q-Format) types, we need to define the stream operator for the unit test builds.