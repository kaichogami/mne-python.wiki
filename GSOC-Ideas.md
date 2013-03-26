**Important**: [Expectations for prospective students](http://wiki.python.org/moin/SummerOfCode/Expectations)

## Implement (time-frequency) beamformers (vector + scalar)

Possible Mentor: Alex Gramfort, Denis Engemann, Eric Larson, Martin Luessi

Possible Candidate: ???

Goal: MNE-python implement time domain beamformers (LCMV). The goal is to extend the beamformer module to support frequency domain implementations

References

- http://www.pnas.org/content/98/2/694.full.pdf
- http://www.ncbi.nlm.nih.gov/pmc/articles/PMC2426929/

## Real time MEG

Possible Mentor: Alex Gramfort, Martin Luessi, Christopher Dinh, Lauri Parkkonen

Possible Candidate: Mainak Jas (Aalto University, Helsinki)

Goal : The objective of this project is to setup a real-time Magnetoencephalography (rtMEG) processing pipeline able to do standard preprocessing up to supervised learning (classification) using the scikit-learn project (http://scikit-learn.org).

References
* http://prezi.com/p8vsx2glmaab/meg-real-time-acquisition-processing/
* http://www.hindawi.com/journals/cin/2011/327953/cta/

## Support deep structures in source spaces

Possible Mentor: Alex Gramfort

Possible Candidate: ???

Goal: FreeSurfer provides segmentations of deep brain sructures (aseg volume segmentation). The goal of this project would be to have source spaces restricted to these structures and to combine them with surface based source spaces that MNE commonly uses.

## GLM style analysis

Possible Mentor: Denis Engemann, Alex Gramfort

Possible Candidate: Tal Linzen (NYU)

Goal : Implement fMRI style statistical modelling of random / mixed effects / 2 factors repeated measures ANOVA. Some projects that would provide building blocks are (NiPy, Statsmodels, Patsy).

Better tools for continuous single-trial regression, to complement existing t-tests for factorial designs.

Potentially: interface with lme4 in R for full mixed-effects models with crossed random effects.

## Forward model in Python

Possible Mentor: Alex Gramfort, Eric Larson

Possible Candidate: ???

Goal : MNE-python does not provide yet routines for forward modeling. The ambition of this project is to port/bind to Python existing C code for forward modeling (Allow setup source space and compute gain matrix).

## Web based visualization

Possible Mentor: Alex Gramfort, Eric Larson

Goal: With all the demos of python web based viz (Flask with d3.js, IPython notebook hooks, galry, etc.)
it could be doable to have convenient viz tools runnning in a browser for easy remote access.

See :

- https://github.com/ContinuumIO/Bokeh
- https://github.com/rossant/galry
- http://graphics.cs.brown.edu/research/sciviz/newbraininteraction/
- https://github.com/vegardlarsen/MRI-viewer

## Implement quality checks with web reports

Possible Mentor: Alex Gramfort, Denis Engemann

Possible Candidate: ???

Goal: The ambition is to have simple tools to review the quality of a data analysis and report the output as web pages. Something like mne_report.py --subject sample --raw sample_audvis_raw.fif --bem ... --ave sample_audvis-ave.fif
Among other steps the report would include artifact rejection quality using SSP or ICA, checking assumptions for ERF analysis, sensitivity maps, etc. 
See https://github.com/neurospin/pypreprocess/tree/master/reporting for inspiration.