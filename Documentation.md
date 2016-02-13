# Contents
This is the online version of the Pecube-HUGG documentation. You can navigate to various sections using the links below.

1. [General introduction to Pecube and Pecube-HUGG](#general-introduction-to-pecube-and-pecube-hugg)
2. [Directory structure](#directory-structure)
3. [Compiling and running Pecube-HUGG](#compiling-and-running-pecube)
4. Input files
5. Faults and fault models
6. Detrital thermochronometer age prediction
7. Available thermochronometers
8. Output
9. Data inversion or Neighbourhood Algorithm mode

---

# General introduction to Pecube and Pecube-HUGG
Pecube was initially designed to predict cooling ages for low-temperature thermochronometers such as apatite fission track or Helium in apatite, mostly in response to landform evolution.
It has been used by a relatively large community who has also contributed to its development through constant requests to see it improved and updated.
It has consequently evolved from its original structure to be more user friendly, but also more complex in the variety of geological scenarios that can be tested and thus also in the model configuration.
This version of the user guide attempts to help new users understand the code structure and basic functions; it also contains the information that will enable the more experienced user use all of Pecube's new or "hidden" functions.

When publishing results obtained with PECUBE, please make reference to Braun et al. (2012) and/or Braun (2003).

Pecube-HUGG version 0.2 is based on version 3 of Pecube.
Version 3 of Pecube benefited from the help of many, including Xavier Robert, Claire Perry, Christoph Glotzbach, Vivi Pedersen and Frédéric Herman.

# Directory structure
The general directory structure and file locations for Pecube-HUGG v0.2 is below.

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

# Compiling and running Pecube
## Compiling Pecube
### Standard Pecube version (for forward models)
To compile the standard forward modelling version of Pecube, start by going to the `source` directory in your a terminal emulator (e.g., **Terminal.app**, **xterm**, or the cygwin terminal):

    > cd /path/to/Pecube
    > cd source

Next, we need to create a link to the version of the Neighbourhood Algorithm inverse modelling code that is compatible with forward models (i.e., not used):

    > ln -s na.f.ORIG-serial na.f
    > cd source
    > make

To compile all other utilities and Pecube, go to the source directory and run:

    > cd source
    > make all

### NA Pecube version (for inverse models)
Pecube can also be compiled for use on a parallel computer that has an MPI library installed. You will find instructions in the `Makefile` to do this. Parallelisation will only improve PECUBE runs, not the pre- or post-processors. Note that this option is only meaningful when you run Pecube in inversion mode. Note also that some compilers will not allow to have an `include` command preceded by a `d` as an indication of a commented line; if this is the case for your compiler, the routine `na.f` will not compile properly. You will need to edit the `na.f` file and remove the `d` in the first column of three lines that start with `include mpif.h`.

## Configuring the input files
To define the setup of your run or experiment, modify the Pecube input files `input/fault parameters.txt` and `input/topo parameters.txt` using your favorite text editor. Beware of not introducing spurious hidden characters by using a fancy word processor such as **Microsoft Word** or **Pages**. This will make the input files unreadable by Pecube. You are advised to use a simple text file editor such as **WordPad**, **TextWrangler** or **vi**.

You may also wish to check that your input files correspond to what you are trying to do (shape of the faults, timing of movement on the faults, surface landform, data locations, etc.). To do that, run the `Test` program from the main directory:

    > bin/Test

This will generate VTK files in the `VTK` directory that you can use to check the evolving geometry of the faults
and the computed velocity field and the topography.

## Running Pecube
Then simply run Pecube from the main directory by typing:

    > bin/Pecube

Note that this command should not be used if using Pecube in parallel (NA) mode. In this case, you should refer to your MPI user guide; submitting an MPI process usually looks like:

    > mpirun -np 8 bin/Pecube

Output is sent to the `RUN01` directory (its exact name can be specified in the `input/topo parameters.txt` file).

## Creating output files for visualization
To produce VTK files from the outputs of a simulation, run the `Vtk` program from the main directory:

    > bin/Vtk

This will generate VTK files in the `VTK` directory that you can use to display the temperature field, the ages and the exhumation rates.

To produce VTK files from the results of an inversion (using NA Pecube), run the `ShowNA` program from the main directory:

    > bin/ShowNA

This will generate VTK files in the `VTK` directory that you can use to display the results of the inversion as a set of 3D plot files showing the location of the various runs in parameter space, using as many triplets of axes as required to show all possible combinations. The color of the circles representing the runs is proportional to the misfit value.

## Tips for using Pecube
You can automate the three actions listed above (`Test`, `Pecube`, `Vtk`) by issuing a single command:

    > bin/run.sh

Note that this command should not be used when running Pecube in NA mode.

To create a transportable archive of PECUBE, run the `tarngo.sh` shell script from the main directory:

    > ./tarngo.sh

This will create a `Pecube.tar.gz` file that contains the content of the `source`, `input` and `data` directories; the other directory are also created in the tar file but they are empty (no solution is stored). This feature is useful if you want to report a bug or a difficulty in running Pecube. The `Pecube.tar.gz` file should be relatively small to be sent by email, unless you have very large topographic datasets.
