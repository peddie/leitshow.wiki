Deep NN
=======

Deep convolutional neural networks seem to be good at basically everything related to signal processing nowadays, so this should be a worthwhile approach to creating a generic feature mapping layer.  

This is at an early stage of development, but we're planning to take the Udacity Tensorflow course around April 2016 to learn whether our initial ideas below are feasible and get to the point where we can implement them.  Please add references and ideas!

The problem
-----------

Unlike with a lot of deep NN problems in the literature, we don't have access to large volumes of data against which to do supervised learning.  Furthermore, we have no (nor do we necessarily want to make a) precise definition of what the output of the feature mapper should be for a given musical input.  This suggests that we will need to do some unsupervised learning, possibly using some kind of autoencoder to build up an initial set of layers for mapping spectrum signals onto music features.

Literature
----------

Because we need to do causal processing of features, an RNN seems like the right approach.  There are examples in the literature of RNNs and autoencoders:

 - [DEEP RECURRENT DE-NOISING AUTO-ENCODER AND BLIND DE-REVERBERATION FOR REVERBERATED SPEECH RECOGNITION](http://www.mirlab.org/conference_papers/International_Conference/ICASSP%202014/papers/p4656-weninger.pdf)
 - [RECURRENT NEURAL NETWORK FEATURE ENHANCEMENT: THE 2nd CHIME CHALLENGE](https://web.stanford.edu/~awni/papers/drdae_chime2013_final.pdf)
 - [Discriminative Recurrent Sparse Auto-Encoders](http://yann.lecun.com/exdb/publis/pdf/rolfe-lecun-iclr-13.pdf) (by Jason Rolfe!)
 - [VARIATIONAL RECURRENT AUTO-ENCODERS](http://arxiv.org/pdf/1412.6581v6.pdf)
 - [Pre-training of Recurrent Neural Networks via Linear Autoencoders](http://papers.nips.cc/paper/5271-pre-training-of-recurrent-neural-networks-via-linear-autoencoders.pdf)

Likewise for the case of LSTMs and autoencoders:

 - [Non-Linear Prediction with LSTM Recurrent Neural Networks for Acoustic Novelty Detection](https://www.researchgate.net/profile/Stefano_Squartini/publication/280244420_Non-Linear_Prediction_with_LSTM_Recurrent_Neural_Networks_for_Acoustic_Novelty_Detection/links/55af46da08ae98e661a6fefa.pdf)
 - [Unsupervised Extraction of Video Highlights Via Robust Recurrent Auto-encoders](http://www.cv-foundation.org/openaccess/content_iccv_2015/papers/Yang_Unsupervised_Extraction_of_ICCV_2015_paper.pdf)
 - [A Hierarchical Neural Autoencoder for Paragraphs and Documents](http://arxiv.org/pdf/1506.01057.pdf)

MIDI
----

Piotr found a huge database of 130k MIDI files [linked from reddit](https://www.reddit.com/r/WeAreTheMusicMakers/comments/3ajwe4/the_largest_midi_collection_on_the_internet/).  There are a lot of things we could do with MIDI.  

### Supervised MIDI training

Obviously we could train a subset of the feature mapper to pick out notes from songs, using the MIDI files as training data.

### Unsupervised example generation

There are many parameters that control synthesis of audio signals from MIDI (e.g. what instrument actually plays each part, how it sounds, how precisely it matches the MIDI notes).  By randomly varying these parameters, we may be able to generate huge volumes of audio data for unsupervised training.

Supervised training on an objective function
--------------------------------------------

While there's not necessarily a clear desired output for the overall feature mapping layer given an audio input signal, we may be able to specify some statistical properties that we do or don't want the output vector to exhibit.  Some examples: penalize statistical dependence or correlation between components of the output vector; reward similarity between the power spectrum of the input and the output; penalize high-bandwidth output signals (the musical features we expect humans to detect don't often vary faster than a few Hz at most).  This may let us do a form of supervised learning without a database of training examples.

Hybrids
-------

We may be able to train sub-parts of this feature map separately.  For example, we may want to train a stage that we know for sure should match notes in the MIDI file, but feed its output into a later stage that is trained by objective function (possibly alongside some other signals).  This lets us focus on one problem at a time and possibly improve overall performance just by getting more MIDI databases.