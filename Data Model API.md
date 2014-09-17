## about

Cinema can be thought of as two independent components, the data producer and the data visualizer. Implementations for the two components can vary, as long as the two sides conform to a common data model. This document describes the data model API.

_**See**_: ParaViewSource in /ParaView/Wrapping/Python/paraview/vtk/data_exploration.py where the data model is produced on the server using ParaView Catalyst or ParaView's pvbatch/pvpython.

_**See**_: [VisualizationModel.js](https://github.com/Kitware/cinema/blob/master/web/src/js/lib/models/VisualizationModel.js) where data model is ingested by Cinema.

## where

The image database are organized in a hierarchy with an _info.json_ file at the top, which describes the image database conforming to the API described here.

# API

##1 - arguments

```
    "arguments": {
```
Contains a list of arguments for Cinema where only **filename** required. We provide _default_ for the argument, _label_ to possibly be used in a graphical user interface, _type_ equal to **item**, **list** or **range** that applies to _values_, which is the actual argument.

###filename

```
        "filename": {
            "default": "rgb.jpg",
            "label": "filename",
            "type": "list",
            "values": [  "rgb.jpg", "composite.json" ]
        },
```
Defines the filenames of the files to be pulled into Cinema.

###field
```
        "field": {
            "default": "bottomDepth",
            "label": "field",
            "type": "list",
            "values": [ "bottomDepth", "temperature", "salinity" ]
        },
```
Defines the fields available to color map the visualization objects.

###layer
```
        "layer": {
            "default": "_",
            "label": "layer",
            "type": "list",
            "values": [ "_", "A", "B", "C", "D", "E", "F", "G", "H", "I", "J" ]
        },
```
List of the layers that could be composited by Cinema. The convention is to use "_" for the background layer and base64 characters ("A", ..., "Z", "a", ..., "z", ...) for the additional layers.

###phi
```
        "phi": {
            "default": "0.0",
            "label": "phi",
            "type": "range",
            "values": [ "0.0", "20.0", "40.0", "60.0", "80.0", "100.0", "120.0", "140.0", "160.0", "180.0", 
                        "200.0", "220.0", "240.0", "260.0", "280.0", "300.0", "320.0", "340.0" ]
        },
```
List of the phi longitude samplings for the camera.

###theta
```
        "theta": {
            "default": "15.0",
            "label": "theta",
            "type": "range",
            "values": [ "15.0", "40.0", "65.0", "90", "115.0", "140.0", "165.0" ]
        },
```
List of the theta latitude samplings for the camera.

###time
```
        "time": {
            "default": "0",
            "label": "time",
            "type": "range",
            "values": [ "0", "10", "20", "30", "40", "50", "60", "70", "80", "90", "100" ]
        }
    },
```
List of the time temporal samplings the image database.

##2 - cost

```
    "cost": {
        "image-width": 500,
        "images": 1386,
        "space": 2971263922,
        "time": 13566.501937627792
    },
```
Contains cost measurements for image database construction. _image-width_ is the width of the images. _images_ is the number of images contained in the image database. _space_ is the bytes used to hold the image database. _time_ is the compute wall clock time used to create the image database.

##3 - metadata

```
  "metadata": {
```
Contains the core metadata that describes the image database to Cinema.

###description
```
        "description": "MPAS 120KM simulation collecting contours on salinity and temperature.",
```
A description of the analysis and image database.

###dimensions
```
        "dimensions": [ 500, 500 ],
```
Size of the imagery in the image database.

###fields
```
        "fields": {
            "A": "salinity",
            "B": "temperature",
            "C": "bottomDepth"
        },
```
Defines the RGB fields available to color map the visualization objects.

###scalars
```
        "scalars": {
            "D": "vRTData",
            "E": "vBrownianVectorsX",
            "F": "vBrownianVectorsY"
        },
```
Defines the scalar fields available for the visualization objects.

###id
```
        "id": "composite-contours",
```
Like any other identification, _id_ is intended to be used to distinguish this image database from another image database in the **_In Situ_ Workbench** setting, but has been, typically, set to the same value as the _path_ and working directory (_working_dir_). We should find another way to identify the individual image databases and remove this key from the metadata.

###layer_fields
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
_layer_fields_ defines the mapping between layers and fields or scalars for color mapping. The layer key is associated with a list of fields to color the layer or scalars that can be used to compute colors dynamically.

###layers
```
        "layers": "ABCDEFGHIJK",
```
_layers_ defines a string of layers by a single character (64 layers).

###offset
```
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
```
_offset_ defines offset of each image layer into the image sprite.

###path
```
        "path": "composite-contours",
```
_path_ was intended to provide the base path prepend the _name_pattern_. Over time, the _name_pattern_ was assumed to be relative to the _info.json_ file. In this example, the _path_ is the same as the _id_, which is the same as the _working_dir_.

###pipeline

```
        "pipeline": [
```
_pipeline_ is a list that describes the grouping of layers to use in defining a graphical user interface.

**_type=layer_**
```
            {
                "ids": [ "A" ],
                "name": "Earth core",
                "type": "layer"
            },
```
_ids_ is a single layer list associating a visualization object layer with this pipeline layer. _name_ provides a label of this layer to use for a graphical user interface element. _type_ is _layer_.

**_type=directory_**
```
            {
                "children": [...],
                "ids": [ "B", "C", "D", "E", "F" ],
                "name": "Contour by temperature",
                "type": "directory"
            },
```
_ids_ and _name_ are defined similarly as with _type=layer_. _type_ is _directory_.

**_children_ of _type=directory_**
```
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
```
_children_ is a list of the individual children layers in the directory, and are described as _type=layer_ above.

###title
```
        "title": "Composite contours",
```
_title_ is a short name of the analysis and image database.

###type
```
        "type": "composite-image-stack"
```
_type_ is the overall class of the analysis set. Examples include: "_parametric-image-stack_", "_image-data-stack_", "_line-prober-csv-stack_", "_point-series-prober-csv-stack_", "_time-csv-stack_", "_composite-image-stack_", and "_catalyst-viewer_".

##4 - name_pattern
```
    "name_pattern": "{time}/{theta}/{phi}/{filename}",
```
_name_pattern_ is a string that describes the image database hierarchy. "{}" bracketed **arguments** are separated by "/"'s to indicate directory/subdirectory order. Each individual argument corresponds to one of the arguments. For example "{time}".

##5 - working_dir

_working_dir_ was intended to provide the base path prepend the _name_pattern_. Over time, the _name_pattern_ was assumed to be relative to the _info.json_ file. In this example, the _working_dir_ is the same as the _id_, which is the same as the _path_.

# example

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

# proposed changes

Proposed changes attempt to maintain backwards compatibility while both clarifying the data model API and enabling new features.

##1 - arguments

### files

```
    "files": {
      "image": "rgb.jpg",
      "composite": "composite.json"
    },
```
Either _files_ or the old argument _filename_ is required to define the filenames of the files to be pulled into Cinema. In the case of compositing, Cinema requires an image sprite, _image_, and a layer ordering file, _composite_.

##3 - metadata

###fields

```
    "fields": {
      "A": "temperature",
      ...
    },
```

_fields_ maintains the same format, but is to be strictly for rgb-based image color mapping.

###scalars

```
    "scalars": {
      "B": "x position",
      ...
    },
```
_scalars_ is a new metadata item that uses 24-bit float-based images for interactive color mapping.