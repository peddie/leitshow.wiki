Hardware
========

This is mostly henry's domain.  He built the hardware that goes with the Oasis/Grondel leitshow and also designed the Boss Helmet.  Various ideas that have come up over the years when discussing a dedicated leitshow board:

### Output types

Right now we only support monochrome LED lights.  This actually works great when you buy cheap LED strips on Amazon, because they produce an awful lot of light, and the R/G/B/W/tricolor setup of 5 strips actually gives plenty of variety in a small room like at Grondel.  

#### Individually addressable strips

The easy way to do this is to just move the same signal we'd use for a monochrome strip along them smoothly in time, as a wavefront.  Depending on the physical layout, you might be able to do something more sophisticated.

### Bluetooth stream

Have a master peripheral that does the preprocessing and feature mapping, then distribute the data over bluetooth or some similar quasi-real-time wireless connection to a number of output driver peripherals.  This should make it much easier to set up light shows -- you don't need to run all the wires to a central point, and you can add in new displays or types of display without changing something that's already there.

### Built-in output drivers

We could build in FETs and drivers to allow up to N channels of LED strips or lights without any extra power electronics.  We could also put hardware on to allow a few individually-addressable LED strips without extra power electronics

### Projectors/high-res 2-d displays

At tEp years ago, Dima and I had a lot of success mapping a camera view of the dance floor through an effects pipeline and onto a projector above the dance floor.  People could dance around and watch their trippy ghosts dance along behind them.  An idea that's come up a few times is to use a dedicated computer with fancy GPUs to run the same scheme, but take the bluetooth stream from the leitshow peripheral and use it to modulate the effects pipeline.  Now the trippy effects are linked to the features we've extracted from the music.

You could also simply use the feature stream from the leitshow peripheral to drive abstract visualizations on a projector.  Back in the day, [`fluxus`](http://www.pawfal.org/fluxus/) was aimed at this very thing.