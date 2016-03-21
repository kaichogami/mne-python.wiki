###Sub organisation
MNE-Python

###Student Info

* Name: Asish Panda
* Alternate name: kaichogami
* Email: asishrocks95@gmail.com
* Telephone: +91-9556502516
* Time Zone: +5:30 GMT
* GSoC Blog: https://asishpanda.wordpress.com/

###Code Sample
* plot_image method in epochs: [#2993](https://github.com/mne-tools/mne-python/pull/2993)
* pass string in scorer parameter: [#2973](https://github.com/mne-tools/mne-python/pull/2973)
* added default values of epochs parameter: [#2921](https://github.com/mne-tools/mne-python/pull/2921)

##Title
MNE-Python: Implementation of series of Transformers and Pipeline 

Decoding Brain Activity using Machine Learning of Time-Resolved Neuroimaging
============================================================================
Magneto- and Electro-Encephalography (M/EEG) are neuroimaging techniques
that can non-invasively record human brain activity typically using 
~ 100-300 simultaneous sensors sampled at 1kHz. Because these sensors are
positioned outside subjects' head, they capture a complex mixture of neural
sources, and can therefore be particularly challenging to analyze.

Machine learning (ML) algorithms recently proved to be extremely efficient at
decoding these high-dimensional signals - that is: at inferring the neural
and cognitive mechanisms and dynamics underlying the M/EEG recordings.

The aim of the present project is to interface the signal processing functions
already implemented in the [MNE-Python](http://martinos.org/mne/stable/) MEG analysis library with the 
[Scikit-Learn](http://scikit-learn.org/) ML library. Specifically, we will implement a series of 
transformers and a dedicated Pipeline with the same Application Program 
Interface (API) as Scikit-Learn.

Project Details
===============

Scikit-Learn provides an efficient interface to chain various steps of
preprocessing by using `Pipeline` as well as their parametrization through
grid-search and cross-validation procedures.

However, the Scikit-Learn pipeline is domain general and it is currently
difficult to use it in the context of a M/EEG, where the input data typically
vary in dimensionality.
For example, some analyses are applied in sensor-time space (2-dimensional),
while others are applied in time-frequency-sensor space (3-dimensional) or
even repetition-time-frequency-source space (4 dimensional).

The aim of the project is to create an interface to pipe various signal
transformers following Scikit-Learn API.

Deliverables
============

1.  Developing a series of transformers interfacing MNE-Python functions with
Scikit-Learn API. 

This includes # XXX JRK: To be completed (roughly, to have an estimate of the work load)
1.1 `Resampler` applies `mne.filter.resample` using a Scikit-Learn API
1.2 `Covariance`
1.3 `TimeFrequency`
1.4 `Inverse`
1.5 `Forward`
...

2. Developing a `MnePipeline` class that pipe these transformers, while keeping
track of the dimensionality of the data.

By the end of the project it should thus be possible to do:

    MnePipeline(steps=[Filter(10, 30),  # Filter signal
                       Covariances(method='shrunk'),  # Compute regularized covariance
                       Xdawn(n_components=4),  # denoise in component space
                       TangentSpace(),  #  Riemannian space
                       AdaBoostClassifier(base_estimator=SVC(kernel='rbf'))]  # Machine Learning Classifier
                info=info)` # signal dimensionality


The `MnePipeline` object that will be developed should:

2.1. contain an `info` attribute to keep track of dimensions,
   sampling rate, frequency range, sensor / source space etc at each
   pipeline step. The info attribute must update itself after each
   transformer is applied.

2.2. accept transformers that follow Scikit-Learn API: i.e. input a 2-D
   `X` target data, and a 2-D `y` target values.

2.3. be used in a cross-validation or a grid-search Scikit-Learn procedure.
   i.e. be able to do:
   ```
   cross_val_score(this_mne_pipeline, X, y, cv=cv)
   ```

2.4. Accept an additional parameter `info` which keeps track of the 
dimensionality of the data, and allow each transformer to meaningfully
process the data.
 
Optional deliverables if the primary objective is completed earlier than expected
=================================================================================
1. Implementation of a systematic input/output (i/o) for decoding objects. Currently
   there is no uniform mechanism to store the classifiers and the  predicted values. 
   Furthermore, `pickle` provides a nice way to store python objects, but is extremely
   slow and unreliable for forward compatibility:
   Related issue:https://github.com/mne-tools/mne-python/issues/2189

2. Refactor decoding objects to follow Scikit-Learn API. There are several sub-
   tasks that needs to be taken care of

   * GAT and EMS should work with `cross validation` and `grid-search`
     method of scikit-learn. One should be able to successfuly execute
     `cross_val_score(GAT, X, y)`. This refactor could become
     challenging as decoding objects are fitted in multivariate way.
     Related issue:https://github.com/mne-tools/mne-python/issues/2188

   * Using `EpochsVectorizer` across various functions in decoding.
     Scikit-learn object requires data to be 2-D. Therefore as an 
     usabilty improvement, `EpochsVectorizer` should be called
     internally.

   * Make all decoding functions compatible with scikit-learn. `EMS`
     doesn't follow sklearn API, therefore this would require total
     refactoring. This falls in line with the first goal.

3. Visualization of different decoding classes also needs work. This will
   involve writing various plot functions. Aside from decoding, `viz` also
   requires work in general and also writing its documentation.


Timeline
========

The present timeline will be used as a reference for the ideal time limit
which may or may not be possible.

#####23 April - 22 May  XXX JRK: This preliminary period is too long.

Read documentation of mne and scikit-learn. Study about related topics of eeg
and machine learning algorithms. Make future goals clear, update or change
schedule after discussing various strategies with mentor. Also a good time
to solve related bugs.

#####23 May - 13 June

Create the basic framework of mne_pipeline. This should inherit the base class
of scikit-learn `Pipeline` class as most attributes should mostly be the same.
This will be challenging task as we have to consider various scenarios.

#####14 June - 24 June

Write basic documentation, tests and make sure the class is covering all test
cases, for example, updating info if data is resampled.

#####24 June - 8 July

Make sure various transformers across MNE is following Scikit-Learn API. New
transformers have to be added in `mne.decoding.transformers` using the exsisting
functions in MNE.

#####9 July - 16 July XXX JRK: Tests should always be written along the way

Write tests, docs for the updated, new transformers and make sure mne_pipeline
is working correctly.

#####17 July - 31 July

In case there is any delay in the previous objective and this time
can be used for filling the gaps. If work is completed as expected, next
tasks could be carried out.

#####1 Aug - 23 August  # XXX JRK: This last time period is too long since it is not a primary objective

Time to complete the other objectives mentioned above, that is the i/o task,
making GAT and EMS follow scikit-learn API and visualization. This could or
could not be a part of gsoc depending on the remaining time.

___

###Other Commitments  # XXX JRK: This is not sufficiently formal
I have no plans in summer except GSoC and therefore dedicate my whole time. My exams will last up to May 4th, therefore in the bonding period I'll be less available. I might have to take a leave of 3-5 days in between (not entirely sure) and I'll inform it before.
I have only applied for this organization.

###Extra information

######University Info
* Name: International Institute of Information Technology, Bhubaneswar 
* Major: Electronics and Telecommunication
* Year: Third year
* Expected Graduation: 2017
* Degree: B.Tech

######Other contact info
* Other email: b213010@iiit-bh.ac.in
* Homepage: http://kaichogami.github.io/
* Twitter: https://twitter.com/kaichogami
