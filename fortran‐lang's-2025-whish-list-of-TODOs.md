# DRAFT
The following list corresponds to key issues that some of the members of the community have identified as of high priority to continue strengthening the Fortran ecosystem and whish to promote to request contribution from the large community:

## fpm
* Use of local registry remains undocumented or poorly documented
* building shared libraries > will enable building python packages (and more) with a fpm workflow https://github.com/fortran-lang/fpm/issues/681 https://github.com/fortran-lang/fpm/pull/1050
* Revive the fpm registry
* adding a Make backend as we talked about (both full Makefile and only the dependencies section)
* Fix some recompilation issues (sometimes it doesn't recompile correctly, or compiles too much, include files modifications might not been followed)
* Handling profiles / flags better https://github.com/fortran-lang/fpm/issues/1096
* Improve the module dependency parser
* Running example/test programs individually should not trigger build of other programs (enhance use of response files)
* fpm <–> compiler protocol; avoid writing files to disk
* Response files remain undocumented: https://github.com/fortran-lang/fpm-docs/discussions/154


## stdlib
* System: expand API
* I/O: Pipes
* Linalg: IO for Matrix Market https://github.com/fortran-lang/stdlib/issues/763
* Linalg: Sparse Direct Solvers
* Linalg: Preconditionning (dense and sparse)
* Linalg: Graph-ordering algorithms: AMD, Cuthill-McKee, Reverse CM, Minimun Degree
* Linalg: Link to external high-performance libraries https://github.com/fortran-lang/stdlib/issues/934 https://github.com/fortran-lang/stdlib/pull/844
* CI/CD: add tooling for improved code quality https://github.com/fortran-lang/stdlib/issues/937 https://github.com/fortran-lang/stdlib/issues/944

## Tooling
* VSCode+Modern Fortran+fpm : enable quick start with debuging
* fix configuration/installation problems of fortls and VSCode plugin --> LFortran LSP Server
* magic build button (using a Makefile or fpm backend) --> build integration of fpm in IDEs and text editors
* WEB: FPM tempalte at Compiler Explorer https://github.com/compiler-explorer/compiler-explorer/issues/7380
* Plotting module dependency graphs
* JupyterLab
   missing Fortran LSP and auto-completion support inside of JupyterLab
   magic commands for Jupyter (several competing user packages exist, but none seems to be maintend)
* missing syntax highlighting for Fypp https://github.com/eirik-kjonstad/modern-fortran-syntax/issues/71
* missing syntax highlighting for Fortran namelists https://gist.github.com/ivan-pi/18babf715c098b3225537cf63a70402e
* Sphinx FORD extension https://github.com/jalvesz/fspx https://github.com/Fortran-FOSS-Programmers/ford/issues/662

## Learning material
* GPU training material with gfortran
* Better and standardized documentation on (MPI / CoArray) and (OpenMP / do concurrent)

## Misc
* Review and improve disadvantages of Tree-sitter grammar and other ad-hoc parsing approaches
   robustness
   performance (Typescript calling Python calling regex library …)
* graph based compilation, avoid producing single .o/.mod in each process (LFortran / fpm)
