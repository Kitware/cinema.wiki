## About

Cinema can be thought of as two independent components, the data producer and the data visualizer. Implementations for the two components can vary, as long as the two sides conform to a common data format.

## Versions

We aim for backwards compatibility, so that data produced by any source in the past will always be able to be inspected with newer visualizers. Newer visualizers are allowed to call out to updaters which transform older formats into newer conventions.

### version 1

prototype implemented by Sebastien Jourdain et al. Corresponding to paper #2 on https://github.com/Kitware/cinema/wiki/AboutCinema#publications

See: ParaViewSource/ParaView/Wrapping/Python/paraview/vtk/data_exploration.py where data has been produced on the server.
See: ? where data is parsed by the visualizer.

Data products are organized in a directory hierarchy with an info.json file at the top.
The json file describes the set of directories and their contents.
The elements of the top level file contain at least:

* **working_dir** - Top level directory where original data products were stored?
* **arguments** - Contains a list of analysis parameters where each has a list of values over which it ranges within the set of results. For example "time" : { "values" : [-10.0, -1.0, 0.0, 1.0, 10.0, 100.0]}.
* **name_pattern** - A string that describes the directory hierarchy. "{}" bracketed **arguments** are separated by "/"'s to indicate directory/subdirectory order. Each individual argument corresponds to one of the arguments. For example "{time}/{x_slice}".
* **metadata** - Contains at least:
  * **title** - a short name for the set of analyses
  * **description** - A longer description of the set of analysis
  * **path** - see working_dir?
  * **id** - ?
  * **type** - the overall class of the analysis set, e.g. "parametric-image-stack", "image-data-stack", "line-prober-csv-stack", "point-serie-prober-csv-stack", "time-csv-stack", "composite-image-stack", "catalyst-viewer"
  * metadata contains additional entries particular to each type of analysis
* **cost** - Contains measurement of the time and memory taken to produce the data.