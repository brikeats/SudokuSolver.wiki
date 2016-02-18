## Nomenclature
I use the term "square" to refer to the cells in which you write numbers -- a puzzle consists of a 9x9 grid of squares. A "box" is a 3x3 grid of squares -- a puzzle consists of a 3x3 grid of boxes.

There are several moving parts in this app. 

## Acquiring a photo

Currently I'm using Android's `startActivityForResult` to fetch a photo from the default camera app; if it's no good (i.e., couldn't find the puzzle), you just take another one. It would be a lot cooler to have a live video with a rectangle overlay, and it will just stop the video once the puzzle is detected. I'm not sure how well the puzzle detection algorithm would work in real time.

## Detecting the puzzle

This is done manually with OpenCV. 
* [equalize the histogram](http://docs.opencv.org/2.4/modules/imgproc/doc/histograms.html?highlight=equalizehist#equalizehist)
* binarize with [adaptiveThreshold](http://docs.opencv.org/2.4/modules/imgproc/doc/miscellaneous_transformations.html#void adaptiveThreshold(InputArray src, OutputArray dst, double maxValue, int adaptiveMethod, int thresholdType, int blockSize, double C))
* select the largest object with [`findContours`](http://docs.opencv.org/2.4/modules/imgproc/doc/structural_analysis_and_shape_descriptors.html#findcontours) and [`contourArea`](http://docs.opencv.org/2.4/modules/imgproc/doc/structural_analysis_and_shape_descriptors.html#contourarea). we hope this is the puzzle.
* find the four corners of the largest object with [`approxPolyDp`](http://docs.opencv.org/2.4/modules/imgproc/doc/structural_analysis_and_shape_descriptors.html?highlight=pointpolygontest#approxpolydp). this currently uses a fixed threshold (`epsilon`). TODO: adaptively set `epsilon` such that there are 4 points. if the adaptively determined `epsilon` is large, then it indicates that the largest object in the image is not a quadrilateral.
* use the four corners with [`warpPerspective`] to warp the puzzle to a standardized, square shape

## Extract normalized square images
There are 81 squares in the puzzle, 9 rows, 9 columns. We hope that the puzzle normalization results in the square corners lying perfectly on a 9x9 grid. However, sometimes the lines around the outside are larger, and usually the lines around the boxes are thicker (to help you distinguish the boxes visually). Thus:
* crop off the outside edges of the puzzle
* select the inside corners of the square
  - crop around the area we expect the square to be, leaving a generous margin.
  - normalize/binarize as in the puzzle detection phase
  - find the corners of the largest white object
  - warp to a predefined square shape

**TODO:** normalize to match MNIST data. Obviously, it needs to be 28x28, but it should match them in contrast as well. MNIST is probably centered and deskewed, etc.

## Optical Character Recognition
I had started to use (Weka)[http://www.cs.waikato.ac.nz/ml/weka/], since it has a nice GUI which makes it easy to try out a zillion different models. Unfortunately, I could only get down ~5% error with it, using boosted random forests. More importantly, the resulting models were 80MB, and it froze up while loading. 

I would get better results by using some sort of feature extraction (and this would also result in smaller-sized models). However, the best results on MNIST are with convolutional neural networks, and this seems like a good application for them. I downloaded [caffe](http://caffe.berkeleyvision.org/) and followed the instructions [here](http://caffe.berkeleyvision.org/gathered/examples/mnist.html) to train the famous LeNet model. This is only 1.7MB. 

**TODO:** Eliminate the 0's from the dataset, since sudoku puzzle only contain 1-9. This will improve the performance substantially, I would imagine.

Use Sh1ro's [adaptation of caffe for Android](https://github.com/sh1r0/caffe-android-lib). He has a [demo app](https://github.com/sh1r0/caffe-android-demo) as well. You need to use `adb` to push your model onto the device.

## Solve the puzzle
This part was easy, since Peter Norvig provides a Python solution [here](http://norvig.com/sudoku.html). I translated this to Java, and wrapped it in a `PuzzleSolver` class.