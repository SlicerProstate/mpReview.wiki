# Prerequisites

You will need to install 3D Slicer and mpReview extension to annotate data, and to visualize the datasets already annotated. If you have a new dataset you want to annotate, you will first need to preprocess it. For that step you will need to complete the prerequisites related to preprocessing. 

## Install Slicer and extension

This extension is known to work with revision 28560 of Slicer on macOS. Here are direct download links of that revision for each OS:
* macOS: http://download.slicer.org/download?os=macosx&stability=any&revision=28560
* Linux: http://download.slicer.org/download?os=linux&stability=any&revision=28560
* Windows: http://download.slicer.org/download?os=windows&stability=any&revision=28560

Once Slicer is installed, open the Extension Manager (see below), search for mpReview, and install the extension. When prompted, agree to installation of all dependencies! Note that once installation of the extension is completed, you will need to restart Slicer. 

<img src="https://user-images.githubusercontent.com/313942/123288458-981f9680-d4dd-11eb-9222-8d4d6ed19208.png" alt="drawing" width="400"/>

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

Step 1: Sort your DICOM files into folders using `dicomsort` with the following arguments. `INPUT_DICOM_DIR` should point to the folder with the DICOM data you want to annotate, and `OUTPUT_DIR` is the location of the output directory that will be used by mpReview.

```bash
$ dicomsort.py -k <INPUT_DICOM_DIR> <OUTPUT_DIR>/%PatientID_%StudyDate/RESOURCES/%SeriesNumber/DICOM/%SOPInstanceUID.dcm
```