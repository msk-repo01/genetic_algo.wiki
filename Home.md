Genetic Algorithm (genetic_algo)
===============================
This is a C++ repository which contains generic implementation of [Genetic Algorithm](https://en.wikipedia.org/wiki/Genetic_algorithm) and its example applications for solving various constraint-satisfaction and optimization problems. Generality is one of the key features of this repository. It can be used to solve problems in a variety of problem domains. The problem specific parts have been isolated from the class containing the general algorithm. As a problem is selected, these problem specific parts get defined. For most of the common problems, you can use the implementation provided in the example applications.

## Overview
* [Repository Structure](#repository-structure)
* [Run Demo](#run-demo)
* [Minimize a function](#minimize-a-function)
* [Solve a different problem](#solve-a-different-problem)

## Repository Structure
- **include/** - contains ga header file and should be included in running all demo examples
- **src/examples/**
    - **n_queen/** - contains demo example of solving **nqueen problem**
    - **math_functions/**  - contains a general 2-variable **function_minimizer_ga** and demos of minimizing functions

## Run Demo
It uses some **C++11** features and would require a **C++11** compliant compiler for compilation. If you have already installed such compiler then you can compile the code and run demo as test.

For GNU compiler use _-std=c++11_ while compiling :
```
g++ -std=c++11
```

Once you have run demos, you are set. Next thing after running your demos would be to write short codes, like minimizing a function. Minimizing a function would only require a function to be defined and is the easiest thing to start with for working with simple GA.

## Minimize a function
If you have a 2-variable function to minimize then it is very easy to do so by using the **function_minimizer_ga** class. All you need to do is write a main class, define this function and run the **function_minimizer_ga**. 

```
// in file some_function_min.cpp

# include "function_minimizer_ga.h"    // this header file contains function_minimizer_ga definitions


double some_func(double x, double y)    // your function definitions
{
    // define function f_xy

    return f_xy;
}

int main()
{
    function_minimizer_ga some_func_min_ga(&some_func, xmin, ymin, xmax, ymax);

    some_func_min_ga.setParameters(200, 1000, 0.9, 0.02, -1, true);    // tune your ga parameters to get the best value

   // run your GA
   // and display the results

    return 0;
}
```

You have to add a method **some_func** that takes x and y and returns the function value at this point. Then in the main method, create an object of function_minimizer_ga and pass the function pointer of **some_func** function along with min and max values of x and y over which you are minimizing the function. Tune your GA parameters by running it and you are done.

## Solve a different problem

If you have a different problem to solve and you want to use Genetic Algorithm, then you have to first decide several key features of the GA that you are going to write.  

* select type parameter T  that would represent a candidate solution (in common cases it would be **vector\<int\>**).  

At this point you can extend the **simple_ga\<T\>** class (the "**ga.h**" file contains **simple_ga\<T\>** class). In this subclass you have to implement several methods that have not been defined in **simple_ga** class. Implement these methods:  

1. define random generation of T (generating a random candidate solution)
2. define fitness function for T (fitness of a candidate solution)
3. define display of T (displaying of a candidate solution)
4. define crossover operator for two T parents to generate another T offspring
5. define mutation operator on T

Optionally you can also override
* the stopping criteria of GA
 