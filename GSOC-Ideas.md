**Important**: [Expectations for prospective students](http://wiki.python.org/moin/SummerOfCode/Expectations)

MNE-Python is planning to participate in the GSOC 2015 under the  Python Software Foundation (PSF) umbrella. Here is our list of potential projects.

# Improve web access to MEG data (browsing, visualization towards analysis reports)

Possible Mentor: [Denis Engemann](https://github.com/dengemann), [Alex Gramfort](https://github.com/agramfort), [Eric Larson](https://github.com/Eric89GXL)

Last season, we developed the [MNE-Report tool](http://martinos.org/mne/stable/mne_report_tutorial.html) with [Mainak Jas](https://github.com/mainakjas). The MNE-Report constitutes a self contained easy to deploy HTML-report which ships with images stored in binary format and includes the requisite javascript to display navigation and other dynamic elements in the absence of any internet connection. It can be created automatically from parsing a data path or from a script.

Goal: Improve data visualization and IO capacities. 

This includes writing an API for producing advanced data visualization based libraries as [d3js](http://d3js.org/), [mpld3](http://mpld3.github.io/), and [bokeh](https://github.com/ContinuumIO/Bokeh https://github.com/rossant/galry). This API should then be used to produce interactive graphs by default, e.g. allow interactive explorations of channels or data segments.

Second, IO capabilities should be improved. For maximum re-use of the images, exporting options to images and PDF or as entire zip directory should be developped and implemented. A FIFF or HDF5 based persistency should be developped that makes it more easy to reload an existing report and edit from an Python API, e.g. add images and sections.

# Improve interactive data exploration from the command line.

Possible Mentor: [Denis Engemann](https://github.com/dengemann), [Alex Gramfort](https://github.com/agramfort), [Eric Larson](https://github.com/Eric89GXL)

This gsoc project targets data browsing capacities in the command line context. The goal would be to entirely replace the exisiting epochs.plot method by a flexible browsing tool that can used to

- select channels, time segments for averaging
- define artifacts
- flexibly toggle between browsing and viewing options, e.g. all channels epoch-wise, single channel across epochs, average view
- link signal and topographic views
- explore independent components resulting from solution ICA

# Get the stats right for machine learning

Possible mentor: [Eric Larson](https://github.com/Eric89GXL)

It can be difficult to get stats right for machine learning techniques, it would be nice if we could do it:

http://blogs.discovermagazine.com/neuroskeptic/2015/01/18/machine-learning-exceeding-chance-by-chance

We could contact the authors of the paper mentioned in that article, or the one mentioned in the comments section, to work with us.