# Here I will post talks for you at NERSC.

## NERSC Overview

The first talk which overviews NERSC can be found [here](https://c3.lbl.gov/nugent/talks/astro250/NERSC-Overview-Astro250.pdf).

The next talk on unix at NERSC can be found [here](https://c3.lbl.gov/nugent/talks/astro250/unix_at_nersc_1.pdf).

## UNIX & SLURM

Final thoughts on unix [here](https://c3.lbl.gov/nugent/talks/astro250/unix_at_nersc_2.pdf) and the brief overview of slurm by Helen He [here](https://c3.lbl.gov/nugent/talks/astro250/SLURM-NUG-Nov2015.pdf). More info on [slurm](http://www.nersc.gov/users/computational-systems/cori/running-jobs/slurm-at-nersc-overview/) and the [scheduler](http://www.nersc.gov/users/announcements/featured-announcements/a-brief-primer-on-the-slurm-scheduler/).

## MPI

The starter talks on MPI can be found [here](https://c3.lbl.gov/nugent/talks/astro250/mpi_1.pdf) and [here](https://c3.lbl.gov/nugent/talks/astro250/mpi_2.pdf). They are taken from an excellent set of talks given many years ago by Plamem Kratsev when he was at SDSU (he's now at Harvard and involved in several HPC projects including a DOE SciDAC program). 

## OpenMP

Links to the OpenMP talk (originally done by Doug Sondak at Boston University) can be found [here](https://c3.lbl.gov/nugent/talks/astro250/openmp_2.ppt)

## Vectorization

The talk on vectorization can be found [here](https://c3.lbl.gov/nugent/talks/astro250/vector.pptx)

## Makefile

The talk on Makefiles can be found [here.](https://c3.lbl.gov/nugent/talks/astro250/UnixMakefiles.ppt)


Note a really good resource for Makefiles can be found [here.](https://www.gnu.org/software/make/manual/make.html)

The directory I was playing with a Makfile in is here: /project/projectdirs/astro250/class/makefiles

And remember that you can compile in parallel  up to the number of cores (ncore) on the node you are on with: make -j ncore 


## Profiling on NERSC

Woo-Sun's Parallel Debugger talk can be found [here.](https://c3.lbl.gov/nugent/talks/astro250/ParallelDebuggingTools-201702.pdf), and the info on IPM at NERSC is [here](http://www.nersc.gov/users/software/performance-and-debugging-tools/ipm). I strongly suggest you compile all your codes with this to monitor the times it takes to run it and where the time is being spent.

## SYNAPPS

The first science talk on [SYNAPPS](https://c3.lbl.gov/nugent/talks/astro250/thomas_2015.pdf). The code has been compiled and placed in /project/projectdirs/astro250/es. Holler if you want me to show you how to use it more. I am going to place some example files in there in the "runs" subdirecotry.

## Docker and Shifter

Here's the talk on [Docker/Shifter](https://c3.lbl.gov/nugent/talks/astro250/Shifter_Tutorial_Seminar.pptx). More on the demo can be found [here](https://github.com/NERSC/2016-11-14-sc16-Container-Tutorial)

## Gadget

Zarija Lukić's talk on Gadget can be found [here](https://c3.lbl.gov/nugent/talks/astro250/nbody-gadget.pdf).

## AMR

Here are the talks wrt AMR by Ann Almgren ([Why AMR in Astro](https://c3.lbl.gov/nugent/talks/astro250/Astro_250_Almgren.ppt), [Intro to AMR](https://c3.lbl.gov/nugent/talks/astro250/AlmgrenHIPACC_July2011.pdf), and [Multigrid](https://c3.lbl.gov/nugent/talks/astro250/almgren_072511.pdf)).

## Neuromorphic Computing

This is Rebecca Carney's [talk](https://c3.lbl.gov/nugent/talks/astro250/neuro.pdf) on IBM TrueNorth and neuromorphic computing.

## CMB

Here's Julian Borrill's [talk](https://c3.lbl.gov/nugent/talks/astro250/cmb.pdf) on CMB data analysis past, present and future. 

## Nyx and Vectorization on Cori II

Here is Brian's [talk](https://c3.lbl.gov/nugent/talks/astro250/nyx.pdf) on Cori II with Nyx and some general comments on vectorization.

## A talk on GPU's by Debbie Bard

Here's Debbie's [talk](https://c3.lbl.gov/nugent/talks/astro250/Astro250-GPU-noGB.pdf) on GPU's. Unfortunately we will have to wait on the stuff wrt the Gordon Bell Prize submission until later, but I will add the link to the paper when I can.

## Jupyter parallel notebook

The talk by Yu Feng on how to do n-body sims in parallel through the jupyter notebook at NERSC using [python](https://c3.lbl.gov/nugent/talks/astro250/astro-250-nbody.svg). Remember that all of his code can be found in /project/projectdirs/astro250/yfeng

## HDF5

Here are some great talks by Quincey on HDF5. We have an [intro](https://c3.lbl.gov/nugent/talks/astro250/HDF5-Intro.pptx), an [overview](https://c3.lbl.gov/nugent/talks/astro250/HDF5-Parallel-Overview.pptx) talk on parallel HDF5 along with a more [detailed](https://c3.lbl.gov/nugent/talks/astro250/HDF5-Parallel-Detailed.pptx) talk and finally an HPC [example](https://c3.lbl.gov/nugent/talks/astro250/HPC_example.pptx).
