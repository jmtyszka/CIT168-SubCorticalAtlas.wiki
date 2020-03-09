Welcome to the CIT168-SubCorticalAtlas wiki!

This repository provides tools and documentation for how to contribute to the anatomical atlas (see companion article on [www.biorxiv.org](https://www.biorxiv.org/content/early/2017/10/30/211201))

The contents of this repository can be categorized into: (1) software tools for atlas development and quality control, and (2) data about labeled subcortical nuclei.

Contribution to this project is very simple. 

1. Fork this project on GitHub.
2. Label the subcortical nuclei of interest.
3. Create a pull request, to have your anatomical labels added to the atlas.

In the following paragraphs, we provide more details on these steps.

## Preparation

### Fork this project

General information for how to fork a project, and what "forking" means, can be found here in the [GitHub User Documentation](https://help.github.com/articles/fork-a-repo/)

### Download the eight validation templates from the OSF project:

* [CIT168_Labeling_Templates.zip](https://osf.io/pz96g/)

### Download the software for labeling anatomical regions:

* We recommend [itk-SNAP](http://www.itksnap.org/)

### Create Folder

Next, create a folder in which you will store your anatomical labels.  This folder should be a subfolder to the Contributions folder in your fork of this repository, so that it will end up in the [Contributions](https://github.com/jmtyszka/CIT168-SubCorticalAtlas/tree/master/Contributions) folder after your fork has been merged with the main branch.


### Add Signature

We ask every contributor to add a file (`id.txt`) to the folder you create in the above step, containing two lines:

> Name: \<Last Name\>, \<First Name\> \[\<Middle Name\>\] 

> ORCID: xxxx-xxxx-xxxx-xxxx


## Anatomical Labeling 

### Atlas Label Keys

Please label your subcortical nucleus of interest according to the following key: [labels.txt](https://github.com/jmtyszka/CIT168-SubCorticalAtlas/blob/master/Contributions/labels.txt).  If no label exists for the nucleus you are interested in, please use a index number that is not already reserved within this file.  You can also contact us, to update the label file for you.

### Region Delineation 

Please refer to the [Region Delineation](Region-Delineation) wiki page for labeling criteria.  You are also welcome to add yours for nuclei for which these have not been included yet.

### Tips for using itk-SNAP

Here is what itk-SNAP will approximately look like while you are labeling:
![Screenshot of itk-SNAP while labeling](https://github.com/jmtyszka/CIT168-SubCorticalAtlas/raw/master/Screenshots/itksnap_labeling_screenshot.png)

* **Display Mode:** We recommend to simultaneously display T1w and T2w anatomical images, because tissue boundaries are more readily identified by taking information from both image contrasts into account. This can be done by loading the T1w image first (`File -> Open Main Image...`), and then adding the T2w image (`File -> Add Another Image...`).  Depending on your settings, you may then have to go to `Tools -> Layer Inspector`, identify the T2w image layer, and select `Display as: Separate Image`.

* **Label Key:** Avoid a headache later, by immediately loading the correct label descriptions from the file [labels.txt](https://github.com/jmtyszka/CIT168-SubCorticalAtlas/blob/master/Contributions/labels.txt)

* **Labeling tools:** You can either simply use the `Paintbrush Mode` for labeling, or the `Polygon Mode`. The polygon mode is very helpful for large nuclei.  In this mode, we recommend selecting `smooth curve`.  If you are in `Paintbrush Mode`, make sure to take advantage of `Brush Styles`, `Brush Sizes`, and `Brush Options`.

## Validation

The [Atlas Kit](https://github.com/jmtyszka/atlaskit) contains the files necessary to perform quality control of your anatomical labels. 

Before you create a pull request, we ask you to first perform a quality control on your anatomical labels.  This is also helpful while you are in the process of labeling nuclei, and want to get an idea of your progress. 

In particular, we recommend creating an [Atlas Report](https://osf.io/u946m/) of inter- and intra-rater reliability, first run the script `atlas.py` and the `atlas_report.py`. 


## Merge

When you are done labeling your subcortical nuclei in each of the validation templates, create a pull request for it to be included in the OSF project.
