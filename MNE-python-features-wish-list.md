- sLORETA (we have it in mne-matlab [1] , we just need to port it to python)
- noise covariance automatic regularization using sklearn.covariance.ledoit_wolf
- (time-frequency) beamformers (vector + scalar)
- coherence/coherency computation in sensor and source space (with the slepian tapers present in nitime)
- network / connectivity analysis e.g. using freesurfer parcellation labels

[1] https://github.com/mne-tools/mne-matlab/commit/a7328324e5f56bbf4caa7582db4aa2fe4c5697e9