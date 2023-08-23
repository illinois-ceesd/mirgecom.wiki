<p align="center">
  <img src="https://github.com/illinois-ceesd/mirgecom/assets/1615863/f0289d41-3c75-4f1a-b86b-2c5636983df8" height="200px"/>
</p>

MIRGE stands for **M**ath + **I**ntermediate **R**epresentation + Code **G**eneration + **E**xecution. It is how MIRGE-Com separates numerical and modeling concerns from the necessary technology to target modern, massively parallel processors such as GPUs.

Collectively, MIRGE consists of the following technologies:

- [Pytato](https://github.com/inducer/pytato), a bit like JAX/Tensorflow. Captures a computation expressed in terms of (a subset of) [numpy](https://github.com/numpy/numpy/) and builds an array-valued data flow graph. This graph represents an array expression that does not specify "time and space", so e.g., loop structures, memory layouts, and use of temporaries. Includes support for distributed computation based on send/receive. After array-level transformations, pytato can emit a program to evaluate the expression in Loopy. Pytato is responsible for **M**athematical representation and the array-level **I**ntermediate **R**epresentation.
- [Loopy](https://github.com/inducer/loopy), a program transformation tool loosely based on the polyhedral model. Allows loop and data structure transformations and emits CPU and GPU code, in OpenCL, CUDA, OpenMP, ISPC, and more. Loopy provides the loop-level **I**ntermediate **R**epresentation as well as Code **G**eneration and **E**xecution on various hardware.
- [Array context](https://github.com/inducer/arraycontext) augments numpy with some verbs (`freeze`, `thaw`, `compile`) to influence the granularity of code generation. It allows user code to seamlessly switch which implementation of `numpy` is actually in use: numpy itself, various GPU arrays, or lazy evaluation based on Pytato or Jax. Arraycontext helps with the **M**athematical representation and the **e**xecution parts of MIRGE.