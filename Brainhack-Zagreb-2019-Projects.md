## [List of projects](https://drive.google.com/drive/folders/1ojtoKEHtXLwkeyOClvdzGYpWS81-FkRl?usp=sharing)

* [Mental Fatigue Assessment During Examination Period with P300 Oddball Paradigm](#mental-fatigue-assessment-during-examination-period-with-p300-oddball-paradigm)
* [EEG Signal Analysis in Affective Disorders](#eeg-signal-analysis-in-affective-disorders)
* [PBAS: Predictive Brainwave Analysis system](#predictive-brainwave-analysis-system)
* [CT-CADe: Computer aided brain pathology detection in CT images](#computer-aided-brain-pathology-detection-in-ct-images)
* [BE.DEAD: Brain Edge Detection by Emulating Anthropoid Deduction](#brain-edge-detection-by-emulating-anthropoid-deduction)
* [BenzoSurvey: Increasing the awareness about benzodiazepines usage](#increasing-the-awareness-about-benzodiazepines-usage)

***

### Mental Fatigue Assessment During Examination Period with P300 Oddball Paradigm
**Krešimir Friganović, FER**

Mental fatigue refers to the effects that people experience during and following prolonged periods of cognitive activity that requires work efficiency. In order to evaluate the effects of sleepiness and the mental fatigue we used visual discrimination task to evoke the P300 potential. Subject are recorded two times: immediately after midterm exam and during break period after midterms. The main goal of this project is to analysis continuous EEG data and extract features relevant to sleepiness and mental fatigue, such as individual alpha frequency, frequency band ratios, and spatio-temporal features. In order to evaluate effect of midterm exams on mental fatigue, classification and analysis of selected features is set as main task in this project.

Presentations: [Pitch](https://drive.google.com/open?id=1U3oVn0s0sW8wrjLlMM_l2DASYgV0Zn2r) + [Final](https://drive.google.com/open?id=1Ql2UuBR5iMZ--UCzhjh89qgIf9aa40kI)

***

### EEG Signal Analysis in Affective Disorders
**Ivana Kinder, FER**

The dataset consists of EEGs recorded on patients with two different affective disorders: Bipolar disorder and Major Depressive Disorder. The recordings are of resting state EEGs and last from 15 to 20 minutes. The goal is to extract features of interest that could help in the classification of both disorders from the recordings. Steps to be implemented and investigated are preprocessing, extraction of features and finally classification. Preprocessing steps include filtering, rereferencing, removal of artifacts through rejection of continuous data and rejection of independent components, using algorithms for semiautomated component rejection, such as MARA and ICLabel. Features to be extracted can include features such as spectral power, entropy and asymmetry scores. Finally, machine learning algorithms are to be used to investigate which features are relevant for the classification of these two disorders.

Presentations: [Pitch](https://drive.google.com/file/d/16lz78bRjXiBzTM7PnyFWCpadJPQjpjYa/view?usp=sharing) + [Final](https://drive.google.com/file/d/1MnNtacaNVgAsIT7R5y_0mJtOpUsfPd0S/view?usp=sharing)

***

### Predictive Brainwave Analysis system
**Kristijan Lucijetić, FSB - UniZG**

In recent years there has been a rapid development of digital technology which main goal is harnessing the ability to read human's brain activity. Although those technologies offer great potential, there are some limitations due to the sheer complexity of the human brain. For example, processing and translating acquired signals lead to a lacking and sometimes frustrating experience by users due to the non-linearity of human brain leading to long and less effective training sessions before the actual use of any product. In order to overcome these limitations our team started the development of the Predictive Brainwave Analysis system, or PBA. To demonstrate this technology, a brain computer interface will be created that will allow the user to play a basic arcade game using a commercial 16 channel EEG headset. The aim is to provide a new way of playing one of the most beloved games using only your mind ensuring a new and fun experience to the user, whilst proving the feasibility and potential of the PBA technology.

Presentations: [Pitch](https://drive.google.com/open?id=1lY0pP2fYIdXSvhg6pwtyVTdpl1G7k8cG) + [Final](https://drive.google.com/open?id=1yLocS1ezAj9SZHoonZRi03JsBB34wLmP) + [Demo](https://drive.google.com/file/d/1222YEMy9miJzhY3s958uAkPQ120xJrXU/view)

***

### Computer aided brain pathology detection in CT images
**Vjekoslav Štambuk, MEF**

Our project aims to develop a deep learning pipeline which will take a dataset of brain CT DICOM files, process it into Pytorch-compatible input and train a neural network for the specified task (classification or auto-segmentation). The dataset consists of 30 patient CT scans received from Varian Medical Systems and 493 CT scans from CQ493 open source database. We will be treating the CT scans as 3D inputs, for which we will need to use neural network architectures based on 3D convolutional layers. Such neural networks also take into account patterns across slices of the scan, which, in turn, makes this approach more desirable. We will provide a PoC which will demonstrate how to use the framework to define the network's architecture and define the options for data pre-processing and data augmentation. Our end goal would be achieving a clinically acceptable accuracy in automated differentiation between possibly pathologic and healthy CT scans – reducing the workload put on radiologists and other medical staff.

Presentations: [Pitch](https://drive.google.com/open?id=1HHUd69PL_QixJTL9M2lZcr4-BYvlKhpS) + [Final](https://drive.google.com/open?id=17CfqrSG7_l7yoAKhMcPVPY_yAZKUtI0-)

***

### Brain Edge Detection by Emulating Anthropoid Deduction
**Siniša Škokić, MEF, Tomislav Smolčić, MEF**

Most of the quantitative analysis in neuroscience, especially related to clinical application, still boils down to basic brain volumetry. We measure the extent of the structure or phenomenon under investigation (stroke lesion, tumor, white/grey matter etc.) and put it in various ratios to see how it compares to other subjects. Most often, the comparisons are made to brain hemispheres, nicknamed IPSI (same) and CONTRA (opposite).
Volumetric analysis relies on accurate segmentation, which is a dull and time-consuming task that everyone would love to avoid doing. A lot of programming efforts are directed to developing automatic algorithms for intelligent segmentation. However, in searching for challenging tasks that will make you famous, like stroke lesion detection, the hemispheres are sadly neglected. While neuroscientists are trying to save lives by investigating neurological diseases and disorders, we are trying to save their lives by minimizing the amount of time wasted on segmentation. We are working with high-resolution scans of histological brain sections. The histological dye should in principle label the whole tissue section, but in some cases, a narrow outer band is left unstained, producing a very faint edge. This edge is something a human eye can spot, but standard edge detection algorithms have a lot of trouble detecting.
Our question is: Why do we know that there is a “double edge” in the image, even without any prior experience in analyzing histological scans? Which criteria does our mind select to pick the right parameters for testing and correlating to produce a decision with a high level of confidence? Can we make an algorithm mimic human deduction process without fancy deep/machine learning and other trendy stuff for millennials? Deep introspection vs. data crunching: help us work out the way we (humans) work things out.

Presentations: [Pitch](https://drive.google.com/open?id=1LJIcGGE8dUyOtfKmJCdMe7DNF1Tb0TKq) + [Final](https://drive.google.com/open?id=1EyqjJZMaq1fvPPGHUgqQn0H9KqPN6frM)

***

### Increasing the awareness about benzodiazepines usage
**Robert Likić, MEF, KBC Zagreb**

As part of Brainhack 2019, we decided to tackle a global problem of increased benzodiazepine use, which while also being present in Croatia, is steadily getting out of hand. Benzodiazepines are commonly prescribed medications, especially among the elderly. With an increasing trend of benzodiazepine prescribing in Croatia, consumption of anxiolytics in 2015 and 2016 in the country can almost entirely be ascribed to benzodiazepines. The total number of benzodiazepine prescriptions, as well as the number of patients using them, saw a substantial increase over the previous years. Increased utilization and long-term treatment with benzodiazepines remain a serious challenge for the health care system in Croatia. National prescribing guidelines, improved control of benzodiazepine usage and prescriptions, along with restricted release drug lists, are all potetial ways to control unnecessary expenditure in the country and improve the well-being of patients. With this in mind, we decided to raise awareness about benzodiazepines through a web site that will be used to educate the general population while generating data about their perspectives and knowledge about the use of these drugs. Finally, this site will be used by psychiatrists, pharmacologists, and general practitioners to educate their patients about benzodiazepines and thereby help them in their daily work.

Weibsite URL: [https://benzodiazepini.com/](https://benzodiazepini.com/) 

***

