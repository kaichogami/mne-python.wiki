**Important**: [Expectations for prospective students](http://wiki.python.org/moin/SummerOfCode/Expectations)

MNE-Python is participating in GSOC 2014 under the  Python Software Foundation (PSF) umbrella. [Application Instructions](https://wiki.python.org/moin/SummerOfCode/2014).

## Support deep structures in source spaces

Possible Mentor: Alex Gramfort, Martin Luessi

Possible Candidate: ???

Goal: FreeSurfer provides segmentations of deep brain structures (aseg volume segmentation). The goal of this project would be to have source spaces restricted to these structures and to combine them with surface based source spaces that MNE commonly uses.

## Dipole fitting

Possible Mentor: Alex Gramfort, Eric Larson

Possible Candidate: ???

Goal: MNE-Python has now native support for forward modeling. This allows
dipole modeling with pure Python code exploiting the optimize module
in Scipy. A multiresolution approach should be investigated to speedup
computation and initialize the solver.

## Web access to MEG data (browsing, visualization towards analysis reports)

Possible Mentor: Denis Engemann, Alex Gramfort, Eric Larson

Goal: Have a server side that gives you a web access to remote MEG data allowing
basic visualization (see images in gallery of MNE-Python examples). It would
serve as the basics of automated HTML reports of MEG/EEG data processing.

A first step should be to look what's already available for file exploration and viz.
See all the demos of python web based viz (Flask with d3.js, IPython notebook hooks, galry, etc.).

Some relevant links :

- https://github.com/ContinuumIO/Bokeh
- https://github.com/rossant/galry
- http://graphics.cs.brown.edu/research/sciviz/newbraininteraction/
- https://github.com/vegardlarsen/MRI-viewer
- http://jakevdp.github.io (recent blog posts)
- https://github.com/neurospin/pypreprocess/tree/master/reporting
- https://github.com/xtk

For a more general approach see: http://neuralensemble.org/sumatra/

## Refactor sensor space time-frequency analysis (support multitaper etc.) and source time course (STC) related API

Possible Mentor: Alex Gramfort, Eric Larson, Martin Luessi, Denis Engemann

Goal: Sensor space time-frequency analysis from Epochs is currently hard
for new users. The goal would be to provide high levels functions to compute
TFR from Epochs and a nice interactive visualization tool to select a fraction
of the TF plane, make topos, maybe change baseline mode etc. The function
should support multitapers. Code should be compared to fieldtrip matlab code
that is the reference implementation.

Moreover, currently, STC data are written to and read from designated `.stc` files. Having a `.fif` file representation would allow for a more flexible API. This would involve persistency support for multiple conditions, time-frequency source estimates and free orientation source estimates.

https://github.com/mne-tools/mne-python/issues/1073

https://github.com/mne-tools/mne-python/issues/1101#issuecomment-33475696

