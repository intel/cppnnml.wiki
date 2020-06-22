# Setup
Tinymind has been compiled to run both on PCs as well as within embedded systems. To get familiar with the code, I would suggest getting the unit tests building and running successfully. To do this, you will need to configure your build system.

# Include paths
To build your application, you'll need to point your build system to the cpp folder within the directory where you've cloned cppnnml. This folder contains all of the C++ template header files (.hpp) as well as the 1 .cpp file you will need if you're going to compile and run neural networks using [Q-Format](https://github.com/intel/cppnnml/wiki/Q-Format) types. If you're wanting to compile and run the unit tests, you'll need to download the [Boost C++ Libraries](https://www.boost.org/) and include that path as well.