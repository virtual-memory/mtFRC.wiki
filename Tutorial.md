# mtFRC: Tutorial

## Introduction

mtFRC is a tool to quantify resolution as a function of depth in features of 3D microscopy images. It can also be used for 2D images. For further details, please refer to the paper:

> mtFRC: Depth-dependent resolution quantification of image features in 3D fluorescence microscopy

## Installation

Installation follows the standard process for ImageJ plugins. To install, simply copy the .jar file into the <code>plugins</code> folder and restart ImageJ.

For further information, see the [official ImageJ documentation](https://imagej.net/plugins/).

## Example

### Download dataset

For this example, the following files will be used:

- Drosophila brain fluorescence microscopy dataset
  - High-resolution, 2-photon images of a Drosophila brain expressing GFP pan-neuronally (nSyb>GFP).

- ROI set
  - These will be used to analyse resolution in the central brain region.

The files can be downloaded at the links above.

### Load data

First, load the image stack. In ImageJ, go to:

<code>File -> Import -> Image Sequence</code>

Browse to the folder containing the microscopy images and select 'Ok'.

Next, load the ROIs by going to:

<code>File -> Open</code>

Browse to 'RoiSet.zip' and select 'Open'.

Both the image stack and ROIs should now be loaded, so that clicking on an ROI in the ROI manager will display it on the corresponding image.

![Dataset loaded in ImageJ](tutorial_img_1.png)

### Run analysis

If the mtFRC plugin was installed properly, it should appear as a menu item in the 'Plugins' menu.

![Dataset loaded in ImageJ](tutorial_img_2.png)

Selecting this menu item should show the 'Run mtFRC' dialog box.

Here, Pixel Size has been automatically detected from the image metadata and does not need to be set. If it is not detected, it can be set manually.

The Step Size for the dataset is 10 μm, so enter '10' in the Step Size box.

The plugin can provide 3 different types of output:

1. Results table (Always shown)
2. Results plot (Optional)
3. Colormaps (Optional)

Check the checkboxes for the types of output that you want.

![Dataset loaded in ImageJ](tutorial_img_3.png)

When ready, select 'Ok'. The progress bar in the main ImageJ window is updated. Once processing is finished, the outputs are displayed.

![Dataset loaded in ImageJ](tutorial_img_4.png)