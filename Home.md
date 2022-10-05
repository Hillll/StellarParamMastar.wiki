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
Use the `#SBATCH --array=[0-92]%10` line in the .sh script to edit how many jobs you want to run and limit how many run at once.

For example, the above will firstly create 10 jobs and provide each with an input starting with 0 for the first job and 9 for the tenth job. Each number will be provided as input and select the row of IDs in the 2D array in `nums_todo.npz`. If each row contains too many IDs, then the job will run out of memory or will eventually fail as it has run out of time. Once the first batch of spectra have finished, the scheduler will start running with input 10, then 11, 12... up to 92. The maximum number is 999. 

If you get a matplotlib error when running on sciama, you made need to add this to `functions.py`: `matplotlib.use('Agg')`.

