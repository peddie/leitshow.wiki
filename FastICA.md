FastICA
=======

The idea here is to take some sort of simple statistical routine and use it to generate features from a frequency-domain signal vector.  PCA, ICA and friends are all candidates.

Approach
--------

The idea is to keep a slow-moving estimate of the components of the input signal, and at each timestep, generate features by taking the inner product of ICA breakdown of this timestep's frequency vector with the slow-moving version.  The intuitive notion is that feature outputs will see more activity when they are more "typical" of the primary features of the song at the moment and less activity when they do something atypical or orthogonal.  Later stages in the feature mapper can ensure that surprises in the music still lead to appropriate unexpected but synaesthetic visual outputs.