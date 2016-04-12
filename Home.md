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

The main code is in `odetta.py`.
Here are some the options:
* `--category`: list of categories for analysis (default: all categories)
* `--min_wave`: minimum wavelength to trim (default `4000`)
* `--max_wave`: maximum wavelength to trim (default `8000`)
* `-n`: number of coefficient to analyze (default `6`)
* `--n_rebin`: number of points to rebin (default `2000`)
* `--rebin_type`: type of rebin to use _[linear, log]_ (default `log`)
* `--plot`: generate plots _[raw, deredshift, trim, rebin, coefficients, pcomponents, U, K_reduced]_
* `--components`: a list of principal components to plot (default `[0,1]`)

Here are the options to data processing:
* `--deredshift`: deredshifts raw data by `objects_z_value.txt` inside `supernova_data` directory 
* `--trim`: trims deredshifted data by `min_wave` and `max_wave`
* `--demean`: demeans trimmed data
* `--rebin`: rebins demeanded data using `rebin_type`
* `--pca`: applies pca to rebinned data

Above options can be ran separately
Here are a few examples of how to run the scripts:

`python odetta.py`
* Will run the whole data analysis pipeline for all supernova coteries inside the `supernova_data` directory

`python odetta.py --plot pcomponents --components [0,1,0,2,1,2] --legend true`
* generates 3 plots of principal components 0 vs. 1, 0 vs. 2, and 1 vs. 2 with a legend
* _by default, plots are saved to `supernova_data/type_i/plots`_
