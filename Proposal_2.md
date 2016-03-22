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

`Scikit-Learn` provides an efficient interface to chain various steps of
preprocessing by using `Pipeline` as well as their parametrization through
grid-search and cross-validation procedures.

However, the Scikit-Learn pipeline is domain general and it is currently
difficult to use it in the context of a M/EEG, where the input data typically
vary in dimensionality.
For example, some analyses are applied in sensor-time space (2-dimensional),
while others are applied in time-frequency-sensor space (3-dimensional) or
even repetition-time-frequency-source space (4 dimensional).

The aim of the project is to create an interface to pipe various signal
transformers following `Scikit-Learn` API.

Deliverable
============

1.  Developing a series of transformers interfacing MNE-Python functions with
`Scikit-Learn` API. 

This includes # XXX JRK: To be completed (roughly, to have an estimate of the work load)
* `Resampler` applies `mne.filter.resample` using a Scikit-Learn API
* `Covariance`
* `TimeFrequency`
* `Inverse`
* `Forward`
* ...

2. Developing a `MnePipeline` class that pipe these transformers, while keeping
track of the dimensionality of the data.

By the end of the project it should thus be possible to do:

    MnePipeline(steps=[Filter(10, 30),  # Filter signal
                       Covariances(method='shrunk'),  # Compute regularized covariance
                       Xdawn(n_components=4),  # denoise in component space
                       TangentSpace(),  #  Riemannian space
                       AdaBoostClassifier(base_estimator=SVC(kernel='rbf'))]  # Machine Learning Classifier
                info=info)` # signal dimensionality


The `MnePipeline` object developed will

* Have an `info` attribute to keep track of dimensions,
  sampling rate, frequency range, sensor / source space etc at each
  pipeline step. The info attribute will update itself after each
  transformer is applied.

* accept transformers that follow Scikit-Learn API: i.e. input 2-D
  `X` target data, and 2-D `y` target values.

* be used in a cross-validation or a grid-search Scikit-Learn procedure.
  i.e. will be able to do:
   ```
   cross_val_score(this_mne_pipeline, X, y, cv=cv)
   ```

3. Accept an additional parameter `info` which keeps track of the 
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

   * `GAT` and `EMS` should work with `cross validation` and `grid-search`
     method of `scikit-learn`. One should be able to successfully execute
     `cross_val_score(GAT, X, y)`. This refactor could become
     challenging as decoding objects are fitted in multivariate way.
     Related issue:https://github.com/mne-tools/mne-python/issues/2188

   * Using `EpochsVectorizer` across various functions in decoding.
     `Scikit-Learn` object requires data to be 2-D. Therefore as an 
     usability improvement, `EpochsVectorizer` should be called
     internally.

   * Make all decoding functions compatible with `Scikit-Learn`. `EMS`
     doesn't follow `Scikit-Learn` API, therefore this would require total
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
to solve related bugs. Begin writing code once the approach has been drawn
out.


#####23 May - 23 June

* Define new transformer classes, which would follow `scikit-learn` standard of
  2-D input and output. These will be based on the already existing `MNE` functions. 

* Must have a `fit` and `transform` method.

* These new transformers will be written in `decoding.transformers.py`. The already
  implemented transformers have to be refactored to follow a consistent input and
  output system.

* Write tests for each transformers.

#####24 June - 24 July

* Create the basic framework of `mne_pipeline`. This should inherit the base class
  of scikit-learn `Pipeline` as most attributes will be the same.

* Will be challenging task as we have to consider different dimensions
  of the transformers.

* Write tests and documentation in parallel while defining various functions. Each
  function defined should be tested in all possible test cases. The already
  implemented transformers compatible with scikit-learn in decoding module should
  work seamlessly with `mne_pipeline`.


#####24 July - 10 August

A buffer period. This in case deadline above area not met on time. This will also
serve as a good period to review project by other community members and hopefully
get it merged. 


#####10 Aug - 23 August

Time to complete the other objectives mentioned above, that is the i/o task,
making GAT and EMS follow scikit-learn API and visualization. This could or
could not be a part of gsoc depending on the remaining time.

___

###Other Commitments  # XXX JRK: This is not sufficiently formal
There will be no other responsibility for me, other than GSoC in the summer. However there is a slight possibility of taking leave, maybe 4-5 days for which I will inform in advance and make up by working more hours.
Also note that my exam will last from 21 April - 4 May, during which I may not be able to work much.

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
