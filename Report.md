System Performance

Possible Improvements
Can only detect if there's an overlap between frames -- no future model algorithm, can't interpret when tracks over very few frames might actually belong to another track
Detection partially based on size
Detection not very good in the first place

Explain Algorithm
Our code makes use of the Matlab Computer Vision Library. Sample code using functions from this library demonstrated a reasonable level of accuracy and would concisely handle preliminary car detection. We first used the vision.ForegroundDetector function, which takes a video frame by frame and determines the foreground from the background of an image. It creates a binary mask of the video frames which we can then use with the vision.BlobAnalysis function. This function interprets the binary image and outputs information pertaining to each individual object in the frame, including the coordinates of the box it can draw around each object, which we'll call the bounding box.

Before the binary masks can go to vision.BlobAnalysis, however, they need to be cleaned of noise. We accomplish this by using the imopen function, a part of Matlab's Image Processing Toolbox, which processes the image by morpholgical opening. We then use the bwareaopen function, part of the same toolbox, which simply removes objects from binary images below a specified size.

Once a frame with detections has been run through vision.BlobAnalysis, we store the bounding box coordinates, and, if these are the first detections of the video, we consider them candidates for active tracking, and store those in a structure. We then start a loop comparing new detections with the last decections that have been stored in active tracks. If their bounding boxes overlap by over 50%, we interpret that to mean that these new detections belong to the car from that active track. We also have a counter set up so that if no new detections are associated with a track for over 20 frames, the track is no longer considered active, or onscreen, and those tracks are removed from the active tracks structure and placed in a structure of car candidates instead. If a track has over 42 bounding box detections in it, it is considered to have actually tracked a car, and the counter tallying legitimate car detections goes up.

Plot