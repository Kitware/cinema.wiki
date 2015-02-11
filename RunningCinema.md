## Getting Started

1. Clone this repository.
2. `cd web/dist`
3. `ln -s $somewhere/data data` .
   Note that your cinema dataset directory may not be named "data".
   For example, running `paraview.data_exploration.testDynamicLighting()` will generate `/tmp/wavelet/composite` by default, so `ln -s /tmp/wavelet/composite data` would be the proper way to link the data into place.
4. `npm install`
5. `python -m SimpleHTTPServer`
6. Point your browser to [localhost:8000](http://localhost:8000/)
 