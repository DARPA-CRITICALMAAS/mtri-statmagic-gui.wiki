# Gather the requisite data layers for plotting
1. Go to the AWS tab.
2. Ensure that you have the proper AWS credentials set for MTRI's bucket (#Setting up AWS credentials).
3. To make the plot you'll have to pull all the feature attribution layers from a TA-3 CMA output.
- Set `Bucket to Search` to `statmagic`
4. For `Limit to Subdirectory` 
- eg. to get the CMA results for SRI National Prophyry Copper from the Mass Auto Encoder (MAE) put the following in the `Limit to Subdirectory`
- `data/sri_data/Maps/National Porphyry Copper/MAE` to restrict the results to that prefix
- and put `.tif` in to restrict results to only files with .tif extensions
5. Click `Search AWS Bucket`
![image](https://github.com/DARPA-CRITICALMAAS/mtri-statmagic-gui/assets/46454156/fa77b311-09d7-4f39-8f15-6a14e131d6da)
6. Select all the layers that are returned by clicking on the top result, holding the button, and dragging across all the layers to the bottom.
7. Click the `...` next to `Download Destination` to open a file dialog and choose a folder to download all the files.
![image](https://github.com/DARPA-CRITICALMAAS/mtri-statmagic-gui/assets/46454156/b1eef01f-28d9-4fa3-961b-ee6929da793e)

8. Click the `Download Layers From Bucket` Button. It may take up to several minutes to download depending on internet speed and the volume of the data

# Compile the data for plotting
To avoid having to open every feature attribution layer we compile all the layers into one multi-band raster stack
1. Click on the `Predictions` Tab
2. Click the arrow next to Compile Output Layers and click the `Compile Feature Attribution Layers` button
- This opens a file dialog to select which files to but into the raster stack
3. Select all the feature attribution files (Note: Should be all of them except for *Likelihoods.tif* and *Uncertainties.tif*
- (Hint) You can `ctrl+a` then the hold down ctrl and click to unselect files
![image](https://github.com/DARPA-CRITICALMAAS/mtri-statmagic-gui/assets/46454156/2513e7d8-6be1-4785-af4c-3d86740a2597)
4. Click `open` in the file dialog
5. A new dialog opens requesting where to save the compiled raster stack
 - Give it an appropriate name (a *.tif* will be added at the end)
 - eg. *National_porphyry_copper_feat_attr* 
 - and click save
6. After a few seconds a new layer named *Feature Attributions* will be added to the Table of Contents (TOC)

# Interact with the outputs with the plotting widget
1. If you haven't yet, you may want to add the Likelihood and Uncertainty Layers to the QGIS Project TOC
- The plotting tool will only grab data from the chosen layer in the widget, so it is probably most informative to have the Likelihood or Uncertainty layers at the top of the TOC
2. Click the arrow next to plotting tools and click the `Inspect/Plot Feature Attribution Scores`
 - an empty plotting widget will appear
3. Be sure that the *Feature Attributions* Layer is chosen next to `Raster Layer`
4. Click around on the map and the plot will update each click.
![image](https://github.com/DARPA-CRITICALMAAS/mtri-statmagic-gui/assets/46454156/d03e1b47-9f5b-462a-943b-6cda4f6b0760)
5. When you are done with the plotting tool choose another map tool (eg. pan map) and close the **Feature Attribution Plotter** window.

# Options

### Sort Values Checkbox 
- **Checked:** This will sort the attributions scores by magnitude, so the order of variables will by dynamic.
- **Unchecked:** The order of variables will stay constant in the plot.

### Remove weak contributors
- **Checked:** values between -0.005 and 0.005 will be dropped (Keeps the plot from getting very clustered if there are numerous layers).
- **Unchecked:** values from all attribution layers will be plotted.


