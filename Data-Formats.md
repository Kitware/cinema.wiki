## About

Cinema can be thought of as two independent components, the data producer and the data visualizer. Implementations for the two components can vary, as long as the two sides conform to a common data format.

## Versions

We aim for backwards compatibility, so that data produced by any source in the past will always be able to be inspected with newer visualizers. Newer visualizers are allowed to call out to updaters which transform older formats into newer conventions.

### version 1

prototype implemented by Sebastien Jourdain et al. Corresponding to paper #2 on https://github.com/Kitware/cinema/wiki/AboutCinema#publications

See: ParaViewSource/ParaView/Wrapping/Python/paraview/vtk/data_exploration.py where data has been produced on the server.
See: ? where data is parsed by the visualizer.

Data products are organized in a directory hierarchy with an info.json file at the top.

### arguments

```
    "arguments": {
```
Contains a list of arguments for Cinema where only **filename** required. We provide _default_ for the argument, _label_ to possibly be used in a graphical user interface, _type_ equal to **item**, **list** or **range** that applies to _values_, which is the actual argument.

  * **filename** - Defines the filenames of the files to be pulled into Cinema.

```
        "filename": {
            "default": "rgb.jpg",
            "label": "filename",
            "type": "list",
            "values": [  "rgb.jpg", "composite.json" ]
        },
```
  * **field** - Defines the fields available to color map the visualization objects.
```
        "field": {
            "default": "bottomDepth",
            "label": "field",
            "type": "list",
            "values": [ "bottomDepth", "temperature", "salinity" ]
        },
```
  * **layer** - List of the layers that could be composited by Cinema. The convention is to use "_" for the background layer and characters ("A", ..., "Z", ?) for the additional layers.
```
        "layer": {
            "default": "_",
            "label": "layer",
            "type": "list",
            "values": [ "_", "A", "B", "C", "D", "E", "F", "G", "H", "I", "J" ]
        },
```
  * **phi** - List of the phi longitude samplings for the camera.
```
        "phi": {
            "default": "0.0",
            "label": "phi",
            "type": "range",
            "values": [ "0.0", "20.0", "40.0", "60.0", "80.0", "100.0", "120.0", "140.0", "160.0", "180.0", 
                        "200.0", "220.0", "240.0", "260.0", "280.0", "300.0", "320.0", "340.0" ]
        },
```
  * **theta** - List of the theta latitude samplings for the camera.
```
        "theta": {
            "default": "15.0",
            "label": "theta",
            "type": "range",
            "values": [ "15.0", "40.0", "65.0", "90", "115.0", "140.0", "165.0" ]
        },
```
  * **time** - List of the time temporal samplings the image database.
```
        "time": {
            "default": "0",
            "label": "time",
            "type": "range",
            "values": [ "0", "10", "20", "30", "40", "50", "60", "70", "80", "90", "100" ]
        }
    },
```

### cost

Contains cost measurements for image database construction. _image-width_ is the width of the images. _images_ is the number of images contained in the image database. _space_ is the bytes used to hold the image database. _time_ is the compute wall clock time used to create the image database.

```
    "cost": {
        "image-width": 500,
        "images": 1386,
        "space": 2971263922,
        "time": 13566.501937627792
    },
```

### metadata

```
  "metadata": {
```
Contains the core metadata that describes the image database to Cinema.

  * **description** - A description of the analysis and image database.
```
        "description": "MPAS 120KM simulation collecting contours on salinity and 
                       temperature.",
```
  * **dimensions** - Size of the imagery in the image database.
```
        "dimensions": [ 500, 500 ],
```
  * **fields** - Defines the fields available to color map the visualization objects.
```
        "fields": {
            "A": "salinity",
            "B": "temperature",
            "C": "bottomDepth"
        },
```
  * **id** - Like any other identification, this key is intended to be used to distinguish this image database from another image database in the **_In Situ_ Workbench** setting, but has been, typically, set to the same value as the _path_ and working directory (_working_dir_). We should find another way to identify the individual image databases and remove this key from the metadata.
```
        "id": "composite-contours",
```
  * **layer_fields** - _layer_fields_ defines the mapping between layers and fields for color mapping. The layer key is associated with a list of fields to color the layer.
```
        "layer_fields": { "A": [ "C" ],
                          "B": [ "B", "A" ],
                          "C": [ "B", "A" ],
                          "D": [ "B", "A" ],
                          "E": [ "B", "A" ],
                          "F": [ "B", "A" ],
                          "G": [ "B", "A" ],
                          "H": [ "B", "A" ],
                          "I": [ "B", "A" ],
                          "J": [ "B", "A" ],
                          "K": [ "B", "A" ]
        },
```
  * **layers** - _layers_ defines a string of layers by a single character (26 layers?).
```
        "layers": "ABCDEFGHIJK",
```
  * **path** - see working_dir?
  * **type** - the overall class of the analysis set, e.g. "parametric-image-stack", "image-data-stack", "line-prober-csv-stack", "point-serie-prober-csv-stack", "time-csv-stack", "composite-image-stack", "catalyst-viewer"
  * metadata contains additional entries particular to each type of analysis
  * **title** - a short name for the set of analyses
* **name_pattern** - A string that describes the directory hierarchy. "{}" bracketed **arguments** are separated by "/"'s to indicate directory/subdirectory order. Each individual argument corresponds to one of the arguments. For example "{time}/{x_slice}".
* **working_dir** - Top level directory where original data products were stored?

Complete info.json file:

```
{
    "arguments": {
        "filename": {
            "default": "rgb.jpg",
            "label": "filename",
            "type": "list",
            "values": [  "rgb.jpg", "composite.json" ]
        },
        "field": {
            "default": "bottomDepth",
            "label": "field",
            "type": "list",
            "values": [ "bottomDepth", "temperature", "salinity" ]
        },
        "layer": {
            "default": "_",
            "label": "layer",
            "type": "list",
            "values": [ "_", "A", "B", "C", "D", "E", "F", "G", "H", "I", "J" ]
        },
        "phi": {
            "default": "0.0",
            "label": "phi",
            "type": "range",
            "values": [ "0.0", "20.0", "40.0", "60.0", "80.0", "100.0", "120.0", "140.0", "160.0", "180.0", 
                        "200.0", "220.0", "240.0", "260.0", "280.0", "300.0", "320.0", "340.0" ]
        },
        "theta": {
            "default": "15.0",
            "label": "theta",
            "type": "range",
            "values": [ "15.0", "40.0", "65.0", "90", "115.0", "140.0", "165.0" ]
        },
        "time": {
            "default": "0",
            "label": "time",
            "type": "range",
            "values": [ "0", "10", "20", "30", "40", "50", "60", "70", "80", "90", "100" ]
        }
    },
    "cost": {
        "image-width": 500,
        "images": 1386,
        "space": 2971263922,
        "time": 13566.501937627792
    },
    "metadata": {
        "description": "MPAS 120KM simulation collecting contours on salinity and 
                       temperature.",
        "dimensions": [ 500, 500 ],
        "fields": {
            "A": "salinity",
            "B": "temperature",
            "C": "bottomDepth"
        },
        "id": "composite-contours",
        "layer_fields": { "A": [ "C" ],
                          "B": [ "B", "A" ],
                          "C": [ "B", "A" ],
                          "D": [ "B", "A" ],
                          "E": [ "B", "A" ],
                          "F": [ "B", "A" ],
                          "G": [ "B", "A" ],
                          "H": [ "B", "A" ],
                          "I": [ "B", "A" ],
                          "J": [ "B", "A" ],
                          "K": [ "B", "A" ]
        },
        "layers": "ABCDEFGHIJK",
        "offset": { "AC": 1,
                    "BA": 3,  "BB": 2,
                    "CA": 5,  "CB": 4,
                    "DA": 7,  "DB": 6,
                    "EA": 9,  "EB": 8,
                    "FA": 11, "FB": 10,
                    "GA": 13, "GB": 12,
                    "HA": 15, "HB": 14,
                    "IA": 17, "IB": 16,
                    "JA": 19, "JB": 18,
                    "KA": 21, "KB": 20
        },
        "path": "composite-contours",
        "pipeline": [
            {
                "ids": [ "A" ],
                "name": "Earth core",
                "type": "layer"
            },
            {
                "children": [
                    {
                        "ids": [ "B" ],
                        "name": "t=5.0",
                        "type": "layer"
                    },
                    {
                        "ids": [ "C" ],
                        "name": "t=10.0",
                        "type": "layer"
                    },
                    {
                        "ids": [ "D" ],
                        "name": "t=15.0",
                        "type": "layer"
                    },
                    {
                        "ids": [ "E" ],
                        "name": "t=20.0",
                        "type": "layer"
                    },
                    {
                        "ids": [ "F" ],
                        "name": "t=25.0",
                        "type": "layer"
                    }
                ],
                "ids": [ "B", "C", "D", "E", "F" ],
                "name": "Contour by temperature",
                "type": "directory"
            },
            {
                "children": [
                    {
                        "ids": [ "G" ],
                        "name": "s=34.0",
                        "type": "layer"
                    },
                    {
                        "ids": [ "H" ],
                        "name": "s=35.0",
                        "type": "layer"
                    },
                    {
                        "ids": [ "I" ],
                        "name": "s=35.5",
                        "type": "layer"
                    },
                    {
                        "ids": [ "J" ],
                        "name": "s=36.0",
                        "type": "layer"
                    },
                    {
                        "ids": [ "K" ],
                        "name": "s=36.5",
                        "type": "layer"
                    }
                ],
                "ids": [ "G", "H", "I", "J", "K" ],
                "name": "Contour by salinity",
                "type": "directory"
            }
        ],
        "title": "Composite contours",
        "type": "composite-image-stack"
    },
    "name_pattern": "{time}/{theta}/{phi}/{filename}",
    "working_dir": composite-contours"
}
```