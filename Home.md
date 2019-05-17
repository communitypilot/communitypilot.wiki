Welcome to the communitypilot wiki!

## SHORT TERM GOALS:
### MODULARIZING
1.  Create a system to detect cars by VIN instead of CAN IDs.
1.  Abstract all the cars into modules that can be downloaded on installation / vehicle detection. We only want to download files (dbc, values, interface, etc) for the car the Eon will be installed in. The "carFingerprint" should be saved into params and loaded from there. Panda safety should also default to the safety of the car it is installed inside of.
1.  InstallAssistant - this utility will be the first thing the user sees after the openpilot-core has downloaded. It is a frontend for identifying the car and downloading relevant modules.
1.  Custom UI APKFrame. Because the user does need a home screen.