To generate synthetic data for testing and development:

To make a standard composite data set.
```
pvpython ParaView/Plugins/RGBZView/Scripts/TestMPIDataExploration.py
```

To make data that is suitable for dynamic lighting:
```
from a paraview built with Dave's cinema branches (both VTK and ParaView)
pvpython
import paraview.data_exploration
paraview.data_exploration.test5()
```

(Note that newer versions of ParaView do not provide test5, but you can run testDynamicLighting instead... just be sure to load the RGBZView plugin first: `LoadPlugin('/path/to/lib/libRGBZView.dylib', True, globals()); paraview.data_exploration.testDynamicLighting()`)

There is also now a `data_generation` subdirectory inside of the top level `scripts` directory where we are beginning to accumulate data generation scripts.  The first one in there shows how to create a Cinema dataset from the `disk_out_ref.ex2` data set found in the `ParaViewData` repository.
