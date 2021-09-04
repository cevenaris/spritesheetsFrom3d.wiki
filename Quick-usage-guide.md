When you first run the project you will notice that the main scene ("SpritesheetsFrom3d.tscn") is open. Make sure that you can see the script variables in the top right -- if you can't then click on another node and then back on the root node.

Next, if you want to use a 3d model from another application import it into godot. If you want to use a scene, either create one or copy it from another project. Once you have the model/scene file, enter its location in the "Model location" export value. 

Once you do that, change the value of "Number of sheets" to be however many spritesheets you want to create, up to a maximum of 10. Then click on the "Sheet names" PoolStringArray button, and set its size to the same number. Enter in the names that you want for each sheet, omitting the extension(".png"). The project will work even if you do not input enough names or if you input too many.

Click the "Fullscreen" option. Run the project by hitting F5 or the play button.

From there it is up to you what kind of sheets you want to make. The controls are the same as the default blender and godot editors, with the middle mouse button being used to rotate, middle mouse button + shift to pan, and scrolling the mouse wheel to zoom in or out. Taking a picture of the model is alt + s, and saving all the sheets is ctrl + s. Use the buttons on the right to change the camera position or mode. Ctrl + z undoes the last picture take, and ctrl + r resets the camera to the default position. 