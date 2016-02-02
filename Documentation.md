## Contents
This is the online version of the Pecube-HUGG documentation. You can navigate to various sections using the links below.

1. [General introduction to Pecube and Pecube-HUGG](#general-introduction-to-pecube-and-pecube-hugg)
2. [Directory structure](#directory-structure)
3. Compiling and running Pecube-HUGG
4. Input files
5. Faults and fault models
6. Detrital thermochronometer age prediction
7. Available thermochronometers
8. Output
9. Data inversion or Neighbourhood Algorithm mode

---

### General introduction to Pecube and Pecube-HUGG
Pecube was initially designed to predict cooling ages for low-temperature thermochronometers such as apatite fission track or Helium in apatite, mostly in response to landform evolution.
It has been used by a relatively large community who has also contributed to its development through constant requests to see it improved and updated.
It has consequently evolved from its original structure to be more user friendly, but also more complex in the variety of geological scenarios that can be tested and thus also in the model configuration.
This version of the user guide attempts to help new users understand the code structure and basic functions; it also contains the information that will enable the more experienced user use all of Pecube's new or "hidden" functions.

When publishing results obtained with PECUBE, please make reference to Braun et al. (2012) and/or Braun (2003).

Pecube-HUGG version 0.2 is based on version 3 of Pecube.
Version 3 of Pecube benefited from the help of many, including Xavier Robert, Claire Perry, Christoph Glotzbach, Vivi Pedersen and Frédéric Herman.

### Directory structure
The general directory structure and file locations for Pecube-HUGG v0.2 is below.

+-- _includes
|   +-- footer.html
|   +-- header.html
+-- _layouts
|   +-- default.html
|   +-- post.html
+-- _posts
|   +-- 2007-10-29-why-every-programmer-should-play-nethack.textile
|   +-- 2009-04-26-barcamp-boston-4-roundup.textile
+-- _data
|   +-- members.yml
+-- _site
+-- index.html

    pecube-hugg/
    +-- NA/
    |   +-- na.in
    +-- README
    +-- README.md
    +-- RUN01/
    |   +-- README
    +-- VTK/
    |   +-- README
    +-- bin/
    |   +-- Cascade2Pecube
    |   +-- Pecube
    |   +-- ShowNA
    |   +-- Test
    |   +-- Vtk
    |   +-- run.sh
    +-- cascade_output/
    |   +-- connectivity
    |   +-- geometry
    |   +-- topography
    |   +-- uplift
    +-- data/
    |   +-- West-Bhutan-bedrock-ages.txt
    |   +-- West-Bhutan-topography-500m.txt
    +-- doc/
    |   +-- UserGuide.pdf
    |   +-- ...
    +-- input/
    |   +-- fault_parameters.txt
    |   +-- topo_parameters.txt
    +-- source/
    |   +-- Pecube.f90
    |   +-- ...
    +-- tarngo.sh

To better organize the use of Pecube, a directory structure has been adopted that separates the various components into subdirectories: `input`, `output`, `VTK files`, `source code`, `data`, etc.

- The `source` subdirectory contains the Fortran codes of the various subroutines, including those needed by the program `Test` and `Vtk`.
These routines should be left unchanged unless you know what you are doing.
- The executables are stored in the `bin` subdirectory. To run any of the programs, you must be in the main directory and call the executable by prefixing its name with `bin/`.
- The `input` subdirectory contains the two Pecube input files.
- All VTK files are stored in the `VTK` subdirectory.
- All output files are stored in the `RUN01` subdirectory (or another directory with any other 5-character name given in the input file).
- All large datasets (topographic and age datasets) are stored in the `data` subdirectory.
- A PDF version of this documentation is in the `doc` subdirectory.
\end{itemize}