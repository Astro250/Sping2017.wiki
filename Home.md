# Welcome to the Sping2017 Astro250 wiki!

## Here I will post talks and useful pointers for you at NERSC.

The first talk which overviews NERSC can be found [here](https://c3.lbl.gov/nugent/talks/astro250/NERSC-Overview-Astro250.pdf).

The next talk on unix at NERSC can be found [here](https://c3.lbl.gov/nugent/talks/astro250/unix_at_nersc_1.pdf).

---

OK, for those of you who are not so familiar with ssh, [here](https://wiki.archlinux.org/index.php/SSH_keys) is some good material to have a look at. I used keychain to only have to load up your keys once at login to a shell window and then you never type it again. This saves you the trouble of doing the ssh-agent and ssh-add yourself. They refer to in this write-up above. The latest version of Mac OS X came out with their own thing in which they autoload your ssh keys for you.

---

For those of you into either CMB and/or astro image processing, I highly recommend Ted Kisner's HPCPorts modules at NERSC. You can read up about it [here](https://theodorekisner.com/software/hpcports/).

---

Final thoughts on unix [here](https://c3.lbl.gov/nugent/talks/astro250/unix_at_nersc_2.pdf) and the brief overview of slurm by Helen He [here](https://c3.lbl.gov/nugent/talks/astro250/SLURM-NUG-Nov2015.pdf). More info on [slurm](http://www.nersc.gov/users/computational-systems/cori/running-jobs/slurm-at-nersc-overview/) and the [scheduler](
http://www.nersc.gov/users/announcements/featured-announcements/a-brief-primer-on-the-slurm-scheduler/).

---

Also, you folks should be using NX to accelerate your X-Windows to NERSC and to keep a virtual desktop open while you work on things over days. Go to the [NERSC homepage](http://www.nersc.gov) and log in in the upper right with your nim account and passwd. Then you can go to this [page](http://www.nersc.gov/users/connecting-to-nersc/using-nx) and follow the instructions for downloading, installing and using NX.

---

An important part of today's class on [BASH](https://c3.lbl.gov/nugent/talks/astro250/Bash.pdf) programming is that everyone is using the bash shell. Please make sure to log into [NIM](https://nim.nersc.gov), then go to ACTIONS on the top right, and select Change Shell. In the next window change everything to bash and save it.

Also, as we are going to start this week doing things on the NERSC machines, please realize that they often go up and down both predictably and unpredictably. You can find out the status on this [page](http://www.nersc.gov/users/live-status).

---

The starter talks on MPI can be found [here](https://c3.lbl.gov/nugent/talks/astro250/mpi_1.pdf) and [here](https://c3.lbl.gov/nugent/talks/astro250/mpi_2.pdf). They are taken from an excellent set of talks given many years ago by Plamem Kratsev when he was at SDSU (he's now at Harvard and involved in several HPC projects including a DOE SciDAC program). 

---

All the MPI codes have been compiled successfully in /project/projectdirs/astro250/class/code/mpi 
Copy them over and you can start playing with them.

---

Links to the OpenMP talk (originally done by Doug Sondak at Boston University) can be found [here](https://c3.lbl.gov/nugent/talks/astro250/openmp_2.ppt)

---

Please have a look at the NERSC web-pages on how to run in different configurations for the hybrid codes. They can be found [here](http://www.nersc.gov/users/computational-systems/cori/running-jobs/general-running-jobs-recommendations/).

The talk on vectorization can be found [here](https://c3.lbl.gov/nugent/talks/astro250/vector.pptx)

Also, for now I would use the [job script generator](https://my.nersc.gov/script_generator.php) at NERSC. I have a ticket in with them as to why it behaves the way it does, but for now I would *trust* them that they set it up right, even though the "c" value is always maxed out. This is a rather interesting question they are investigating as we speak.

Remember that if you start playing with the KNL's you might wish to have no more than 64 cores running. You can reserve 2 for the OS using #SBATCH -S 2.

---

The talk on Makefiles can be found [here.](https://c3.lbl.gov/nugent/talks/astro250/UnixMakefiles.ppt)

Note a really good resource for Makefiles can be found [here.](https://www.gnu.org/software/make/manual/make.html)

The directory I was playing with a Makfile in is here: /project/projectdirs/astro250/class/makefiles

And remember that you can compile in parallel  up to the number of cores (ncore) on the node you are on with: make -j ncore 

---

Woo-Sun's Parallel Debugger talk can be found [here.](https://c3.lbl.gov/nugent/talks/astro250/ParallelDebuggingTools-201702.ppt), and the info on IPM at NERSC is [here](http://www.nersc.gov/users/software/performance-and-debugging-tools/ipm). I strongly suggest you compile all your codes with this to monitor the times it takes to run it and where the time is being spent.

-------

The first science talk on [SYNAPPS](https://c3.lbl.gov/nugent/talks/astro250/thomas_2015.pdf). The code has been compiled and placed in /project/projectdirs/astro250/es. Holler if you want me to show you how to use it more. I am going to place some example files in there in the "runs" subdirecotry.


---
***Final Project***

Here's the write-up of the [final project](https://c3.lbl.gov/nugent/talks/astro250/Final_Project_Astro-250.pdf). I'll go over it in class and answers any questions you have there or by e-mail. Project due Friday, May 5th 2017.

---

Here's the talk on [Docker/Shifter](https://c3.lbl.gov/nugent/talks/astro250/Shifter_Tutorial_Seminar.pptx). More on the demo can be found [here](https://github.com/NERSC/2016-11-14-sc16-Container-Tutorial)

---

Our reservations have been created -- they are called them astro250m and astro250w (for Monday and Wednesday respectively). To use the reservation you just have to add --reservation=astro250m either on the job submit line or in the script as one of the #SBATCH directives.

`salloc -N 1 -p debug -t 00:30:00 -C haswell --account=m2218 --reservation=astro250m`
 
---

Fun with python and jupyter at NERSC...

So here are some things we should all fire up for playing with the data sets we are going to be seeing over the next few weeks. First off, here's the link to the NERSC pages on [python](http://www.nersc.gov/users/data-analytics/data-analytics/python). In particular I like to use the anaconda-python. We are all going to get this installed and play with [yt](http://yt-project.org) through it.

First thing, log into cori and then: 

```bash
module load python/2.7-anaconda
```

Then you want to:

```bash
source activate /project/projectdirs/astro250/ytnersc
```

To shut this down you can do a:

```bash
source deactivate
```

Now we want to make this visible from the NERSC ipython/jupyter [hub](https://ipython.nersc.gov/hub/login).

Do the following:

```bash
mkdir -p ~/.ipython/kernels/ytnersc
cp /project/projectdirs/astro250/python/kernel.json ~/.ipython/kernels/ytnersc/
```

Then when you go to the ipython [service](https://ipython.nersc.gov) you can fire up the ytnersc kernel which you will see under the "new" button on the top right. I have placed a notebook file that you can fire up located here: `/project/projectdirs/astro250/python/Nyx_test.ipynb`

Debug: if you previously started the iPython server, you might need to go to `Control Panel > Stop My Server` from the iPython hub on NERSC.

----
Zarija Lukić's talk on Gadget can be found [here](https://c3.lbl.gov/nugent/talks/astro250/nbody-gadget.pdf).

----

Here are the talks wrt AMR by Ann Almgren ([Why AMR in Astro](https://c3.lbl.gov/nugent/talks/astro250/Astro_250_Almgren.ppt), [Intro to AMR](https://c3.lbl.gov/nugent/talks/astro250/AlmgrenHIPACC_July2011.pdf), and [Multigrid](https://c3.lbl.gov/nugent/talks/astro250/almgren_072511.pdf)). 

And here is the cool command to get your energy usage on cori. myjobid, is just the SLURM jobid of your run. 

`sacct -j myjobid --noconvert -o jobid,JobName,NNodes,ConsumedEnergyRAW,Elapsed`

----

## Homework 3 (for the week of April 3rd - due date is Sunday April 9th):

So here's something to keep you busy while I tour the east coast colleges with my daughter. Abi will be around during normal class hours to help you out.

We are going to be playing with CASTRO and the Kelvin-Helmholtz problem they have set up. This is taken from: <https://arxiv.org/abs/1111.1764>

Log into cori.

Start by copying the directory `/project/projectdirs/astro250/GitCode/Castro/Exec/hydro_tests/KH` to your $HOME directory. This will allow you to see it from yt which we will need for later. 

```bash
cp -r /project/projectdirs/astro250/GitCode/Castro/Exec/hydro_tests/KH $HOME/
```

cd into the directory

```bash
cd KH
```

And now you are going to have to switch over to the gnu compilers. This you can do with:

```bash
module swap PrgEnv-intel PrgEnv-gnu
```

and now you should be good to go with the version of the code here — `Castro2d.gnu.MPI.ex`

(you can also type `make` if you have any problem with the below to make sure you are set up right)

I want you to run the problem once with no refinement, and once with at least two levels tagged for refinement in any manner you like. As Abi mentioned in class you will need to have MPI and the gnu compilers set up, email her if you have trouble with this. 

You can adjust the problem parameters using two files: 

In `inputs.2d`:

Here you will need to adjust the maximum number of refinement levels allowed by changing:

     amr.max_level  (when this = 0 points to no refinement and = # allows for #+1 levels).

You will also need to play with the parameters in the `probin` file. Here you can adjust the fluid parameters, such as the density of each layer as well as control how you tag for refinement. I want you to fill in the tagging criterion however you see fit.

```
&tagging
     dengrad = (tagging criterion for when density changes, at what value of the gradient of density should we tag for refinement)
     dengrad_max_level = (how many levels of refinement can we reach through the density gradient criterion, this must be <= your amr.max_level)
```

You can also play with the equivalent `velgrad`, and `velgrad_max_level`.

This simulation should run on 1 node and 32 cores for < 10 min. Please don't refine past 3 levels just for computer resources sake. You can grab an interactive node to do this, it should only take a few minutes to run. 

```bash
salloc -N 1 -p debug -t 00:30:00 -C haswell
```

Run the problem while pointing to you inputs file:

```bash
srun -n 32 ./Castro2d.gnu.MPI.ex inputs.2d
```

until `t=2.0s`. This is controlled with the 'stop_time' variable in the `inputs.2d`

Plot up the final `plt_file` using the yt notebook (see the instructions above). I would like you to upload two images into your github repository, one with the grid displayed and one without for both your unrefined case and any refinements you try. Feel free to have fun with yt, play with some of the new color maps for matplotlib, etc. I would also like a text file describing your choice of refinement criteria. I've created a simple yt notebook you can fire up to look at two of the runs Abi has done already in `/project/projectdirs/astro250/python/CASTRO.ipynb`

Note: in the problem above the instability is perturbed with a single frequency, so this case should be linear and remain smooth. However, the AMR seems to be seeding small scale perturbations that you may see as you refine the problem. *IF* you would like to examine a non-linear Kelvin-Helmholtz (which will look a lot more interesting) take a look at problem 5, taken from a group here at Berkeley: <https://arxiv.org/abs/1509.03630>. This problem can be run the same way but using the `inputs.2d.p5` and corresponding `probin.p5` parameters.

---

Something that came up in class today. You'll either have to move your plt files to a new directory before running again with refinement, or edit your input file so they plot under a new name instead of overwriting your previous run. You can do that in `inputs.2d`, by changing the root names of the chekpoint and plotfiles:

```yml
# CHECKPOINT FILES

amr.check_file      = chk_   # root name of checkpoint file

# PLOTFILES

amr.plot_file       = plt_       # root name of plotfile
```