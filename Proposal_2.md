#GSoC Proposal

###Sub organisation

**MNE-Python**


#####Student info
- Name: Asish Panda
- Alternate name: kaichogami
- Email: asishrocks95@gmail.com
- Telephone: +91-9556502516
- Time Zone: +5:30 GMT
- GSoC Blog: https://asishpanda.wordpress.com/


#####Code sample
- plot_image method in epochs: #2993 [1]
- pass string in scorer parameter: #2973 [2]
- added default values of epochs parameter: #2921 [3]

##Title

**MNE-Python: Implementation of a signal processing pipeline to chain signal processing and machine-learning estimators.**

##Introduction

Magneto- and Electro-Encephalography (M/EEG) are neuroimaging techniques
that non-invasively record human brain activity typically using
~ 100-300 simultaneous sensors sampled at 1kHz. Because these sensors are
positioned outside subjects' head, they capture a complex mixture of neural
sources, and can therefore be particularly challenging to analyze.

Machine learning algorithms recently proved to be extremely efficient at
decoding these high-dimensional signals - that is: at inferring the neural
and cognitive mechanisms and dynamics underlying the M/EEG recordings.

The aim of the present project is to interface the signal processing functions
already implemented in the MNE-Python[4] MEG analysis library with the
scikit-learn[5] machine-learning library. Specifically, we will implement a series of
transformers and a dedicated pipeline with the same Application Program
Interface (API) as scikit-learn.

----------

##Significance
- Currently, there is no open-source library to interface signal processing and machine-learning algorithms. Typically, many users, including Kaggle competition winners[6], manually combine MNE-Python and scikit-learn packages.
- M/EEG signals constitute a typical example of complex multidimensional signals with a high temporal resolution. However, many other signals, for example produced with RADAR[7] or electromyograph[8], are often used with similar signal processing and machine-learning techniques.

Implementing a robust tool to pipe signal processing transformers and machine learning estimators will thus directly benefit a large community.

----------

##Project Details

Scikit-learn provides an efficient interface to chain multiple steps of
preprocessing by using `Pipeline`. `Pipeline` notably allows grid-search and cross-validation procedures to parameterize and validate machine learning estimators.

However, the scikit-learn pipeline is domain general and constrain the data to be 2-dimensional (samples x features).

Consequently, it is currently difficult to use scikit-learn in the context of a M/EEG, where the input data typically vary in dimensionality. For example, M/EEG signals can be analyzed in:

- sensor-time space (2-dimensional),
- time-frequency-sensor space (3-dimensional),
- or even repetition-time-frequency-source space (4 dimensional).

The aim of the project is to create an interface to pipe multiple signal
transformers following scikit-learn API, while keeping track of the dimensionality of the signal.

----------

##Deliverable

1. Adding a `as_2D()`  method to get the data of MNE-Python objects as a 2D matrix of `n_samples * n_features`  compatible with scikit-learn. This includes:
```
    raw.as_2d()
    epochs.as_2d()
    psd.as_2d()
    cov.as_2d()
    
    # where the name of the method has to be agreed upon.
```

For simplicity, these objects will just have to inherit from a common `VectorizerMixin` class.

2. Developing a series of transformers interfacing MNE-Python functions with scikit-learn API. This includes

    - `Resampler` 
    - `Covarianc``eTransformer` 
    - `TimeFrequenc``yTransformer` 
    - `Invers``eTransformer` 
    - `Forwar``dTransformer` 

Where `Resampler` , `CovarianceTransformer`  etc are based on `mne.filter.resample`,  `mne.covariance` etc functions from the MNE-Python package and comply to the scikit-learn API.

3. Developing a `MnePipeline` class that pipe these transformers, while keeping track of the dimensions of the data. By the end of the project it should thus be possible to do:
```
    MnePipeline(steps=[Filter(10, 30),  # Filter signal
                       # Compute regularized covariance
                       Covariances(method="shrunk"),
                       # denoise in component space
                       Xdawn(n_components=4),
                       # Riemannian space  
                       TangentSpace(),  
                       # Machine Learning Classifier
                       AdaBoostClassifier(base_estimator=
                                          SVC(kernel="rbf"))]
                info=info)` # signal dimensionality
```
    The `MnePipeline` object will

    - have an `info` attribute to keep track of dimensions, sampling rate, frequency range, sensor / source space etc at each pipeline step. The `info` attribute will update itself after each transformer is applied.
    - accept transformers that follow scikit-learn API: i.e. input 2-D `X` target data, and 2-D `y` target values.
    - be used in a cross-validation or a grid-search scikit-learn procedure. i.e. will be able to do:
         `cross_val_score(this_mne_pipeline, X, y, cv=cv)` 

4. Accept an additional parameter `info` which keeps track of the dimensionality of the data, and allow each transformer to meaningfully process the data.

----------

## Optional Deliverable

These secondary objectives will only be considered once the primary goals listed above are met.

1. Refactor decoding objects to follow scikit-learn API. 

    - `EMS` , `Xdawn`  and `CSP`  can be re-factored by using the `MnePipeline` internally. The API and the examples of these functions should remain identical.
    - `GAT` and `EMS` should work with `cross validation` and `grid-search` method of `scikit``-``learn`. One should be able to successfully execute `cross_val_score(GAT, X, y)`. This refactor could become challenging as decoding objects are fitted in multivariate way. Related issue: #2188[9]
    - Make all decoding functions compatible with scikit-learn. `EMS` doesn't follow `scikit-learn` API, therefore this would require total refactoring. This falls in line with the first goal.

2. Implementation of a systematic input/output (i/o) for decoding objects. Currently there is no uniform mechanism to store the classifiers and the predicted values.

----------

##Time-line
#####23 May - 30 May 

Change the API of the current transformers to accept 2-D `X` and `y`. The transformers include:

    PSDTransformer 
    FilterTransformer

The transformer `EpochsVectorizer` has to be deprecated in favor of a new method `as_2D`.

#####31 May - 7 June

The above change will deprecate functions using the above transformers. Therefore this calls for a deprecation PR and changing all the code using those functions.

#####8 June - 15 June

Write the basic framework of `Mne``Pipeline` class (whether a function or class is a matter of discussion). This should handle something as basic as:

    pipeline = MnePipeline(SVC())
    pipeline.fit(X=epochs.as_2D(), y=y)

the data in `epochs` is 3-dimensional and will thus be converted by `as_2D()` to comply to the scikit-learn API. 

#####16 June - 30 June      

Make change in `MneP``ipeline` to support the existing transformers. This should be accompanied with tests. In the end, it should be possible to do something like:
```
      pipeline = MnePipeline(info, steps=(PSDEstimator(), SVC())) 
      pipeline.fit(epochs.as_2D()) 
      pipeline.score(epochs.as_2D()) 
```

#####1 July - 8 July

Write a tutorial and/or example involving the refactored transformers and `MnePipeline` for performances testing and serve as an example for users to use.

8 July - 15 July

The `FeatureUnion` class from scikit-learn concatenates the output of several transformers. As M/EEG analyses can make use of multiple different transformers, we will check that `FeatureUnion`  is compatible with `MnePipeline` . Else a new function or pipeline class module will be defined. It should therefore be possible to do:

        `FeatureUnion(mne_pipeline_1, mne_pipeline_2)` 

#####16 July - 23 July

Change the existing decoding function to make them based on the new functions created. Also write examples showcasing the combined power of `MneP``ipeline` and `FeatureUnion`.

##### 23 July - 30 July

A buffer period in case there is a delay in any above objective. This time will also be used to cover more test cases and adding documentations.

##### 31 July - 7 August

If everything above works well above, begin working on writing new transformers listed in the deliverable.

These new transformers will be included in `mne.decoding.transformers.py`. Since these transformers will created from the already existing MNE-Python functions, the latter will be updated to internally use them. 

8 August - 15 August

Ensure that new transformers are compatible with `MneP``ipeline`. This will be followed by examples and tests.


----------
##Extra information

#####University Info

- Name: International Institute of Information Technology, Bhubaneswar
- Major: Electronics and Telecommunication
- Year: Third year
- Expected Graduation: 2017
- Degree: B.Tech

##### Other contact info

- Other email: b213010@iiit-bh.ac.in
- Homepage: http://kaichogami.github.io/
- Twitter: https://twitter.com/kaichogami


----------
##References

[1] https://github.com/mne-tools/mne-python/pull/2993

[2] https://github.com/mne-tools/mne-python/pull/2973

[3] https://github.com/mne-tools/mne-python/pull/2921

[4] http://martinos.org/mne/stable/

[5] http://scikit-learn.org/

[6] https://www.kaggle.com/alexandrebarachant

[7] https://www.google.com/atap/project-soli/

[8] http://www.mdpi.com/1424-8220/15/1/394

[9] https://github.com/mne-tools/mne-python/issues/2188


