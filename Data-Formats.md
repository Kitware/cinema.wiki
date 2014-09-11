## About

Cinema can be thought of as two independent components, the data producer and the data visualizer. Implementations for the two components can vary, as long as the two sides conform to a common data format.

## Versions

We aim for backwards compatibility, so that data produced by any source in the past will always be able to be inspected with newer visualizers. Newer visualizers are allowed to call out to updaters which transform older formats into newer conventions.

### version 1

prototype implemented by Sebastien Jourdain et al. Corresponding to paper #2 on https://github.com/Kitware/cinema/wiki/AboutCinema#publications

Data products are organized in a directory hierarchy with an info.json file at the top.
The json file describes the set of directories and their contents.
The elements of the top level file contain at least:

* working_dir - Top level directory where original data products were stored?
* name_pattern - A string that describes the directory hierarchy. "{}" bracketed _arguments_ are separated by "/"'s to indicate directory/subdirectory order. Each individual argument corresponds to a list of items which is them expanded to create sibling directories at each level. For example "{time}/{x_slice}".
* arguments - Contains a list of _arguments_ where each has a list of values over which it is expected to range.
* metadata - Contains at least:
  * title - a short name for the set of analyses
  * description - A longer description of the set of analysis
  * path - see working_dir?
  * id - ?
  * type - the overall class of the analysis set, e.g. "parametric-image-stack", "image-data-stack", "line-prober-csv-stack", "point-serie-prober-csv-stack", "time-csv-stack", "composite-image-stack", "catalyst-viewer"
  * metadata contains additional entries particular to each type of analysis
* cost - Contains information about the time taken to produce the exported data.