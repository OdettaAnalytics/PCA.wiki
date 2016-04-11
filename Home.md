# Installation

Grab the code from github:
`git clone https://github.com/OdettaAnalytics/PCA`

Install extra libraries needed:
* [Numpy](http://www.numpy.org)
* [Scipy](http://www.scipy.org)
* [Matplotlib](http://matplotlib.org)
* [h5py](http://www.h5py.org)

# Adding Data

To add data, run the following init script...

`python odetta.py --init [type_1,type_2,...,type_n]`, where `type_i` is a supernova category.
* E.g. `python odetta.py --init [type_Ia,type_Ib,type_IIn]`

This will create a global directory `supernova_data` that will contain a list of supernova category `type_i`.

And add your data to these directories:

`supernova_data/[type_i]/data/raw/`, where `type_i` is a supernova category that you've entered in the init script.


# Running the Code

The main code is in "odetta.py" 

Here are a few examples of how to run the scripts:

...