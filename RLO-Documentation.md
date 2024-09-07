# Open RLO File

The **Open RLO File** shelf tool will search for a Maya file in the pipe that matches the selected shot and opens it. If one is not found, it will duplicate the currently open file (ie a previs file) and save it as a the new RLO file. It will then set the timeline, and import the environment published from Houdini based on the Time and Set attributes stored in ShotGrid.

# Pin Shift
The **Pin Shift** tool is from Craig's team at Premise. It will shift animation curves backwards and forwards on the timeline. This should help you line up animation from a previs file to have the correct starting timecode (1001).

# Publish Camera
The **Publish Camera** tool will take the camera you select in the dropdown and publish out a USD file with the camera in it to the pipe. This will be later imported into Houdini and Maya for animation, FX, and lighting.