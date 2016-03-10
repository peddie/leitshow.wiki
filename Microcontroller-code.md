Microcontroller code
====================

This branch was written in a weekend for Chris B.'s Burning Man helmet ("The Boss Helmet").  The helmet is a compact, portable clone of the Grondel leitshow, but it uses a microphone for live music input and has very short LED strips.

There's not much to see besides examining the [`embedded`](https://github.com/peddie/leitshow/tree/embedded) branch in the repo.

This version is closer to the form factor we'd like to target in the long term: analog audio in, from a mic, a phone or fancy equipment, a black-box embedded audio processor and some display hardware.  The main technical idea in this branch is using a filter bank to go directly to a spectrum breakdown -- this is much cheaper than trying to run a fast FFT on a microcontroller.