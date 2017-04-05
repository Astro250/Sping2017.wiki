# YT

Fun with python and jupyter at NERSC...

So here are some things we should all fire up for playing with the data sets we are going to be seeing over the next few weeks. First off, the link to the NERSC pages on [python](http://www.nersc.gov/users/data-analytics/data-analytics/python). In particular I like to use the anaconda-python. We are all going to get this installed and play with [yt](http://yt-project.org) through it.

First thing, log into cori and then: 

`module load python/2.7-anaconda`

Then you want to:

`source activate /project/projectdirs/astro250/ytnersc`

To shut this down you can do a:

`source deactivate`

Now we want to make this visible from the NERSC ipython/jupyter [hub](https://ipython.nersc.gov/hub/login).

Do the following:

`cd $HOME`

`mkdir -p ~/.ipython/kernels/ytnersc`

`cp /project/projectdirs/astro250/python/kernel.json ~/.ipython/kernels/ytnersc/`

Then when you go to the ipython [service](https://ipython.nersc.gov) you can fire up the ytnersc kernel which you will see under the "new" button on the top right. I have placed a notebook file that you can fire up located here: /project/projectdirs/astro250/python/Nyx_test.ipynb

----
Zarija Lukić's talk on Gadget can be found [here](https://c3.lbl.gov/nugent/talks/astro250/nbody-gadget.pdf).

----

Here are the talks wrt AMR by Ann Almgren ([Why AMR in Astro](https://c3.lbl.gov/nugent/talks/astro250/Astro_250_Almgren.ppt), [Intro to AMR](https://c3.lbl.gov/nugent/talks/astro250/AlmgrenHIPACC_July2011.pdf), and [Multigrid](https://c3.lbl.gov/nugent/talks/astro250/almgren_072511.pdf)). 

And here is the cool command to get your energy usage on cori. myjobid, is just the SLURM jobid of your run. 

`sacct -j myjobid --noconvert -o jobid,JobName,NNodes,ConsumedEnergyRAW,Elapsed`
