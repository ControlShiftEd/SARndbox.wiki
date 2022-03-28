Taken from the following page: [Software Installation](https://web.cs.ucdavis.edu/~okreylos/ResDev/SARndbox/index.html)

This page holds complete, step-by-step installation and set-up instructions for the AR Sandbox software, starting from a blank desktop PC with an Nvidia GeForce graphics processing unit (GPU). These instructions are based on the current version of the Linux Mint operating system.

Installation steps 1 to 5 install Linux and the AR Sandbox software, including its underlying Vrui and Kinect packages.

#### Step 1: Install Linux

Install the 64-bit version of Linux Mint 20.3 ("Una") with MATE desktop environment on a blank desktop computer. This needs to be a real computer; the AR Sandbox does not work from inside a virtual machine.

If you plan to run the AR Sandbox as a computational appliance, i.e., a closed system with no Internet connection, keyboard, mouse, or monitor beside the projector, where the AR Sandbox application starts automatically when you power on the PC, you should prepare for this early on during the installation of Linux. One of the installation steps is to create a user account on the new operating system. At that point, check the option to log into that account automatically, and do not assign a password. Then, after the installation is done, follow optional Step 16 and Step 17.

#### Step 2: Install Nvidia Driver

Install vendor-supplied drivers for your Nvidia graphics card. Open the Control Center, select "Driver Manager," wait for the panel to show up and the list of available drivers to be populated, and then select the recommended Nvidia binary driver and press "Apply Changes." Then wait until the change is complete (might take a while), and reboot your computer when prompted.

After installing the driver and rebooting the computer, check that the driver is working correctly by opening a terminal window and entering precisely the following command:

	glxinfo | grep vendor

The terminal should reply with the following:

	server glx vendor string: NVIDIA Corporation
	client glx vendor string: NVIDIA Corporation
	OpenGL vendor string: NVIDIA Corporation

If the reply is different, specifically, if it does not print "NVIDIA Corporation" in all three lines, something went wrong with driver installation. This issue needs to be corrected before continuing.

#### Step 3: Install the Vrui VR Development Toolkit

Open a terminal window and enter precisely the following commands (if in doubt, copy & paste directly from this web page, one line at a time). ~ is shorthand for the user's home directory:

	cd ~
	wget http://web.cs.ucdavis.edu/~okreylos/ResDev/Vrui/Build-Ubuntu.sh
	bash Build-Ubuntu.sh

The script run in the last command will ask you for your user's password to install prerequisite libraries, and then build the Vrui VR Toolkit. That will take a little while and produce lots of output. In the end, you'll be greeted by a spinning globe in a window.

This is a good opportunity to familiarize yourself with Vrui's basic user interface. Several utilities used in subsequent installation steps, and even the AR Sandbox itself, are Vrui applications. The UI is described in some detail in Vrui's online documentation, specifically the "Using Vrui Applications" page, but here are the most important bits:

- **Main Menu:** Press (and hold) the right mouse button to pop up the main application menu. Then move the mouse to the "Rotate Earth" menu entry, and release the right mouse button. The globe should stop spinning.
- **Rotate:** While pressing and holding the left mouse button, moving the mouse will rotate the 3D view in the window around the window center.
- **Pan:** To "pan," i.e., to move the globe left/right/up/down in the window, press and hold the "z" key on the keyboard, and move the mouse (without pressing any mouse buttons) left/right/up/down. Using keyboard keys as extra mouse buttons in this way is a common approach in Vrui applications.
- **Scale:** To "scale," i.e., to grow or shrink the globe in the window, press and hold both the "z" key and the left mouse button, and move the mouse up/down.
- **Recenter:** Should you ever get lost, i.e., nothing shows up in the window and you don't know how to get the contents back, you can reset the view to the default by either (1) selecting "Reset View" from the "View" submenu of the "Vrui System" sub-menu, or (2)  by pressing "Win+Home," i.e., holding the "Windows" key, and then pressing the "Home" key.
- **Tool Assignment:** Now press and hold some keyboard key, let's say "1." There is no function currently assigned to that key, thus, Vrui will pop up the tool selection menu, showing many different functions that can be dynamically assigned to it. The root (top-level) tool menu contains the most important application-specific tools such as the "Extract Planes" tool used in Step 8 as well as several sub-menus bundling tools with common purposes. Move the mouse (without pressing any other keys or buttons) to open the "Utility" sub-menu, then move to the "Curve Editor" entry, and let go of the "1" key. This will assign a Curve Editor tool to the key and pop open the Curve Editor's control dialog. You can move the dialog by grabbing its blue title bar with the left mouse button and dragging it with the mouse. You can also use the left mouse button to interact with the dialog, e.g., drag the "Line Width" slider, or select different colours. To draw curves, move the mouse back into the main window, press and hold "1," and move the mouse. Dynamically assigning functions to mouse buttons or keyboard keys is a very common operation in Vrui applications. To delete the Curve Editor tool, move the mouse into the "tool trash can," the red rectangle in the lower-left window corner, and press and release the "1" key.

When you are done exploring, close the globe window and go back to the same terminal window as before to continue.

Once the spinning globe appeared, you can delete the Vrui installation script by running it in the same terminal window:

	rm ~/Build-Ubuntu.sh

#### Step 4: Install the Kinect 3D Video Package

To install the Kinect 3D Video Package, run in the same terminal window:

	cd ~/src
	wget http://web.cs.ucdavis.edu/~okreylos/ResDev/Kinect/Kinect-3.10.tar.gz
	tar xfz Kinect-3.10.tar.gz
	cd Kinect-3.10
	make
	sudo make install
	sudo make installudevrules
	ls /usr/local/bin

The sixth command might ask you to enter your password one more time; if so, enter it to continue. Check that the list of names printed by the last command contains `KinectUtil` and `RawKinectViewer`.

#### Step 5: Install the Augmented Reality Sandbox

To install the Augmented Reality Sandbox software itself, run in the same terminal window:

	cd ~/src
	wget http://web.cs.ucdavis.edu/~okreylos/ResDev/SARndbox/SARndbox-2.8.tar.gz
	tar xfz SARndbox-2.8.tar.gz
	cd SARndbox-2.8
	make
	ls ./bin

Check that the list of names printed by the last command contains `CalibrateProjector`, `SARndbox`, and `SARndboxClient`. The AR Sandbox calibration utility and main application are now in `~/src/SARndbox-2.8/bin`.

### System Integration, Configuration, and Calibration

Installation steps 6 to 11 connect the additional system components, i.e., the 3D camera (Kinect or another camera) and the digital projector, physically align them with the sandbox for optimal image quality, and calibrate the camera to the projector so that real and projected features in the sandbox line up precisely.

#### Step 6: Connect and Configure the 3D Camera

Plug in your 3D camera and download intrinsic calibration parameters directly from its firmware. In a terminal window, run:

	sudo /usr/local/bin/KinectUtil getCalib 0

This might ask you for your password again; if so, enter it to continue.

#### Step 7: Align the 3D Camera

Align your camera so that its field of view covers the interior of your sandbox. Use `RawKinectViewer` to guide you during alignment. To start it, run in a terminal window:

	cd ~/src/SARndbox-2.8
	RawKinectViewer -compress 0

Ignore the colour video stream on the right side of `RawKinectViewer`'s display window and focus on the depth image stream on the left (the AR Sandbox does not use the colour video stream). Move and/or rotate the camera until it can see the entire interior of your sandbox.

#### Step 8: Measure Sandbox's Base Plane Equation

Calculate your sandbox's base plane, by following the instructions in the [AR Sandbox calibration video](https://www.youtube.com/watch?v=EW2PtRsQQr0). You can use the already-running instance of `RawKinectViewer` from Step 7.

To recap, you need to bind an **Extract Planes** tool from the root tool menu to some unused mouse button or keyboard key (see the note on **Tool Assignment** in Step 3 for details), then select **Average Frames** from `RawKinectViewer`'s main menu, wait for the depth image display to freeze, and then draw a rectangle on the depth image by pressing and holding the button/key to which you assigned the **Extract Planes** tool. This will print the plane equation best fitting the selected rectangle to the terminal window from which you ran `RawKinectViewer`. After extracting the base plane, you should turn **Average Frames** back off in `RawKinectViewer`'s main menu.

You need to enter the base plane equation (and the 3D sand surface extents in the next step) into the BoxLayout.txt file in `etc/SARndbox-2.8` inside the SARndbox source directory. To edit the file using xed, run in a terminal window:

	cd ~/src/SARndbox-2.8
	xed etc/SARndbox-2.8/BoxLayout.txt &

`RawKinectViewer` prints two plane equations when a depth plane is extracted: the first in-depth space, the second in camera space. The AR Sandbox needs the second, camera-space, plane equation. After copying it, the equation has to be reformatted slightly. RawKinectViewer will print:

	Camera-space plane equation: x * <some vector> = <some offset>

where `<some vector>` is a three-component direction vector defining the "up" direction in camera coordinates, typically close to `(0.0, 0.0, 1.0)`, and `<some offset>` is the vertical position of the measured plane underneath the camera, which is in centimetres and negative. `BoxLayout.txt` needs that plane equation in the following format:

	<some vector>, <some offset>

where the direction vector and the offset are separated by a comma.

**Note:** For some reason, the depth plane equation reported by second-generation Kinect cameras (Kinect-for-Xbox-One) may be inverted. Before continuing, check that the fourth component (offset) of the camera-space plane equation is in fact negative. If it is not, flip the signs of all four components of the plane equation in BoxLayout.txt, e.g., `(-0.01, 0.04, -0.9991), 105.3` becomes `(0.01, -0.04, 0.9991), -105.3`.

#### Step 9: Measure Sandbox's 3D Box Corner Positions

Measure the 3D extents of the sand surface. As of version 3.2 of the Kinect package, this can be done inside `RawKinectViewer` as well by following the instructions in the AR Sandbox calibration video, starting at 4:10. Make sure to measure the box corners in the order **lower-left, lower-right, upper-left, upper-right**.

To recap, you need to bind a **Measure 3D Positions** tool from the root tool menu to some unused mouse button or keyboard key (see Step 3 for details), and then click on the corners of your sandbox in the depth image using the button/key to which you assigned the **Measure 3D Positions** tool. This will print a sequence of 3D positions to the terminal window from which you ran `RawKinectViewer`.

After you have copied the box corner positions into the text editor as described in the video, save the file (via the "File" menu or by pressing Ctrl-s), and quit the text editor (via the "File" menu or by pressing Ctrl-q or by closing the window).

After Steps 8 and 9 have been completed, the contents of `BoxLayout.txt` should look like the following, with different numbers depending on your installation:

	(-0.0076185, 0.0271708, 0.999602), -98.0000
	(  -48.6846899089,   -36.4482382583,   -94.8705084084)
	(   48.3653058763,   -34.3990483954,   -89.3884158982)
	(   -50.674914634,    35.8072086558,   -97.4082571497)
	(   48.7936140481,    36.4780970044,     -91.74159795)

Ensure that this text starts in the first column of the first line and that the file contains no other text at all.

#### Step 10: Align the Projector

Align your projector such that its image fills the interior of your sandbox. You can use the calibration grid drawn by Vrui's `XBackground` utility as a guide. In a terminal window, run:

	XBackground

After the window showing the calibration grid appears, press F11 to toggle it into full-screen mode. Ensure that the window really covers the entire screen, i.e., that there are no title bar, desktop panel, or other decorations left. Press the "Esc" key to close XBackground's window when you're done.

Ensure to disable all-digital image distortion features of your projector before alignment, and only use optical features, i.e., optical focus adjustment and optical zoom. Specifically, disable any kind of digital keystone correction, and check that the projector maps the incoming video signal 1:1 to its display pixels. The best way to check for 1:1 matching is to look at the central horizontal bar in `XBackground`'s test image. It should be a clear pattern of alternating white and black one-pixel-wide vertical lines with no smearing or stair steps.

Slight over projection outside of the sandbox, and any remaining keystone distortion of the projected image, will be taken care of by the following projector calibration step.

#### Step 11: Projector/Camera Calibration

Calibrate the Kinect camera and the projector with respect to each other by running the `CalibrateProjector` utility:

	cd ~/src/SARndbox-2.8
	./bin/CalibrateProjector -s <width> <height>

where `<width>` and `<height>` are the width and height of your projector's image in pixels, respectively. For example, for an XGA projector like the recommended BenQ model, the command would be:

	./bin/CalibrateProjector -s 1024 768

Ensure that the given image size exactly matches the size of the projector's input video signal.

**Very important:** Set `CalibrateProjector`'s window to full-screen mode by pressing F11 before proceeding. Then follow the instructions in the AR Sandbox calibration video, starting at 10:10.

To recap, you need to bind a "Capture" tool from the root tool menu to two unused mouse buttons or keyboard keys to capture tie points. For example, to bind a "Capture" tool to the "1" and "2" keys, first press and hold "1." This will pop up in the tool selection menu. While holding "1," move the mouse to highlight the "Capture" menu entry. Then let go of the "1" key. This will close the tool selection menu, and open a "Creating Capture Tool..." dialog prompting you to press another key for the tool function "Capture Background." Now press and release the "2" key. This will close the dialog, and finish the tool assignment. Afterwards, press and release "1" to capture a tie point and advance calibration, and press and release "2" to re-capture the background sand surface after you have made any changes to it, such as digging a hole to capture a low tie point.

**Please read the preceding paragraph carefully, and follow its instructions precisely.** If you get a red screen in response to pressing a key/button during calibration, you are pressing the wrong key/button. The first assigned tool key ("1" in the instructions above) will capture a tie point and advance calibration, i.e., move the calibration crosshairs. The second assigned tool key ("2" in the instructions above) will re-capture the background, indicated by turning the display red for a few seconds, and not advance calibration.

The calibration program expects a disk of 120mm (4.7") in diameter, which is a standard CD, CD-ROM, or DVD. The easiest way to create a calibration disk is to glue a sheet of white paper to the data side of a CD/DVD/..., carefully cut around the edge of the CD, and draw a cross onto the paper that intersects exactly in the center of the CD's hole.

**Note:** Do not worry if the projected calibration image (yellow background, yellow or green disk) does not line up with the physical sandbox. This calibration step will make the image line up after it's done.

#### Step 12: Running the Augmented Reality Sandbox

At this point, the Augmented Reality Sandbox is configured, calibrated, and ready to run. To run the main AR Sandbox application, run in a terminal window:

	cd ~/src/SARndbox-2.8
	./bin/SARndbox -uhm -fpv

The `-uhm` argument tells the `SARndbox` application to apply an elevation colour map to the sand surface, and the `-fpv` argument tells it to use the projector/camera calibration collected in Step 11.

**Very important:** Set `SARndbox`'s window to full-screen mode by pressing F11, or the projector/camera calibration will not line up.
