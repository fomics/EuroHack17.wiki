
Another of the goals of the hackathon was to learn how to use the different profiling tools installed on daint and the surprise was worth the effort. We uncounted several difficulties during the process with basically none of the profiling were properly functioning with Sirius. The different problems are listed below

- Perftools (Cray software) : the basic module works but all the others modules end up modifying the arithmetic or make Sirius crash badly.

- tools based on score-p : We could not use it on Sirius (although was working on simple program) because syntax errors where the tools put codes in sirius header files. The program has trouble with template code like sirius so the best way to use score-p is to directly make use of the api and add the necessary code in Sirius if we want to use score-p as a profiler.

So we have two options for profiling, either play with the api of score-p and inject the code by hand or use different tools such as vtune, gprof or perf to have a better overview on where the code spend most of its time.