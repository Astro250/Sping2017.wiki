# YT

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