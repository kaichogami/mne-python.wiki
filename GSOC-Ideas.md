**Important**: [Expectations for prospective students](http://wiki.python.org/moin/SummerOfCode/Expectations)

MNE-Python is planning to participate in the GSOC 2015 under the  Python Software Foundation (PSF) umbrella. Here is our list of potential projects.

## Improve web access to MEG/EEG data (browsing, visualization towards analysis reports)

Difficulty: Easy

Possible Mentor: [Denis Engemann](https://github.com/dengemann), [Alex Gramfort](https://github.com/agramfort), [Eric Larson](https://github.com/Eric89GXL)

Last season, we developed the [MNE-Report tool](http://martinos.org/mne/stable/mne_report_tutorial.html) with [Mainak Jas](https://github.com/mainakjas). The MNE-Report constitutes a self contained easy to deploy HTML-report which ships with images stored in binary format and includes the requisite javascript to display navigation and other dynamic elements in the absence of any internet connection. It can be created automatically from parsing a data path or from a script.

Goal: Improve data visualization and IO capacities. 

This includes writing an API for producing advanced data visualization based libraries as [d3js](http://d3js.org/), [mpld3](http://mpld3.github.io/), and [bokeh](https://github.com/ContinuumIO/Bokeh https://github.com/rossant/galry). This API should then be used to produce interactive graphs by default, e.g. allow interactive explorations of channels or data segments.

Second, IO capabilities should be improved. For maximum re-use of the images, exporting options to images and PDF or as entire zip directory should be developed and implemented. A FIFF or HDF5 based persistency should be developed that makes it more easy to reload an existing report and edit from an Python API, e.g. add images and sections.

## Improve interactive data exploration and visualization.

Difficulty: Easy

Possible Mentor: [Denis Engemann](https://github.com/dengemann), [Alex Gramfort](https://github.com/agramfort), [Eric Larson](https://github.com/Eric89GXL)

This GSOC project aims to improve interactive data exploration and visualization.

- Improve the existing epochs.plot method to allow interactive bad epochs detection, selection of bad channels etc.
- Add plot types to the existing epochs.plot method e.g. all channels epoch-wise, single channel across epochs, average view, etc.
- Link signal and topographic views i.e. be able to click on topos to pick a channel
- Link TFR topographic to TFR topo views i.e. be able to select time frequency windows in TFR image to see the averaged topo
- Interactive selection of independent components resulting from solution ICA

## Improve multivariate stats and machine learning support

Difficulty: Medium

Possible mentors: [Eric Larson](https://github.com/Eric89GXL), [Alex Gramfort](https://github.com/agramfort)

- plot topos of weights of linear models (http://www.ncbi.nlm.nih.gov/pubmed/24239590)
- integration of statistical control with permutations tests see for example [1]
- multi subject decoding using Riemanian Geometry (winning solution of Kaggle competition [2])
- better API of epochs decoding allowing time slices see WIP PR [3]

[1] http://blogs.discovermagazine.com/neuroskeptic/2015/01/18/machine-learning-exceeding-chance-by-chance
We could contact the authors of the paper mentioned in that article, or the one mentioned in the comments section, to work with us.

[2] https://www.kaggle.com/c/decoding-the-human-brain

[3] https://github.com/mne-tools/mne-python/pull/1629

## Expand real-time capabilities in MNE-Python

Difficulty: Hard

Possible mentors: [Mainak Jas](https://github.com/mainakjas)

This will build upon [work done in GSoC 2013](https://github.com/mne-tools/mne-python/pull/615/files).

- Add real-time support for visualization functions. E.g., real-time updates to [topoplots](http://martinos.org/mne/stable/auto_examples/plot_topo_compare_conditions.html#example-plot-topo-compare-conditions-py)
- optimize code for real-time. See e.g., [this PR](https://github.com/mne-tools/mne-python/pull/1496). This will also have benefits in terms of reducing overall testing time. 
- Filtering in real-time. This will possibly need an `RtRaw` object similar to `RtEpochs`.
- Implement iterators for real-time processing.
- Currently, the real-time support is offered via MNE-CPP, FieldTrip buffer or MockRtClient. Many parts of the code can be refactored to reduce redundancy and the API standardized across these different clients.