Welcome to the StellarParamMastar wiki!

# General overview
This code is designed to estimate stellar parameters (effective temperature, surface gravity, metallicity and alpha abundance) from observed spectra. It uses flat priors (when available) for Teff and log g and samples the parameter space using the Markov Chain Monte Carlo algorithm (MCMC) using the `emcee` package.  Observed spectra are currently compared to the theoretical stellar spectra of [BOSZ](https://archive.stsci.edu/prepds/bosz/) and [MARCS](https://marcs.astro.uu.se/), although these can be changed.

Details of the pipeline and stellar parameters can be found in [Hill et al. 2022](https://ui.adsabs.harvard.edu/abs/2022MNRAS.509.4308H/abstract)

# Getting started
Input parameters such as file directories and the MCMC options can be edited in `spd_setup.py`. This also contains whether you wish to estimate the alpha abundance of stars, or to use solar-scaled models.

The `main.py` is used to call the various classes in `functions.py`. Currently, to select what spectra to analyse from the input file, a number is provided to `main.py` that indicates the row number in a 2D array of IDs (`nums_todo.npz`) that correspond to the spectra rows. This is implemented to make it easier to run on computing clusters, such as Sciama.

The target data is obtained, cleaned and deredenned. The priors are also obtained, but are not necessary if this information is unavailable. 

The script will then loop over each spectrum. If the prior temperature indicates that the star has a low effective temperature, both BOSZ and MARCS models will be used. 

Data is saved, if this option is set in the setup file, and the bestfit and corner plots are created.

# Running on Sciama
Use the 