You can create a desktop icon to launch the AR Sandbox. This is best done in two steps: first, create a shell script to launch the SARndbox application with all command-line arguments; second, link that shell script to a desktop icon. To create a shell script, run it in a terminal window:

	xed ~/src/SARndbox-2.8/RunSARndbox.sh

This will open an editor window with an empty file. Paste exactly the following contents into that file:

	#!/bin/bash

	# Enter SARndbox directory:
	cd ~/src/SARndbox-2.8

	# Run SARndbox with proper command line arguments:
	./bin/SARndbox -uhm -fpv

Add any command-line arguments you normally use to the last line. Then save the file, exit the text editor, and run in the same terminal:

	chmod a+x ~/src/SARndbox-2.8/RunSARndbox.sh

This will tell the operating system that the shell script can be executed.

To create a desktop icon, run in a terminal window:

	xed ~/Desktop/RunSARndbox.desktop

Into the empty text file, paste the following contents:

	#!/usr/bin/env xdg-open
	[Desktop Entry]
	Version=1.0
	Type=Application
	Terminal=false
	Icon=mate-panel-launcher
	Icon[en_US]=
	Name[en_US]=
	Exec=/home/<username>/src/SARndbox-2.8/RunSARndbox.sh
	Comment[en_US]=
	Name= Run SARndbox
	Comment=

Replace `<username>` with your actual user name, to locate the shell script created in the previous step. Then save the file, exit the text editor, and make the file executable:

	chmod a+x ~/Desktop/RunSARndbox.desktop

Now, double-clicking the icon will start the AR Sandbox with all command-line arguments.