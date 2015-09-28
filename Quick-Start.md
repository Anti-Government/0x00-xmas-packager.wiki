### Download FFMPEG

You'll need to convert your video to YUV format. Relax, this won't affect quality, it just decompresses it. It's preferred that you use mp4 format. You can choose whatever you like.

$ sudo ffmpeg -i video.mp4 -c:v rawvideo -pix_fmt yuv420p out.yuv  (Ubuntu Terminal)

C:/Whatever> ffmpeg -i video.mp4 -c:v rawvideo -pix_fmt yuv420p out.yuv (Windows User)

You should know your video size beforehand. Also, the number of frames is useful. You can calculate this from the fps of the video by the length. Don't worry if its only approximate, it will be okay.

Run xmas-packager. Make sure everything is in the same directory. See the other pages about which settings you should use.

When it's done, run these lines. Replace 1280x720 with your video size.

$ sudo ffmpeg -video_size 1280x720 -pixel_format yuv420p -i akiyo.yuv  -filter scale=1280:720  -framerate 25 -c:v libx264 -preset veryslow -qp 0 -pix_fmt yuv420p akiyo.mp4

C:/Whatever> ffmpeg -video_size 1280x720 -pixel_format yuv420p -i input.yuv  -filter scale=1280:720  -framerate 25 -c:v libx264 -preset veryslow -qp 0 -pix_fmt yuv420p output.mp4 (Windows User)

### Upload the MP4 file to YouTube.

### To Download

Congrats. Your files are there. Permanently. 

To download, DO NOT USE A YOUTUBE DOWNLOADING PROGRAM. These do not download the video on the server in the original format and end up re-encoding it somehow.

So download an older version of Firefox. Version 33 works. Disable Flash and use the HTML5 viewer. Set the video resolution to the size of the video when you uploaded it. So if you uploaded a 1280x720 sized video, set the resolution to 720p. Now click the lock at the upper left hand corner of the browser.

You'll see some options. Click media. Scroll down until you see "VIDEO". Save this as any filename.mp4.

### Now carry out these commands.

$ sudo ffmpeg -i video.mp4 -c:v rawvideo -pix_fmt yuv420p out.yuv  (Ubuntu Terminal)

C:/Whatever> ffmpeg -i video.mp4 -c:v rawvideo -pix_fmt yuv420p out.yuv (Windows User)

Run xmas-Packager. Recover the file. You'll need the parameters that you used to encode it, but this shouldn't be more than memorizing 3-4 small numbers. For now at least, but we're hoping to have keys automatically generated for each video.

#### Share the video with your friends! If they have the parameters they can download the file.

# FAQ
### I have multiple picture files I want to hide. How do I hide them?

Compress them to a rar. Use the rar when you're stegging the video.

### I have multiple rar files I want to hide. How do I hide them?

Compress these to a rar.

### Do I have to use error correcting codes?

No. It isn't necessary, if your file is not fragile. Certain files, such as uncompressed raster images, DOC files, text files, or PDF files, the file can manage a few bit errors. However see the main page for an illustration of what even a small error can do. This is called the Avalanche effect in computer science. It is recommended that you use these for YouTube.

### How do I embed a file within each frame? (Instead of the entire video)

Choose a file smaller than the frame's embedding capacity. This is specific to the algorithm. If it is smaller than the frame's embedding capacity, xmas-packager will put the file in each frame, instead of the whole video.

### Can I use encryption before stegging the video?

At your own risk. I'm unsure how encryption affects steganalysis detection, but I have a few pessimistic thoughts that I want to investigate.