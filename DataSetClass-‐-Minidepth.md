This page describes what minidepth is and what functuionalities and expectations the Minidepth Dataset-Class has.

# Minidepth

Is a subsample of the Megadepth Dataset. We created it by sample 50 Images from each scene. It consists of 9426 color Images.
There is a training and validation split of the Dataset. Each split has its own separate scenes. 

## Dataset class

- autodownload dataset if not already present
- loads images
- loads precomputed features if needed

## Usage

In order to use the minidepth dataset the paths to images and features must be correctly specified.
- Images: use DATA_PATH (defined in settings.py) by default and look for folder "minidepth" in there
- Scene-Lists: Expects the files "minidepth_train_scenes.txt" and "minidepth_val_scenes.txt" in DATA_PATH (when downloaded the dataset copy them over from the repo)
- Features: a full custom path can be provided. Its EXPECTED THAT FOLDER/FILE STURCTURE IS EQUAL THAN THE ONE OF IMAGES (scene/img_name.hdf5, one h5file per gt per image)
    1. superpoint groundtruth
    2. DeepLSD groundtruth

### Initialisation

When the Dataset is first created via glue-factory util get_dataset() or directly, the class only has the functionality to autodowenload. Then one can use the mydataset.get_dataset(SPLIT) to retrieve the functional Dataset class from which data can be laoded. As split one can specify
- "val": loads images from 17 validatation scenes
- "train": loads images from 150 trains cenes

## Dataloader

The dataset class is designed to be used inside a Dataloader.

 