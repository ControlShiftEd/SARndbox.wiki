The Vrui VR toolkit supports per-application configuration files, to set display or interaction options, or pre-bind regularly-used tools. These configuration files are stored in a directory `~/.config/Vrui-<version>/Applications` and are given the same name as the application to which they belong, plus a .cfg extension. Create the configuration file directory by running it in a terminal window:

	mkdir -p ~/.config/Vrui-8.0/Applications

## Configuration File for CalibrateProjector

Create a configuration file for the `CalibrateProjector` application using the xed text editor:

	xed ~/.config/Vrui-8.0/Applications/CalibrateProjector.cfg

Into that new file, paste exactly the following text:

	section Vrui
		section Desktop
			section Window
				# Force the application's window to full-screen mode:
				windowFullscreen true
			endsection

			section Tools
				section DefaultTools
					# Bind a tie point capture tool to the "1" and "2" keys:
					section CalibrationTool
						toolClass CaptureTool
						bindings ((Mouse, 1, 2))
					endsection
				endsection
			endsection
		endsection
	endsection

If you now start `CalibrateProjector`, its window will cover the entire screen, with no title bars or panels remaining. If you press the "1" key, the program will capture a calibration tie point, and if you press the "2" key, it will re-capture the background, indicated by the screen turning red for two seconds.

You can replace the "1" and "2" key names in the "bindings" tag with any other keys you like.

## Create Configuration File for SARndbox

Create a configuration file for the SARndbox application using the xed text editor:

	xed ~/.config/Vrui-8.0/Applications/SARndbox.cfg

Into that new file, paste exactly the following text:

	section Vrui
		section Desktop
			# Disable the screen saver:
			inhibitScreenSaver true

			section MouseAdapter
				# Hide the mouse cursor after 5 seconds of inactivity:
				mouseIdleTimeout 5.0
			endsection

			section Window
				# Force the application's window to full-screen mode:
				windowFullscreen true
			endsection

			section Tools
				section DefaultTools
					# Bind a global rain/dry tool to the "1" and "2" keys:
					section WaterTool
						toolClass GlobalWaterTool
						bindings ((Mouse, 1, 2))
					endsection
				endsection
			endsection
		endsection
	endsection

Just like `CalibrateProjector`, this will force `SARndbox` to start in full-screen mode, ensuring that the calibration created using `CalibrateProjector` exactly matches the one used in the actual AR Sandbox. In addition, the `inhibitScreenSaver` setting will prevent the screen from blanking if no keys are pressed, and the `mouseIdleTimeout 5.0` setting will hide the mouse cursor after five seconds of inactivity. To get the cursor back (for menu interactions etc.), simply move the mouse. Finally, the `WaterTool` section binds a tool to add or remove water to/from the entire AR Sandbox, by pressing "1" to rain, and "2" to drain. As previously, set the binding to whatever keys you prefer.

