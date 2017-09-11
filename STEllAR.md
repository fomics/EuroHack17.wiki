In the larger context the **STEllAR** team is trying to further the use of HPX on emerging platforms.  For EuroHack they concentrated on one application, **OctoTiger**, an astrophysics code that computes the development of binary star systems over time.  Algorithmically, OctoTiger is a 3D octree based, finite-volume adaptive-mesh-refinement hydrodynamics code with Newtonian gravity that is computed with the fast multipole method.  The main implementation language of OctoTiger is modern C++ (C++14).  OctoTiger heavily relies on the C++ parallelization framework HPX. Some OctoTiger developers are also main developers of HPX. This project consists of ~15k lines of code for OctoTiger and more than 600k lines of code for
HPX.

The EuroHack17 objective was to port the most computationally intensive OctoTiger kernels to CUDA, and to incorporate these into into the HPX framework.

[Final presentation](https://github.com/fomics/EuroHack17/blob/master/final/STEllAR.pdf)