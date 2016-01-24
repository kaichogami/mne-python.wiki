**Important**: [Expectations for prospective students](http://wiki.python.org/moin/SummerOfCode/Expectations)

MNE-Python is planning to participate in the GSOC 2015 under the  Python Software Foundation (PSF) umbrella. Here is our list of potential projects.

## Improve interoperability with major MEG and EEG software

Difficulty: Medium

Possible Mentor: [Denis Engemann](https://github.com/dengemann), [Alex Gramfort](https://github.com/agramfort), [Mainak Jas](https://github.com/jasmainak)

We recently added an IO for reading [EEGLAB](http://sccn.ucsd.edu/eeglab/) session files. In order to allow uesers
to assemble arbitrary workflows between software packages we would like to do the same for [FieldTrip](http://www.fieldtriptoolbox.org/)
and [BrainStorm](http://neuroimage.usc.edu/brainstorm/).

Goal: Implement a flexible IO for popular software packages.


Here, one challenge is to deal with the flexibility of these software packages. Fieldtrip for example does not
impose a certain format on the data it reads and writes. What can be found in a Fieldtrip file can be very diverse with regard to underlying formats and processing stages.
In other words, a good amount of testing is required to write an IO that supports most use cases and allows users to move certain aspects of their data analysis to MNE and vice versa.
