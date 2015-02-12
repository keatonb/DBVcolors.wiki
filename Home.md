Welcome to the DBVcolors wiki!
# Overview of intended analysis steps:

## Write Automatic Data Reduction Pipeline (Keaton, later)

## Aperture photometry (Keaton)
This aspect of the project is being developed in the "photometry" branch of the project.  Currently, Keaton is testing the following aspects of the problem in an IPython Notebook that will eventually be incorporated into a proper Python script:
* Select star locations by hand with DS9
* Improve selected locations to stellar centroids.
* Track the locations of the stars over multiple images.
* Perform aperture photometry at those locations for multiple aperture sizes.
* Choose best aperture.
* Extract and compute values of interest from header information.

The in-progress IPython Notebook can be viewed here: [http://nbviewer.ipython.org/github/keatonb/DBVcolors/blob/photometry/MONET_Photometry.ipynb](http://nbviewer.ipython.org/github/keatonb/DBVcolors/blob/photometry/MONET_Photometry.ipynb)

This portion of the DBV colors project will return instrumental magnitudes and magnitude errors, times observed, airmasses, and filters used.  Let me know if you need more information from this step than that.

## Check whether conditions were photometric

## Determine airmass-color corrections

## Get absolute magnitude of comparison stars

## Get absolute average magnitude of target stars