## Cinema 
![](https://raw.githubusercontent.com/kitware/cinema/master/web/dist/assets/img/icon.png)

## what it is

A data viewer that lets the user interact with and explore pre-computed (typically unattended) data analyses. 

Compared to computing simulation results, visualization and analysis is inexpensive in terms of CPU cycles and disk write space. This is especially true when the data to be visualized is present in RAM and thus does not have to be read off of the disk. Thus, we precompute and save out large swaths of the possible data exploration space in-situ, and make them available for constant time visualization after the fact in the form of a result browser that behaves like a traditional interactive visualization tool.

## versions

We aim for backwards compatibility, so that data produced by any source in the past will always be able to be inspected with newer visualizers. Newer visualizers are allowed to call out to updaters which transform older formats into newer conventions.

### prototype

The prototype implemented by Sebastien Jourdain and Patrick O'Leary corresponds to the work described in "J. Ahrens, S. Jourdain, P. O'Leary, J. Patchett, D. Rogers and M. Petersen, “An Image-based approach to extreme scale in situ visualization and analysis,” Proceedings, SC’14, New Orleans, LA, 17 November 2014, Accepted, 2014." or paper #2 below.

### towards version 1.0

This [Cinema](https://github.com/Kitware/cinema) represents our movement towards the next version.

## publications

1. http://www.kitware.com/blog/home/post/734
2. J. Ahrens, S. Jourdain, P. O'Leary, J. Patchett, D. Rogers and M. Petersen, “An Image-based approach to extreme scale in situ visualization and analysis,” Proceedings, SC’14, New Orleans, LA, 17 November 2014, Accepted, 2014.