**Important**: [Expectations for prospective students](http://wiki.python.org/moin/SummerOfCode/Expectations)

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

Possible Mentor: Alex Gramfort, Eric Larson, Denis Engemann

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

For a more general approach see: http://neuralensemble.org/sumatra/