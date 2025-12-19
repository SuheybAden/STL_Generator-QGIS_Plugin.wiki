# Installing with the QGIS Plugin Manager
1. At the top navbar, go to "Plugins" > "Manage and Install Plugins..."
2. In the newly opened window, type "STL Generator" in the top search bar
3. Select the result labeled "STL Generator" and click on the "Install Plugin" button

Once the plugin installation has finished, you can find the plugin as an icon in the Plugins Toolbar at the top of the screen and/or under "Raster" > "STL Generator" in the top navbar

# Creating your first STL
1. At the top navbar, go to "Raster" > "STLGenerator" > "Generate an STL File", which will open a new popup window.
2. In the dropdown box under “Layer to Print”, select the layer that you want to make an STL out of.
    a. If you followed the steps for preparing the DEM files above, select the one layer you have if you only had one DEM file or select the layer named “Merged” if you had to merge multiple files.
3. Next, go to the "Model Settings" section below and enter the Model Height and Base Thickness in millimeters
    a. Model Height refers to the distance between the highest and lowest point of the DEM. Increasing this value will lead to more exaggerated highs and lows on the model
    b. Base Thickness refers to the the distance between the lowest point of the DEM and the bottom of the model. Increasing this value will increase the thickness of the model without affecting the terrain on top of the model.
4. Under the "Printer Settings" section, fill out all the parameters with the corresponding settings from you 3D printer and slicer
5. For the "File Location", enter the directory/folder you want to save the file to, using either the text box or by clicking on the three dots and using the file explorer
6. Finally, click on "Export to STL" and select where you want to save your STL file.

Once the plugin has finished generating your STL, you should find your STL file in the file location you entered.
