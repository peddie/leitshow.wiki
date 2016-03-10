The wiki documents in English both the current state of the `leitshow` code and various plans for future development.

Goals
-----

The goal of the leitshow project can be summarized in two words: "synthetic synaesthesia."  We would like to map an input music signal to some visual output in a way that's not obvious but contains correlations and mutual information with the music.  We would like the output to be surprising and interesting but intuitive to human audience/participants.

Constraints
-----------

The long-term goal of the project is a purpose-built board that allows arbitrary (including live) audio input to be connected to a lightshow with a minimum of fuss.  The non-negotiable long-term constraints are:

 1. **Input must be in the form of analog 44.1 kHz stereo or mono audio.**  Anything less universal makes ad-hoc setup too complicated.
 1. **The algorithm must operate in real time.**  Preprocessing of a playlist before the display is needed is too much of a logistical burden in real party or chillout scenarios.
 1. **The algorithm must be efficient enough to run on an embedded processor.**  This could be a microcontroller or e.g. a BeagleBone.  Anything more capable (e.g. a laptop) is too annoying to set up, scale up and power.
 1. **No human-in-the-loop inputs more complex than a single knob with one label at each end of the range are allowed.**  Anything more complicated both cheapens the research problem and requires too much familiarity, attention and/or sobriety of DJs or operators, who should be able to focus on the music without worrying about the display.

Ideally the leitshow will function as a black box, with configuration limited to the specifics of the display hardware.

High-level architecture
-----------------------

The leitshow takes information through three main stages: preprocessing/sampling, feature mapping and light mapping.

### Preprocessing

In this stage, we convert raw audio data into a more digestible form for the feature mapper.  Typically we downsample from 44.1 kHz to reduce the cost of feature-mapping computations (we don't care about 15kHz signals in the audio for display purposes, and we don't have to output new feature signals faster than 100Hz.  In reality, the PC code has a refresh rate of about 22Hz).  In the PC code, this stage is an FFT whose output is divided into some logarithmically-sized bins. The microcontroller code does the same signal processing job, but it uses a biquad filter bank to go directly from high-rate audio data into a binned frequency-domain power spectrum.  This stage allows us to decouple the processing rates of the input audio and the feature mapper.

### Feature mapping

In the current code, this is done by a fairly ad-hoc set of filters that were implemented sort of at random based on what looked cool on a small set of test songs.  This code is roughly the same between the microcontroller and the PC code.  Most of the development work is focused on doing something much smarter with this segment of the pipeline, since it's the dumbest part and the limiting factor in interesting displays.

### Light mapping

This stage takes a set of feature signals and maps them onto raw light outputs.  For example, with unified strips like at the Oasis and Grondel leitshows, there is just one output signal per color channel.  This stage would look different if we ever got some individually-addressable strips -- it's the part of the algorithm that's dependent on the display hardware.

The main signal processing in this stage is a set of simple adaptive filters that normalizes the feature signals over long periods of time (>30s), so that each output displays roughly a target activity (on vs. off) level and a target strength (brightness) level.  These levels are per-channel, and they help achieve goals like "don't let the white channel blast for long periods, because it ruins people's night vision and drowns the other channels" and "give the red channel lots of dynamic range because of where it sits in the room."

This stage can also *upsample* the feature outputs, for example with a first-order hold or a nicer filter, to maintain a smooth visual experience when the feature mapper can't supply new signals as fast as the display hardware refreshes.

Current status
--------------

[PC code](https://github.com/peddie/leitshow/wiki/PC-code)

[Microcontroller (the boss-helmet) code](https://github.com/peddie/leitshow/wiki/Microcontroller-code)

Future work
-----------

[FastICA + filterbank](https://github.com/peddie/leitshow/wiki/FastICA)

[Deep NN](https://github.com/peddie/leitshow/wiki/Deep-NN)

[Biological NN](https://github.com/peddie/leitshow/wiki/Biological-NN)

[Hardware](https://github.com/peddie/leitshow/wiki/Hardware)