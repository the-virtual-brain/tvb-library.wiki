### Getting python

1.  Download a python distribution (e.g., [Anaconda](http://continuum.io/downloads)).

2. [Install](http://docs.continuum.io/anaconda/install.html) the python distribution package.

3. Create a virtual environment. We could create one with specific packages, but in this case we'll include all the packages available in anaconda.

`conda create -n tvbenv anaconda`

Have a look at the environments with

    conda info -e

It produces:

    # conda environments:
    #
    tvbenv                   /home/paupau/anaconda/envs/tvbenv
    root                  *  /home/paupau/anaconda
	
To activate the new environment run

    source activate tvbenv

and you can see which environment is active on your shell prompt

    (tvbenv)paupau@gremlin:~$	


### Getting TVB sources

1. Fork and clone [tvb-library](https://github.com/the-virtual-brain/tvb-library), [tvb-geodesic](https://github.com/the-virtual-brain/tvb-geodesic) and [tvb-data](https://github.com/the-virtual-brain/tvb-library).

2. Set an `upstream` repo to regularly pull changes from [the-virtual-brain](https://github.com/the-virtual-brain) repos if you want to stay up to date. The main default remote branch in `tvb-library` and `tvb-geodesic` is called `trunk`. Once inside one of the repos (e.g. `tvb-library`) you can do

    `git pull upstream trunk`

For `tvb-data` it would be

    git pull upstream master



### Getting ready

Do not forget to activate your environment. Then Configure `tvb-data`

    cd tvb-data/
    python setup.py develop


then, configure `tvb-geodesic`. You only need this module if you run surface-based simulations. 

    python setup.py build_ext --inplace 

Finally `tvb-library`
    
    python setup.py install

### Testing if everything works

In an `ipython` terminal running

    import tvb

shouldn't give any error messages. You can also try

    run tvb/simulator/demos/region_deterministic	
    
and 
    
    run tvb/simulator/demos/surface_deterministic

assuming you are in the directory `tvb-librarỳ`.

### MKL optimizations

By default scipy, numpy and numexpr packages in anaconda are not linked to MKL. To benefit from these optimizations do the following

    conda install mkl 

**NOTE: this is a 30-day free trial. The license costs about 29USD.


***

Anaconda Package and OS info:

+ Anaconda-2.1.0-Linux-x86_64.sh
             platform : linux-64
        conda version : 3.7.0
  conda-build version : 1.8.2
       python version : 2.7.8.final.0

+ Ubuntu 14.10 Utopic Unicorn
