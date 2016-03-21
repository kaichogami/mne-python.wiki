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
sources, and can be particularly challenging to analyze.

Machine learning (ML) algorithms recently proved to be extremely efficient at
decoding these high-dimensional signals - that is: at inferring the neural
and cognitive mechanisms and dynamics underlying the M/EEG recordings.

The aim of the present project is to interface the signal processing functions
already implemented in the [MNE-Python](http://martinos.org/mne/stable/) MEG analysis library with the 
[Scikit-Learn](http://scikit-learn.org/) ML library. Specifically, we will implement a series of 
transformers and a dedicated Pipeline with the same Application Program 
Interface as Scikit-Learn.

Project Details
===============

Scikit-learn provides a nice interface to chain various steps of preprocessing
by using `pipeline`. This also makes easier to perform grid-search and cross-
validation over parameters and data. The aim of the project is to create an
interface, to pipe various transformers following scikit-learn API. Consequently
various transformers of MNE has to be developed so that they would be compatible
with the above functionality. At the end of the project it should be be possible
to create a `Pipeline` object using:

    mne_pipeline(steps = [Filter(10, 30), Covariances(method='shrunk'),
                 Xdawn(n_components=4), TangentSpace(),
                 SVM(kernal='linear')], info=info)`.


As apparent from above example, a new class, similar to scikit-learn Pipeline
is to be created.

1. Should contain an `info` attribute to keep track of dimension,
   sampling rate during the pipeline steps, as all transformers do not
   work with the same dimension data, and some transformers might
   resample the data which could be needed in the next step. The info
   attribute must update itself after each transformer is applied.

2. All transformers should follow scikit-learn API of accepting 2-D
   `X`, target data and `y` target values. Therefore all transformers must
   be updated accordingly. `EpochsVectorizer` will be quite useful here.

3. One of the advantages of using Pipeline of scikit learn is to perform
   grid search over parameters of all estimators at once. The data could
   also be cross-validated to avoid overfitting. However currently `GAT`
   handles `CV` internally while scikit-learn encourages using `CV` by
   calling a function externally. Therefore it should be possible to
   perform `CV` and `grid-search` externally.
   ```
   cross_val_score(mne_pipeline_object, X, y, cv=cv)
   ```


Unlike scikit-learn, there is an additional parameter `info` which also makes
it more readable. 
Other than the above proposed API, which might require a lot of thinking and
time, there are other objectives which could be included for gsoc or left for
later.

1. Implementation of a systemetic i/o for decoding objects. Currently
   there is no uniform mechanism to store the classifiers and the
   predicted values. `pickle` provides a nice way to store python
   objects, although is extremely slow for `time-gen` module and an API
   change would make it tough to unpickle.
   Related issue:https://github.com/mne-tools/mne-python/issues/2189

2. Enhance decoding objects to follow sklearn API. There are several sub-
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

3. Visulization of different decoding classes also needs work. This will
   involve writing various plot functions. Aside from decoding, `viz` also
   requires work in general and also writing its documentation.


Timeline
========

Since, the above proposed API will require a lot of thinking, discussion, the
estimated time to complete cannot be predicted well. The timeline will be used
as a reference for the ideal time limit which may or may not be possible.

#####23 April - 22 May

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

Make sure various transformers across mne is following scikit-learn API. New
transformers have to be added in `mne.decoding.transformers` using the exsisitng
functions in MNE.

#####9 July - 16 July

Write tests, docs for the updated, new transformers and make sure mne_pipeline
is working correctly.

#####17 July - 31 July

This is incase there is any delay in the prevoius objective and this time
can be used for filling the gaps. If work is completed as expected, next
tasks could be carried out.

#####1 Aug - 23 August

Time to complete the other objectives mentioned above, that is the i/o task,
making GAT and EMS follow scikit-learn API and visualization. This could or
could not be a part of gsoc depending on the remaining time.

___

###Other Commitments
I have no plans in summer except GSoC and therefore dedicate my whole time. My exams will last upto May 4th, therefore in the bonding period I'll be less available. I might have to take a leave of 3-5 days in between(not entirely sure) and I'll inform it before.
I have only applied for this organisation.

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
