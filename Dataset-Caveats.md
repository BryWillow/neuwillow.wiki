### Dataset File Format Caveats
***
Conveniently they are [BIDS-compliant](https://bids.neuroimaging.io/index.html), and can be validated with a handful of open-source tools for completeness and correctness. Namely, [MNE-BIDS](https://mne.tools/mne-bids/stable/auto_examples/read_bids_datasets.html), is the most popular, and has support within the community. 

Specifically, this means the data should have standardized fields, be properly formatted, and have parsers readily available. For these reasons, I am going to start by using the OpenMRI and OpenfMRI datasets.  

However, there is a major caveat: MNE-BIDS, and all other tools I have found to read BIDS datasets, are written in Python, not C#. 
But, I do believe there is a workaround. 
- The BIDS file format uses the NIFti format for storing images. [Nifti.NET](https://github.com/plwp/Nifti.NET), a reliable C# library, is available to work with the NIFti file format. 
- The remainder of the BIDS file format is written in .json for which C# has a native parsing library.  

The work will be in identifying what the fields in the .json mean, and parsing the .json file into C# objects. The file format is standard, and clearly outlined in the BIDS specification. And we can also make use of many of the existing Python scripts for additional clarification. So, the good news is that we should have all the tools we need to read BIDS files. The bad news is that it will likely take some time to build, and to fit all of the pieces together.

### <u>Citations</u>
***
TODO: Finish citations. <br><br>