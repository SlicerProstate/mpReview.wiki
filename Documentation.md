# TOC

- [Prerequisites](#prerequisites)
  * [Install 3DSlicer and the mpReview extension](#install-3dslicer-and-the-mpreview-extension)
  * [Optional - if using Google Cloud Platform](#optional---if-using-google-cloud-platform)
- [Usage](#usage)
  * [Using mpReview with a local DICOM database](#using-mpreview-with-a-local-dicom-database)
  * [Using mpReview with Google Cloud Platform](#using-mpreview-with-google-cloud-platform)
  * [Using mpReview with any remote server](#using-mpreview-with-any-remote-server)
- [Sample data](#sample-data)
- [Troubleshooting](#troubleshooting)


# Prerequisites

You will need to install 3D Slicer and the mpReview extension to annotate data, and to visualize the datasets already annotated.

## Install 3DSlicer and the mpReview extension

Once 3DSlicer is installed, open the Extension Manager (see below), search for mpReview, and install the extension. When prompted, agree to installation of all dependencies! Note that once installation of the extension is completed, you will need to restart Slicer. 

<img src="https://user-images.githubusercontent.com/313942/123288458-981f9680-d4dd-11eb-9222-8d4d6ed19208.png" alt="drawing" width="400"/>
<br />

<img src="https://github.com/DoraSzasz/public_images/blob/main/extension_mpReview.png" alt="mpReview extension" width="400"/>

![Install the SlicerDevelopmentToolbox dependency](https://github.com/DoraSzasz/public_images/blob/main/dependency_mpReview.png)

Once you installed the extension and restarted Slicer, you can find the mpReview extension by clicking on the magnifying glass and typing the name of the extension, as shown below.

<img src="https://user-images.githubusercontent.com/313942/123290907-a2429480-d4df-11eb-8818-b677ccd15981.png" alt="drawing" width="400"/>

## Optional - if using Google Cloud Platform

If using the remote server with Google Cloud Platform option, you will need to do the following:
1. Have a Google account
2. Install [Google SDK](https://cloud.google.com/sdk/docs/install) on your local machine 
3. Authenticate with `gcloud auth login`

Additionally, do the following depending on your OS: 
* Windows: 3DSlicer will automatically find the `gcloud` path
* Linux and MacOS: Activate the environment where Google SDK is installed Start 3DSlicer from command line in the same terminal. 

# Usage

## Using mpReview with a local DICOM database

### Upload data to the local DICOM database 

1. Download the sample dataset from here and unzip it: https://github.com/SlicerProstate/mpReview/releases/download/sample-data/prostate_repeatability.zip

2. Import this data into the 3DSlicer local DICOM database. Click on `Add DICOM Data` and then `Import DICOM files`. Select the data from the above prostate_repeatability directory. Your local DICOM database should then look like this: 
<img width="1628" alt="4 data_in_local_dicomdatabase" src="https://github.com/deepakri201/mpReview/assets/59979551/6efad00a-5b8e-4452-a94f-8953cf333ba8">

### Using mpReview 

Watch the video below to use mpReview, or alternatively, follow the steps below: 

https://github.com/deepakri201/mpReview/assets/59979551/bbfd0b16-9d79-4585-8e4b-5818594a44f0

1. Once you are done importing the data, open the `mpReview extension`. 

<img width="1630" alt="5 select_mpreview" src="https://github.com/deepakri201/mpReview/assets/59979551/6943b395-de10-4c66-97ef-67f5bab8c029">

2. In the `Database Selection` tab, select the `Use local database` 
<img width="1920" alt="6 select_local_database" src="https://github.com/deepakri201/mpReview/assets/59979551/348d4431-475b-4c88-b09b-f350c65ea87a">

3. In the `Study Selection` tab, select the first study in the list. You should be able to see all the studies that were imported into your local DICOM database. They are named as `<PatientID>_<StudyDate>`. 

<img width="1920" alt="7 select_study" src="https://github.com/deepakri201/mpReview/assets/59979551/e9b39046-b764-4249-ac8c-30e4fc1776d4">

4. After you click on the study, you will see a list of series. Keep the three series that are checked, these are the ones that will be loaded and a layout set automatically. The ones that are in gray are unable to be selected for viewing, and are usually DICOM Structured Reports, or DICOM Segmentation objects. These segmentation objects will be automatically loaded later, therefore they cannot be selected now. 

<img width="1920" alt="8 select_series" src="https://github.com/deepakri201/mpReview/assets/59979551/33087483-550d-40b6-b9a4-925e422bb5df">

5. Now in the `Seg Editor` tab, select the series that you want as the reference. This will be the series that you actually annotate. It will also be set as the background for the other series automatically in the layout. 

<img width="1920" alt="9 select_seg_editor_and_reference" src="https://github.com/deepakri201/mpReview/assets/59979551/167ee582-2ef4-490b-bf84-b6b4f08c8044">

6. After selecting the reference, the layout should automatically update, and look like this: 
<img width="1920" alt="10 layout_of_series" src="https://github.com/deepakri201/mpReview/assets/59979551/1f0939f6-7e3d-489a-b8f5-acf9dc7d7ddd">

7. You are now ready to segment! Add a segment to the four you already see by clicking `Add`. Then double click on the green square next to the Segment name to open up the Terminology. Choose the correct terminology. Now use the Segment Editor tools to draw a segment! 
<img width="1920" alt="11 add_segment" src="https://github.com/deepakri201/mpReview/assets/59979551/6b3d640f-89fd-4dbe-a0af-74d7bf8f5889">

8. Lastly, go to the `You're done` tab and click on `Save` to save the segmentation to the local DICOM database. 
<img width="1920" alt="12 save_segmentation" src="https://github.com/deepakri201/mpReview/assets/59979551/c4d4a775-1659-456d-956f-217a10aad9dc">

## Using mpReview with Google Cloud Platform 

### Upload data to a DICOM datastore in GCP 

Open this [Google Colaboratory notebook](https://colab.research.google.com/drive/1HpdPEPGkpw1CLyAhiB5-UWwxWXZM8wJO?usp=drive_link) to use Google Cloud Platform. The notebook will tell you how to: 
* create a project id
* query for data for two patients from the QIN-PROSTATE-REPEATABILITY collection
* save a manifest of where the files are stored
* download files to a bucket 
* create a dataset and a DICOM datastore 
* and save your data to annotate in the DICOM datastore 

### Using mpReview 

The steps for annotation and saving are similar to the local Slicer DICOM database use case. Here we go over specifically how to select the DICOM datastore created above. 

Watch the video below to use mpReview with a GCP DICOM datastore, or alternatively, follow the steps below: 

https://github.com/deepakri201/mpReview/assets/59979551/53d59909-e0a2-454e-ac6f-9df44de585ef

1. Once your data is in a DICOM datastore, open the `mpReview extension`. 

<img width="1630" alt="5 select_mpreview" src="https://github.com/deepakri201/mpReview/assets/59979551/6943b395-de10-4c66-97ef-67f5bab8c029">

2. In the `Database Selection` tab, select the `Use GCP remote server`. Then use the dropdown menus to select your project, dataset and DICOM datastore. You can also type in each of the boxes and the names will be completed. Depending on how many projects/datasets/dicom stores you have, it could take a few seconds to populate each of the lists. The GCP server url will be automatically populated. Then click the `OK` button.

<img width="1920" alt="1 remote_gcp_database_selection" src="https://github.com/deepakri201/mpReview/assets/59979551/8e87f0bb-8cc1-48b5-b16d-2c55620079b9">

3. Follow steps 3 onwards from the local database configuration. 

## Using mpReview with any remote server 

### Upload data to a DICOM datastore 

Make sure that your DICOM data is in a DICOM datastore, and that you have the url to this server. 

### Using mpReview 

1. Once your data is in a DICOM datastore, open the `mpReview extension`. 

<img width="1630" alt="5 select_mpreview" src="https://github.com/deepakri201/mpReview/assets/59979551/6943b395-de10-4c66-97ef-67f5bab8c029">

2. In the `Database Selection` tab, select the `Use other remote server`. Then paste in your url into the `Other server URL` box. Then click the `OK` button. 

<img width="1920" alt="1 remote_other_database_selection" src="https://github.com/deepakri201/mpReview/assets/59979551/0b944eed-4711-467f-ad36-49c21251eafc">

# Sample data

The sample dataset consisting of two patients from the QIN-PROSTATE-REPEATABILITY collection can be downloaded from here.: https://github.com/SlicerProstate/mpReview/releases/tag/sample-data. 

Sample dataset from U.Chicago is here: https://drive.google.com/drive/folders/1EXn7zOGBT4wtm1ztnSu60AoOzuwM0tO8

# Troubleshooting

If the module is not responding, if you have progress dialog that does not change, please [submit the issue](https://github.com/SlicerProstate/mpReview/issues/new/choose). Include the errors printed out in red that you see in the python interactor (as displayed below), and also in the Slicer error log (menu "Help > Report a bug").

<img src="https://user-images.githubusercontent.com/313942/123292527-1f223e00-d4e1-11eb-9a65-e284fdea2481.png" alt="drawing" width="400"/>
