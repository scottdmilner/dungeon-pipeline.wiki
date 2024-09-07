# Open Anim File

The **Open Anim File** shelf tool will search for a Maya file in the pipe that matches the selected shot and open it. If one is not found, it will build a new file and save it to the pipe. It will then set the timeline, import the rigs, and import the environment published from Houdini based on the Time, Set, and Asset attributes stored in ShotGrid.

If ***shot-level*** changes need to be made to the environment, you can simply transform objects in the environment as needed. When you save the file, an override file will also be saved out of the tweaks you made to the layout for that shot. If you need to remove an object, right-click on it in the outliner and press **Deactivate Prim**. 

<img src="https://github.com/user-attachments/assets/fb7b3f99-9a72-4d1c-9c2c-0b3b492ea3af" width="300"/>

