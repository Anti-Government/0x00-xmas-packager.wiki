This algorithm is called (smiling face) or 8-D because it uses an eight-dimensional vector to embed bits. This isn't important; it won't matter to the end user. The vector is formed from DCT coefficients. The algorithm has low distortion, but lower bitrate than (checkers). The processed video is visually indistinguishable from the original video. Here's the before and after.

![](http://s2.postimg.org/bn50pcgux/smilingface.png)

The luminance channel of the video is used. PSNR is very high, around 47db.

# For YouTube
T = 10, Error Code = 900

T = A thresholding variable that controls the strength of DCT embedding. Past 20 won't anything to fragility and will cause video distortion without increasing robustness. Increase this value to increase robustness but increase distortion.

Error Code = A repetition code that corrects errors. Reduces bitrate. For YouTube, use 900. This uses the r(900, 1) code.

# Payload

1. Payload: (For 720p video) 180KB per second

2. YouTube's Payload: (For 720p video) 200 bytes per second