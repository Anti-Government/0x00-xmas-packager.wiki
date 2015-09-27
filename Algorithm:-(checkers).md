The algorithm is called checkers because of the characteristic checkerboard pattern it creates on embedded video.

![](http://s18.postimg.org/vvuaxlhuh/checkers.png)

This pattern is caused because the alternating pixel values are increased in order to embed the bits. This is formed from the square alternating sgn matrix of block size b.

Of course for robustness, one can use a stronger error correcting code; however, increasing block_size achieves the same effect.

When asked for T and G, some sample values which work are T = 64 and G = 32. T = 64 and G = 48 work.

### For Youtube
T = 64, G = 48, Block_Size = 2, Error Code = 50  

T = The amount of pixels to threshold. Lower this to threshold more pixels, and cause more robustness.
G = The amount by which to brighten thresholdred pixels. Raise this to add robustness.
Block_Size = If this is 2, then that means 2x2 pixel blocks will be coded as "checkerboards". Lower this to raise bitrate.
Error Code= 50 is good. Raise this to raise robustness, but lower bitrate.

# Payload

Payload (Block size 2) 720KB per second.

YouTube Payload (Using above settings) 14.4KB per second.