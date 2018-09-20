System Performance

The system has a bit of trouble when it comes to false negatives and false detections, depending on how the values are set for noise cleaning, and how crowded the scene is.

Possible Improvements

Our tracking code is admittedly very rudimentary. For one, it relies on overlapping detections between frames to create tracks, making it not ideal for videos with low frame rates, or tracking very fast moving objects. These issues can be resolved by implementing an algorithm that can project where an object may appear next, but even that is limited to situations where objects are moving in a straight, predictable manner.

There are also issues with our detection in the first place. Much of our noise filtering is based on interpreting any small objects that appear in a frame after its been transformed into a binary mask as noise. This makes our code less versatile, as it can't be applied as easily to footage taken of cars from far away without being modified. Ideally, we would implement a "smarter" way of noise filtering that can distinguish between random noise and real objects worth detecting.

Additionally, there was difficulty compromising the lack of compatibility between Matlab and the Raspberry Pi. Multiple methods of circumventing this were attempted, though unfortunately none succeeded within the assignment time frame. First, Octave was used to run the Matlab code on the Pi, but the Matlab libraries used did not have an Octave counterpart. At the time of this assignment's submission, the Pi is programmed to run a script upon startup that records a .h264 data stream at 1 frame per second, converts the stream to a .mp4 file, and stores the file in the Octave working directory to be processed via the Matlab algorithm. Another attempt was to convert the Matlab script into several functions to be implemented as User-Defined function blocks on Simulink, which would then be connected to Simulink's PiCamera module. In the converting process, the Simulink file would not execute and therefore was not deployed to the Pi.

Explain Algorithm

Our code makes use of the Matlab Computer Vision Library. Sample code using functions from this library demonstrated a reasonable level of accuracy and would concisely handle preliminary car detection. We first used the vision.ForegroundDetector function, which takes a video frame by frame and determines the foreground from the background of an image. It creates a binary mask of the video frames which we can then use with the vision.BlobAnalysis function. This function interprets the binary image and outputs information pertaining to each individual object in the frame, including the coordinates of the box it can draw around each object, which we'll call the bounding box.

Before the binary masks can go to vision.BlobAnalysis, however, they need to be cleaned of noise. We accomplish this by using the imopen function, a part of Matlab's Image Processing Toolbox, which processes the image by morpholgical opening. We then use the bwareaopen function, part of the same toolbox, which simply removes objects from binary images below a specified size.

Once a frame with detections has been run through vision.BlobAnalysis, we store the bounding box coordinates, and, if these are the first detections of the video, we consider them candidates for active tracking, and store those in a structure. We then start a loop comparing new detections with the last detections that have been stored in active tracks. If their bounding boxes overlap by over 50%, we interpret that to mean that these new detections belong to the car from that particular active track. We also have a counter set up so that if no new detections are associated with a track for over 20 frames, the track is no longer considered active, or onscreen, and those tracks are removed from the active tracks structure and placed in a structure of car candidates instead. If a track has over 42 bounding box detections in it, it is considered to have actually tracked a car, and the counter tallying legitimate car detections goes up.

Plot
![](https://ibb.co/diuk6e)
