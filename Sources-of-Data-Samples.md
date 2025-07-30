### Overview of NeuWillow and Generalized Epilepsy
***
NeuWillow will be studying a subset of [Generalized Epilepsy](https://en.wikipedia.org/wiki/Generalized_epilepsy). Specifically:
- [Absence Seizures](https://en.wikipedia.org/wiki/Absence_seizure)
- [Tonic-Clonic Seizures](https://en.wikipedia.org/wiki/Generalized_tonic–clonic_seizure)  

It's important to remember that Generalized Seizures can potentially impact all parts of the brain simultaneously.

The primary modalities of testing and diagnosing these types of seizures are the [Electroencephalography](https://en.wikipedia.org/wiki/Electroencephalography) (EEG) and [Magnetic resonance imaging](https://en.wikipedia.org/wiki/Magnetic_resonance_imaging) (MRI). Note that there are many categories of each of these modalities, which will be described in depth at a later date.

[OpenNeuro](https://openneuro.org) has the largest number of datasets for a variety of modalities, including the EEG and MRI. Hence, I will be starting by using datasets from this source.

### Overview of NeuWillow and Dementia
***
NeuWillow will be studying

### Overview of NeuWillow and Comorbidities
***
NeuWillow will be studying

### EEG/MRI Datasets and Generalized Epilepsy
***
Below are some reliable sources that provide EEG and MRI datasets for Generalized Epilepsy:  
- [OpenNeuro](https://openneuro.org)
- [NIMH Data Archive](https://nda.nih.gov)
- [ScienceDirece](https://www.sciencedirect.com/science/article/pii/S2352340922008526)
- [Nature](https://www.nature.com/articles/s41597-019-0104-8)

### fMRI Datasets and Comorbidities
***
Below are some reliable sources that provide fMRI datasets for comorbidities, often associated with Generalized Epilepsy:
- [OpenfMRI](https://openfmri.org)
- [NIH](https://pubmed.ncbi.nlm.nih.gov/37612327/)
- [BrainLife.io](https://brainlife.io/datasets)
- [Nature](https://www.nature.com/articles/s41597-023-02325-6)

### Major Dataset File Format Caveats
***
Conveniently they are [BIDS-compliant](https://bids.neuroimaging.io/index.html), and can be validated with a handful of open-source tools for completeness and correctness. Namely, [MNE-BIDS](https://mne.tools/mne-bids/stable/auto_examples/read_bids_datasets.html), is the most popular, and has support within the community. 

Specifically, this means the data should have standardized fields, be properly formatted, and have parsers readily available. For these reasons, I am going to start by using the OpenMRI and OpenfMRI datasets.  

However, there is a major caveat: MNE-BIDS, and all other tools I have found to read BIDS datasets, are written in Python, not C#. 
But, I do believe there is a workaround. 
- The BIDS file format uses the NIFti format for storing images. [Nifti.NET](https://github.com/plwp/Nifti.NET), a reliable C# library, is available to work with the NIFti file format. 
- The remainder of the BIDS file format is written in .json for which C# has a native parsing library.  
The work would be in identifying the what the fields in the .json mean, and parsing the .json file into C# objects.

The file format is standard, and clearly outlined in the BIDS specification. And we can also make use of many of the existing Python scripts for additional clarification. So, the good news is that we should have all the tools we need to read BIDS files. The bad news is that it will likely take some time to build, and fit all of the pieces together.