# mtFRC: Tutorial

## Introduction

mtFRC is a tool to quantify resolution as a function of depth in features of 3D microscopy images. It can also be used for 2D images. For further details, please refer to the paper:

> mtFRC: Depth-dependent resolution quantification of image features in 3D fluorescence microscopy

## Installation

Installation follows the standard process for ImageJ plugins.

First, download the plugin .jar file from [here](https://github.com/virtual-memory/mtFRC/releases/download/v0.1.0/MT_FRC-0.1.0.jar).

Then, simply copy the .jar file into ImageJ's <code>plugins</code> folder. When ImageJ is restarted, the plugin should be available.

For further information, see the [official ImageJ documentation](https://imagej.net/plugins/).

## Example

### Download dataset

For this example, the following files will be used. These can be downloaded from the links below.

1) [Drosophila brain dataset](https://www.dropbox.com/s/lh8zovroys3k3y4/Dataset.zip?dl=0)
  - High-resolution, 2-photon fluoresscence microscopy images of a Drosophila brain expressing GFP pan-neuronally (nSyb>GFP).

2) [ROI set](https://www.dropbox.com/s/iiqix9hrqztwmy9/RoiSet.zip?dl=0)
  - These will be used to analyse resolution in the central brain region.

### Load data

First, load the image stack. In ImageJ, go to:

<code>File -> Import -> Image Sequence</code>

Browse to the folder containing the microscopy images and select 'Ok'.

Next, load the ROIs by going to:

<code>File -> Open</code>

Browse to 'RoiSet.zip' and select 'Open'.

Both the image stack and ROIs should now be loaded, so that clicking on an ROI in the ROI manager will display it on the corresponding image.

<img width="566" alt="tutorial_img_1" src="https://github.com/virtual-memory/mtFRC/assets/137311605/1e10e2c4-291a-486b-a903-0217678c9264">

### Run analysis

If the mtFRC plugin was installed properly, it should appear as a menu item in the 'Plugins' menu.

<img width="696" alt="tutorial_img_2" src="https://github.com/virtual-memory/mtFRC/assets/137311605/4e23343b-b680-4152-a50e-a21ee9b31e54">

Selecting this menu item should show the 'Run mtFRC' dialog box.

Here, Pixel Size has been automatically detected from the image metadata and does not need to be set. If it is not detected, it can be set manually.

The Step Size for the dataset is 10 μm, so enter '10' in the Step Size box.

The plugin can provide 3 different types of output:

1. Results table (Always shown)
2. Results plot (Optional)
3. Colormaps (Optional)

Check the checkboxes for the types of output that you want.

<img width="412" alt="tutorial_img_3" src="https://github.com/virtual-memory/mtFRC/assets/137311605/68a25ab5-8ea2-4da9-bf8a-78b9b710d928">

When ready, select 'Ok'. The progress bar in the main ImageJ window is updated. Once processing is finished, the outputs are displayed.

<img width="1359" alt="tutorial_img_4" src="https://github.com/virtual-memory/mtFRC/assets/137311605/5376adcb-cc42-4f70-b075-2881a28bdb30">