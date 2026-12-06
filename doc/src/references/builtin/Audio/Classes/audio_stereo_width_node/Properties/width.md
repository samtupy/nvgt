# width
How wide the stereo image is, where 0 is mono and 1 leaves the audio unchanged.

`float audio_stereo_width_node::width;`

## Remarks:
The default is 1. Values between 0 and 1 narrow the stereo image, and values above 1 widen it. A negative width also swaps the left and right channels, so -1 mirrors the audio.

At 0 each channel becomes the average of all the channels. A sound that was only in one channel is then half as loud in each, 6 dB quieter than it was on its own side, while a sound in the center keeps its volume.

When the width is changed the node moves to the new width over a short time, 20 ms for a change of 1, so that switching between stereo and mono doesn't click. Reading the property gives the width it is moving to.

An engine with a single channel has no stereo image, and the node passes its audio through unchanged.
