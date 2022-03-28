# Command Line Arguments

The SARndbox has a plethora of command-line arguments that can be used to configure your sandbox without requiring changes in your files.

 Command | Default | Description 
 --- | --- | ---
 `-h` | | Prints this help message
 `-remote [<listening port ID>]` | listening port ID: 26000 | Creates a data streaming server listening on TCP port <listening port ID>.
 `-c <camera index>` | 0 | Selects the local 3D camera of the given index (0: first camera on USB bus).
 `-f <frame file name prefix>` | | Reads a pre-recorded 3D video stream from a pair of color/depth files of the given file name prefix.
| `-s <scale factor>` | 100.0 (1:100 scale, 1cm in sandbox is 1m in terrain) | Scale factor from real sandbox to simulated terrain.
| `-slf <sandbox layout file name>` | | Loads the sandbox layout file of the given name.
| `-er <min elevation> <max elevation>` | Range of elevation color map | Sets the range of valid sand surface elevations relative to the ground plane in cm.
| `-hmp <x> <y> <z> <offset>` | | Sets an explicit base plane equation to use for height color mapping
| `-nas <num averaging slots>` | 30 | Sets the number of averaging slots in the frame filter; latency is <num averaging slots> * 1/30 s.
| `-sp <min num samples> <max variance>` | 10 2 | Sets the frame filter parameters minimum number of valid samples and maximum sample variance before convergence.
| `-he <hysteresis envelope>` | 0.1 | Sets the size of the hysteresis envelope used for jitter removal.
| `-wts <water grid width> <water grid height>` | 640 480 | Sets the width and height of the water flow simulation grid.
| `-ws <water speed> <water max steps>` | 1.0 30 | Sets the relative speed of the water simulation and the maximum number of simulation steps per frame.
| `-rer <min rain elevation> <max rain elevation>` | Above range of elevation color map | Sets the elevation range of the rain cloud level relative to the ground plane in cm.
| `-rs <rain strength>` | 0.25 | Sets the strength of global or local rainfall in cm/s.
| `-evr <evaporation rate>` | 0.0 | Water evaporation rate in cm/s.
| `-dds <DEM distance scale>` | 1.0 | DEM matching distance scale factor in cm.
| `-wi <window index>` | 0 | Sets the zero-based index of the display window to which the following rendering settings are applied.
| `-fpv [projector transform file name]` | | Fixes the navigation transformation so that Kinect camera and projector are aligned, as defined by the projector transform file of the given name.
| `-nhs` | Default | Disables hill shading
| `-uhs` | | Enables hill shading
| `-ns` | | Disables shadows
| `-us` | | Enables shadows
| `-nhm` | Default | Disables elevation color mapping
| `-uhm [elevation color map file name]` | | Enables elevation color mapping and loads the elevation color map from the file of the given name. 
| `-ncl` | | Disables topographic contour lines 
| `-ucl [contour line spacing]` | 0.75 | Enables topographic contour lines and sets the elevation distance between adjacent contour lines to the given value in cm.
| `-rws` | | Renders water surface as geometric surface 
| `-rwt` | Default | Renders water surface as texture 
| `-wo <water opacity>` | 2.0 | Sets the water depth at which water appears opaque in cm.
| `-cp <control pipe name>` | | Sets the name of a named POSIX pipe from which to read control commands