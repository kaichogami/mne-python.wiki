**Important**: [Expectations for prospective students](http://wiki.python.org/moin/SummerOfCode/Expectations)

## Support deep structures in source spaces

Possible Mentor: Alex Gramfort

Possible Candidate: ???

Goal: FreeSurfer provides segmentations of deep brain sructures (aseg volume segmentation). The goal of this project would be to have source spaces restricted to these structures and to combine them with surface based source spaces that MNE commonly uses.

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

## GLM + LME analysis for MEG data.

Possible Mentor: Denis Engemann, Alex Gramfort

Possible Candidate: ?

Goal : Implement fMRI style statistical modelling of mixed effects including crossed random effects. 
A GLM(E) for MEG would allow for creating flexible parametric mass-univariate models of observed MEG data.
Besides a standard gaussian link-function, template functions for evoked and induced responses might be incorporated in such a model. On the other hand side, modelling crossed random effects allows to test interaction terms in commonly used so called 'repeated measures'-designs (e.g., randomized block designs). The new functionality, hence, could be used to generate first-level stats and / or to formulate sophisticated contrasts at the group level. For group analyses, it could be passed as stat_fun to our existing clustering permutation test.
Finally, this also might implicate developing better tools for continuous single-trial regression and to complement existing t-tests for factorial designs.

Some projects that would provide building blocks are:
- NiPy, which recently added a mixed effects implementation: http://goo.gl/54Mb2
- Patsy (formula parsing and creation of design matrices): http://patsy.readthedocs.org/en/latest/
- Statsmodels (general resource): http://statsmodels.sourceforge.net/devel/index.html 
- lme4 (R), (general reference): http://cran.r-project.org/web/packages/lme4/index.html
