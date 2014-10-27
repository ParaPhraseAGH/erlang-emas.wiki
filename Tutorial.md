This tutorial shows step-by-step how to use the EMAS algorithm to optimise your own specific problem.

First, you need to clone and build the application itself. If you don't know how to do it, a detailed description is provided in the [README file](https://github.com/ParaPhraseAGH/erlang-emas/blob/master/README.md) which you can follow.

The application in its default version optimises the multimodal [Rastrigin function](http://en.wikipedia.org/wiki/Rastrigin_function), which serves as an example application for the algorithm. All the necessary functions and operators needed for the usecase are located in `src/emas_test_ops.erl` module. In order for the program to optimise our custom function, we have to provide it with a similar module, but implementing our specific problem. You can also edit the existing `emas_test_ops` file if you wish.

Files which are supposed to provide problem operators should implement an Erlang behaviour [`emas_genetic_ops`](https://github.com/ParaPhraseAGH/erlang-emas/blob/master/src/emas_genetic_ops.erl). This behaviour defines a few callbacks that have to be provided for the program to work. Previously mentioned exemplary file `emas_test_ops.erl` also implements this behaviour.

Let's assume that we want to solve the [Low Autocorrelated Binary Sequences](http://militzer.berkeley.edu/papers/merit49.pdf) problem. It is a simple problem to understand, however very demanding computationally.

As mentioned in the [Custom operators](https://github.com/ParaPhraseAGH/erlang-emas/wiki/Custom-operators) wiki section, there are four functions that one needs to implement for the program to run:
* solution/1
* evaluation/2
* mutation/2
* recombination/3.

All of them take as an argument a record sim_params() which is a structure containing basic parameters for the algorithm. You can view what it contains and its default values in the file `deps/mas/etc/emas.conf`.

Let's go through the callbacks one by one.

#### Solution
This is the simplest function we have to implement. It gets the parameter list as an argument and generates a single random solution for the problem. It usually is a vector of numbers and in our case it's a list of 0s and 1s of a specified length. You don't have to worry about seeding the processes. Probably you would also want to include the problem_size parameter in the sim_params list and not hardcode it into the file. Our function can look like this:

```erlang
solution(SP) ->
	[random:uniform(2) - 1 || _ <- lists:seq(1, SP#sim_params.problem_size)].
```
