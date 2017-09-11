**AV-FLOW** is a hybrid multicore/manycore numerical library for high-fidelity fluid-structure
interaction simulations in the aortic valve system. It spans over hundreds of thousands of lines of
code due to accommodation of multiple physics libraries and transfer kernels. It is assembled
within the MOOSE framework - an object-oriented multi-physics platform based on libmesh and
PETSc - and it is written mostly in C++ and FORTRAN.

At EuroHack17 the team concentrated essentially on two tasks:  (1) improving the current CUDA implementation of MPI-enabled flow solver by lifting CUDAmallocs and CUDAmemcpy to a higher level, and (2) binding with the GPU-enabled version of PETSc, which has been installed on Piz Daint.

[Final presentation](https://github.com/fomics/EuroHack17/blob/master/final/AVFLOW.pdf)