This page describes what minidepth is and what functuionalities and expectations the Minidepth Dataset-Class has.

# Minidepth

Is a subsample of the Megadepth Dataset. We created it by sample 50 Images from each scene. It consists of 9426 color Images.

# Dataset class

- autodownload dataset if not already present
- loads images
- loads precomputed features if needed

## Usage

In order to use the minidepth dataset the paths to images and features must be correctly specified.
- Images: use DATA_PATH (defined in settings.py) by default and look for folder "minidepth" in there
- Features: a full custom path can be provided. Its EXPECTED THAT FOLDER/FILE STURCTURE IS EQUAL THAN THE ONE OF IMAGES (scene/img_name.hdf5, one h5file per gt per image)
    1. superpoint groundtruth
    2. DeepLSD groundtruth

 