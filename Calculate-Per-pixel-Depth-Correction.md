#### Step 6a (Optional): Calculate Per-pixel Depth Correction

First-generation Kinect cameras (Kinect-for-Xbox-360) have a certain amount of non-linear depth distortion. If you point such a camera at a flat surface, the 3D reconstruction will not be flat, but slightly bowl-shaped. This distortion can prevent getting a good alignment between the physical sand surface and the topographic map projection in Step 10.

`RawKinectViewer` has a built-in calibration utility to correct this distortion. This step is not necessary for the operation of the AR Sandbox, but it usually improves alignment quality. Again, this issue only applies to first-generation Kinect cameras (models 1414, 1473, and 1517). It is easiest to perform this calibration step with the Kinect camera removed from the AR Sandbox, so if your Kinect is difficult to remove after assembly, it might be a good idea to do this step before putting it in place.

To perform per-pixel depth correction, place your Kinect camera such that it faces a large flat non-shiny surface, like an empty wall. Then start `RawKinectViewer` as administrator, as it will need to write a calibration file to the system location `/usr/local/etc/Vrui-8.0/Kinect-3.10`. In a terminal window, run:

	sudo /usr/local/bin/RawKinectViewer -compress 0

and enter your password if/when asked.

To begin calibration, move your camera towards the flat surface until black blotches start appearing in the depth image stream on the left side of `RawKinectViewer`'s display window, and then pull back until there are only small and isolated black spots. It is best to have the camera face the flat surface head-on; rotate the camera left/right and up/down until the displayed depth colour is uniform between the left, right, top, and bottom edges.

Next, assign a calibration tool to two arbitrary keys. Press the first key, say "A", and move the mouse to highlight **Calibrate Depth Lens** in the tool selection menu that pops up, then release the key. This will close the tool selection menu and open a **Creating Calibrate Depth Lens Tool...** dialog prompting you to press another key for the tool function **Calibrate**. Pick a key, say "S", press and release it. This will close the dialog, and finish the tool assignment.

To capture a calibration tie point, keep the camera very still and press the "A" key once. This will show a **Capturing average depth frame...** message. Do not touch or move the camera while this message is being displayed. After it disappears a few seconds later, move the camera a little distance further away from the flat surface, and press "A" again to capture the next tie point.

Repeat this process a few times to collect anywhere between five and ten tie points, from distances between about 0.5m and 1.5m. Once done, press the "S" key. This will calculate per-pixel depth correction factors and write them to a calibration file in the `/usr/local/etc/Vrui-8.0/Kinect-3.10` directory. `RawKinectViewer` will print `Writing depth correction file /usr/local/etc/Vrui-8.0/Kinect-3.10/DepthCorrection-<camera serial number>.dat` when it is finished. If any error messages appear at this point, close `RawKinectViewer` and redo the entire process. Otherwise, close `RawKinectViewer`, install the camera in the AR Sandbox and continue with the next installation step.