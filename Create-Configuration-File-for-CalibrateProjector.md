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
