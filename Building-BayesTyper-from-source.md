#### Prerequisites ####
* gcc (c++11 support required)
* [CMake](https://cmake.org) (version 2.8.0 or higher)
* [Boost](http://www.boost.org) (tested with version 1.53.0, 1.56.0 and 1.59.0)

#### Compilation ####

1. `git clone https://github.com/bioinformatics-centre/BayesTyper.git`
2. `cd BayesTyper`
2. `mkdir build && cd build`
5. `cmake ..`
6. `make -j <threads>`

The compiled `bayesTyper` and `bayesTyperTools` binaries are located in the `bin` directory.
