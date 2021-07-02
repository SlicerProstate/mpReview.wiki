# TOC

* [Prerequisites](#prerequisites)
* [Usage](#usage)
* [Sample data](#sample-data)
* [Troubleshooting](#troubleshooting)

# Prerequisites

You will need to install 3D Slicer and mpReview extension to annotate data, and to visualize the datasets already annotated. If you have a new dataset you want to annotate, you will first need to preprocess it. For that step you will need to complete the prerequisites related to preprocessing. 

## Install Slicer and extension

This extension is known to work with revision 28560 of Slicer on macOS. Here are direct download links of that revision for each OS:

**if clicking the links below does not work, please copy and paste directly the URL into your browser**

* macOS: [http://download.slicer.org/download?os=macosx&stability=any&revision=28560](http://download.slicer.org/download?os=macosx&stability=any&revision=28560)
* Linux: [http://download.slicer.org/download?os=linux&stability=any&revision=28560](http://download.slicer.org/download?os=linux&stability=any&revision=28560)
* Windows: [http://download.slicer.org/download?os=win&stability=any&revision=28560](http://download.slicer.org/download?os=win&stability=any&revision=28560)

Once Slicer is installed, open the Extension Manager (see below), search for mpReview, and install the extension. When prompted, agree to installation of all dependencies! Note that once installation of the extension is completed, you will need to restart Slicer. 

<img src="https://user-images.githubusercontent.com/313942/123288458-981f9680-d4dd-11eb-9222-8d4d6ed19208.png" alt="drawing" width="400"/>
<br />

<img src="https://github.com/DoraSzasz/public_images/blob/main/extension_mpReview.png" alt="mpReview extension" width="400"/>

![Install the SlicerDevelopmentToolbox dependency](https://github.com/DoraSzasz/public_images/blob/main/dependency_mpReview.png)

Once you installed the extension and restarted Slicer, you can find the mpReview extension by clicking on the magnifying glass and typing the name of the extension, as shown below.

<img src="https://user-images.githubusercontent.com/313942/123290907-a2429480-d4df-11eb-8818-b677ccd15981.png" alt="drawing" width="400"/>

## Install preprocessing prerequisites

Download the binaries for [dcm2niix](https://github.com/rordenlab/dcm2niix) for your platform, and make sure the `dcm2niix` is in your `$PATH`.

Install [dicomsort]( https://github.com/pieper/dicomsort) - this is a python package that allows sorting DICOM files into folder structure based on the values of attributes. You will also need [pydicom](https://github.com/pydicom/pydicom).

Install additional python libraries used by mpReview and the preprocessing script. Since preprocessing is run using Slicer python, you will need to do it in the Slicer python interactor, which you can open by clicking the button shown below.

<img src="https://user-images.githubusercontent.com/313942/123292527-1f223e00-d4e1-11eb-9a65-e284fdea2481.png" alt="drawing" width="400"/>

To install additional packages, use the following command in the python interactor, and install `nibabel`, `tqdm`, and `argparse`, :
```python
>>> slicer.util.pip_install('nibabel')
>>> slicer.util.pip_install('tqdm')
>>> slicer.util.pip_install('argparse')
```

# Usage

## Preprocessing

Step 1: Sort your DICOM files into folders using `dicomsort` with the following arguments. `INPUT_DICOM_DIR` should point to the folder with the DICOM data you want to annotate, and `mpReview_DATA_DIR` is the location of the output directory that will be used by mpReview.

```bash
$ dicomsort.py -k <INPUT_DICOM_DIR> <mpReview_DATA_DIR>/%PatientID_%StudyDate/RESOURCES/%SeriesNumber/DICOM/%SOPInstanceUID.dcm
```

Step 2: Run [mpReviewPreprocessor2.py](https://github.com/SlicerProstate/mpReview/blob/master/mpReviewUtils/mpReviewPreprocessor2.py) script. This will prepare volumes in NIfTI format for the DICOM series to be annotated. Note that you will need to run this script using Slicer python (this is needed to prepare 4D volumes into a format suitable by Slicer) as shown below. `Slicer` is the location of 3D Slicer executable you installed in prerequisites.

```bash
$ Slicer --no-main-window --python-script mpReviewPreprocessor2.py -i <mpReview_DATA_DIR>
```

You can examine the content of the `mpReview_DATA_DIR` to get familiar with how data is organized, if you are curious.

Assuming this step completed correctly, you are ready to open and annotate the data in mpReview!

## Using mpReview

When you open mpReview for the first time, it will ask you for couple of questions. The most important one is your preferred user ID - this will be used for naming annotations that you create when they are saved!

Before using the module, you will need to select the directory with the data, by clicking the button shown below. You should select this to point to `mpReview_DATA_DIR` you prepared in the earlier steps.

<img src="https://user-images.githubusercontent.com/313942/123297273-6e6a6d80-d4e5-11eb-9f9b-bb0201949a79.png" alt="drawing" width="400"/>

If preprocessing completed correctly, you should be able to see the list of studies contained in that folder. Note: studies will be named as <PatientID>_<StudyDate>.

Select the study you want to contour in the list of studies Once a study is selected, you should see the list of all DICOM series in the study (red arrow below). You need to check only those series that are needed for you to do the contouring.

<img src="https://user-images.githubusercontent.com/313942/123298408-77a80a00-d4e6-11eb-828a-6cd71d9013b0.png" alt="drawing" width="400"/>

Once all series of interest have been selected, click Segmentation tab (green arrow in the screenshot above). Select the series you want to annotate using the selector shown by red arrow below.

<img src="https://user-images.githubusercontent.com/313942/123298527-94444200-d4e6-11eb-8b2b-f80316ca5f80.png" alt="drawing" width="400"/>

Click “Add structure” button and select the structure you want to annotate (IMPORTANT: make sure you pick the correct structure, and make sure you pick it consistently for all studies you annotate!)

<img src="https://user-images.githubusercontent.com/313942/123298677-bf2e9600-d4e6-11eb-89cc-543ed3d8d272.png" alt="drawing" width="400"/>

Use the tools pointed by red arrows to contour/erase the area. You can also use the undo/redo buttons.

<img src="https://user-images.githubusercontent.com/313942/123298834-e71df980-d4e6-11eb-91a9-bb1440a0f488.png" alt="drawing" width="400"/>

When done with contouring, go to the Completion tab, and click “Save”. After clicking Save you should get a confirmation of save completed. After that you can go back to the study selection to pick another study. You can ignore other warnings about saving data if you did save. 

# Sample data

Sample dataset consisting of the unprocessed DICOM files, and files after applying preprocessing steps are can be downloaded here: https://github.com/SlicerProstate/mpReview/releases/tag/sample-data. 

Sample dataset from U.Chicago is here: https://drive.google.com/drive/folders/1EXn7zOGBT4wtm1ztnSu60AoOzuwM0tO8

# Troubleshooting

If the module is not responding, if you have progress dialog that does not change, please [submit the issue](https://github.com/SlicerProstate/mpReview/issues/new/choose). Include the errors printed out in red that you see in the python interactor (as displayed below), and also in the Slicer error log (menu "Help > Report a bug").

<img src="https://user-images.githubusercontent.com/313942/123292527-1f223e00-d4e1-11eb-9a65-e284fdea2481.png" alt="drawing" width="400"/>