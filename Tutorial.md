# mtFRC: Tutorial

## Introduction

mtFRC is a tool to quantify resolution as a function of depth in features of 3D microscopy images. It can also be used for 2D images. For further details, please refer to the paper:

> mtFRC: Depth-dependent resolution quantification of image features in 3D fluorescence microscopy

## Installation

Installation follows the standard process for ImageJ plugins.

First, download the plugin .jar file from [here](https://github.com/virtual-memory/mtFRC/releases/download/v0.2.0/MT_FRC-0.2.0.jar).

Then, simply copy the .jar file into ImageJ's <code>plugins</code> folder. When ImageJ is restarted, the plugin should be available.

For further information, see the [official ImageJ documentation](https://imagej.net/plugins/).

## Example

### Download dataset

For this example, the following files will be used. These can be downloaded from the links below.

1) [Drosophila brain 2p dataset](https://www.dropbox.com/s/lh8zovroys3k3y4/Dataset.zip?dl=0)
  - High-resolution, 2-photon fluorescence microscopy images of a Drosophila brain expressing GFP pan-neuronally (nSyb>GFP).

2) [ROI set](https://www.dropbox.com/s/iiqix9hrqztwmy9/RoiSet.zip?dl=0)
  - These will be used to analyse resolution in the central brain region.

Confocal datasets are also available using 3 different power settings: [Low](https://www.dropbox.com/scl/fi/ov6tiuz8u424g8et4vtpu/cf-lo.zip?rlkey=o2tofr7ax4kzsffjptg9mhd9g&dl=0); [Mid](https://www.dropbox.com/scl/fi/gwqq0dmgzp3msw10d0w01/cf-mid.zip?rlkey=cfy40z0ofiwm589mp1unzcvyz&dl=0); [High](https://www.dropbox.com/scl/fi/ryf5twqsvw3d2socu00ii/cf-hi.zip?rlkey=3ryvx51gpn6v03gv26xto7q1z&dl=0).

### Load data

First, load the image stack. In ImageJ, go to:

<code>File -> Import -> Image Sequence</code>

Browse to the folder containing the microscopy images and select 'Ok'.

Next, load the ROIs by going to:

<code>File -> Open</code>

Browse to 'RoiSet.zip' and select 'Open'.

Both the image stack and ROIs should now be loaded, so that clicking on an ROI in the ROI manager will display it on the corresponding image.

<img width="566" alt="tutorial_img_1" src="https://github.com/virtual-memory/mtFRC/assets/137311605/1e10e2c4-291a-486b-a903-0217678c9264">

### Configure analysis

If the mtFRC plugin was installed properly, it should appear as a menu item in the 'Plugins' menu.

<img width="696" alt="tutorial_img_2" src="https://github.com/virtual-memory/mtFRC/assets/137311605/4e23343b-b680-4152-a50e-a21ee9b31e54">

Selecting this menu item should show the 'Run mtFRC' dialog box.

<img width="762" alt="tutorial_img_3" src="https://github.com/virtual-memory/mtFRC/assets/137311605/ebffd70b-517b-4ce0-9627-1ab8b1d80546">

The plugin provides the following options:

- Analysis Area

The default setting is to use ROIs. However, if you wish to run analysis on the entire image for every image in the stack, select 'Whole Image'. This can be useful, for example, to quickly generate colormaps without needing to first segment images.

- Pixel Size

Here, Pixel Size has been automatically detected from the image metadata and does not need to be set. If it is not detected, it can be set manually.

- Z Step Size

The Step Size for the dataset is 10 μm, so enter '10' in the Step Size box. Z-values are shown in the results table and plot, but otherwise do not affect mtFRC values.

- Tile Size

The default of 128 is recommended. Note that the tile size here is specified relative to the original image. Since the plugin implements 'single image FRC', it internally generates sub-images for analysis with half the dimensions of the original image. This means that the actual tile size used on sub-images will also have half these dimensions (e.g., a tile size of 128x128 on the original image is equivalent to a size of 64x64 on a sub-image).

- Outputs:

The plugin can provide 3 different types of output:

  1. Results table (Always shown)
  2. Results plot (Optional)
  3. Colormaps (Optional)

Check the checkboxes for the types of output that you want.

Colormaps are normalised across a set range of values, which can be changed in the corresponding input boxes here.

### Run analysis

When ready, select 'Ok'. The progress bar in the main ImageJ window is updated. Once processing is finished, the outputs are displayed.

<img width="783" alt="tutorial_img_4_sm" src="https://github.com/virtual-memory/mtFRC/assets/137311605/fbfbcb5d-650a-4e2f-a798-742f0fe6a7d4">

## FAQs

### How good should my resolution be?

The actual resolution of an image is determined by many factors including both the microscope hardware and nature of the sample itself. However, the theoretical 'best' resolution can be estimated using Abbe's diffraction formula:

> d = λ / (2NA)

Where λ is the wavelength of light and NA is the numerical aperture of the lens.

For example, for this 2-photon dataset, d = 920/(2×0.7) = 657 nm.

Comparing actual results to the theoretical best can provide an indication of how much image quality can be improved through optimisation.

### How can I change the lookup table (LUT) for the colormaps?

Colormaps are just grayscale images, so the LUT can be changed according to your preference in the usual way in ImageJ. To select a different LUT, go to:

> Image > Lookup Tables > (Name of LUT)