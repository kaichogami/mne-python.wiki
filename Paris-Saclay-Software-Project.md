MNE-Python is participating in the Open Software Initiative of the Center for Data Science (CDS) at Paris-Saclay University

Here is a list of possible projects

## Integrate MNE and OpenMEEG via its python binding

Mentor: A. Gramfort, Telecom ParisTech, http://alexandre.gramfort.net

Goal: OpenMEEG (http://openmeeg.github.io) is a state-of-the art solver for forward modeling in the field of brain imaging with MEG/EEG. It solves numerically partial differential equations (PDE). It is written in C++ with Python bindings written in SWIG (https://github.com/openmeeg/openmeeg). The ambition of the project is to integrate OpenMEEG into MNE offering to MNE the ability to solve more forward problems (cortical mapping, intracranial recordings, etc.). Some software tasks that shall be completed:

- Cleanup Python bindings (remove useless functions, check memory managements, etc.)
- Write example scripts for OpenMEEG that automatically generate web pages as for MNE (http://martinos.org/mne/stable/auto_examples/index.html)
- Understand how MNE encodes info about sensors (location, orientation, integration points etc.) and allow OpenMEEG to be used.
- Help package OpenMEEG for Debian/Ubuntu
- Help manage continuous integration system https://ci.inria.fr/openmeeg/

#### Skills on interest

- experience of Python
- experience with C++
- experience with open source development
- experience with test driven development
- taste for high quality software and interest for writing software for end users.


## Add support for Dipole fitting

Mentor: A. Gramfort, Telecom ParisTech, http://alexandre.gramfort.net

Goal: MNE-Python has now native support for forward modeling. This allows
dipole modeling with pure Python code exploiting the optimize module
in Scipy. The ambition is to port to Python some C code that allows
source localization with single dipoles.

#### Skills on interest

- basic knowledge of optimization (least squares)
- experience of Python
- experience with C
- experience with open source development
- experience with test driven development
- taste for high quality software and interest for writing software for end users.