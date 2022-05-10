## Control
### `Control.py`
This is the main python control script.  Originally, it contained the functions found in loop_functions and control_functions but it has since been simplified for clarity.  This simply contains a main function, where we first define the parameters of the given run and create the tinyg, move_obj class instances.  Then, in a try-except structure, we call the `InitSteps` function defined in loop_functions and after that the `ControlLoop` function defined in loop_functions.  If both of these successfully return, we exit using the SystemExit exception.  If any other exceptions occur they are handled accordingly in this control function.  Every exception handler calls the `CloseSteps` function found in loop_functions.

### `loop_functions.py`
This file implements three functions Init, ControlLoop, and Close.  They are used by the Control.py file to actually implement the control loop, separating policy from implementation.  In this description, we will assume the use of the GUI on Windows as that is the intended method.

#### InitSteps
This function is used to start the various components needed to use the system.  First, the camera is started using the `start_cam` function defined in `move_obj`.  Then, the .NET pipe is created and we get the path of the input CSV immediately over the pipe from the GUI.  Next, the serial connection is set up with the TinyG using the `SetupConnection` function, communicating to get a manual port definition from the GUI if not automatically found.  Next, the CSV is parsed as a list of dictionaries using the `parseCSV` function and ordered correctly using the `find_chip_order` function.  Then the TinyG is configured using the `Config` function and homed using the `Home` function.  Finally, we call a function from control_functions to move the TinyG out of the way of the overhead camera.

#### ControlLoop
[[https://github.com/BostonUniversitySeniorDesign/NanoView_G33/blob/main/doc/images/control_2.png]]

This function is covered fairly extensively by the above image, which illustrates all of the possible flows that one could encounter.  First, we used YOLO object detection to find the general location of the traveler and clamshell, then we use edge detection to find the precise location of the traveler. 
Next, we encounter the major constraint in our control loop; we needed to loop through all the chips found in our CSV (which is read before the control loop), going across the traveler from right to left in each row, dealing with a row at a time from top to bottom.  Due to the nature of our tweezers, there could not be a chip to the right of the one we wish to pick up.  Ideally, we would have designed our loop to skip over chips that error, and alert the user about them after packing, but if a chip errors to the right of another chip, we cannot pick up that chip on the left due to this constraint. As such, the user will be prompted in these moments to decide whether to kill the packing process or ignore the chip that it cannot pick up.  Once we have checked for chip errors, we move through the steps to pick up a chip as shown in the figure and eventually report everything to the GUI.

#### CloseSteps
This function first tells the GUI the error code (which can be a successful exit) and then closes the pipe.  Next, it calls the `CloseConnection` function from tinyg.py ending the serial connection.  Finally, it kills any windows generated using the CV2 library and releases its hold on the cameras.


### `control_functions.py`
#### remove_log
This function removes the tinyg.log file generated at the start of every run since it appends to the file.

#### PickUpChip
This function is used to actually perform the movement of picking up a chip.  This is done by moving over the chip in the traveler in the XY plane, moving down the tweezers to the level of the bed, moving right a slight amount to put both hands of the tweezer under tension, triggering the solenoid, and then moving back up.  The movements use the tinyg library, and the offsets are all defined in [config_distance.yml](src/config_distance.yml).

#### DropOffChip
This function is used to actually perform the movement of dropping off the chip in the clamshell.  First it gets the coordinates of the clamshell slot and moves over that slot in the XY plane.  Then it moves the chip down into the clamshell slot and drips it off.

#### CheckUnrecoverableError
This function checks to see if a chip was logged as an error which is directly to the right of the current chip.  This is done by adding 8 to the current chip, checking bounds, and then checking to see if there was an unrecoverable error at that index, raise an UnrecoverableChipError if so.

#### AddToWrongList
This function simply adds the given chip to a list of chips that have errored so far with the appropriate error message.

#### WriteErrors:
This function writes to a file all of the chips that have errored and why they have errored at the end of the control loop.

#### MoveOutOfTheWay
This function moves the gantry to the top left corner of the overhead camera view such that there is a clear image for the YOLO machine learning.

#### ApproxWhichClamshellRow
This function takes the general location of a clamshell, computes the difference between that Y value and all of the known Y values of the rows, and outputs the Y coordinate of the row with the smallest difference to the general location.

## Number Recognition 
### `FindChipsAndNums.py`
#### overlap_checker
This function takes in two rectangles as parameters. Each rectangle is defined as the [x, y, x + w, y + h] where x is the x-coordinate of the bottom-leftmost corner of the rectangle on the image. Likewise, y is the y-coordinate of the bottom-leftmost corner of the rectangle. w is the width of the rectangle and h is the height of the rectangle. Given these two rectangles as parameters, this function will check if they overlap with each other. If the rectangles overlap, it will return true. Otherwise, it will return false. Note: This function only checks if the borders of the rectangle overlap, not the interior. The next function is used for that functionality. 

#### contains_checker
This function takes in two rectangles as parameters. Given these two rectangles as parameters, this function will check if one rectangle is completely contained within the other rectangle. If one rectangle is contained within the other, it will return true. Otherwise, it will return false.

#### merge 
This function takes in two rectangles as parameters. Given these two rectangles as parameters, it will combine them, even if they do not overlap. This means, that it will pick the leftmost, rightmost, topmost and bottommost values from the two rectangles, and use these values as the basis for the new rectangle. It will return the new rectangle that was created as a merger from the original two rectangles. 

#### find_chips
This is the main function of the findChipsAndNums file. It performs several steps. 
1. Crops the original image roughly to the size of the chip. 
2. Calls the green_to_white function, replacing all green background sections with the color white. 
3. Uses CLAHE to increase contrast. 
4. Applies a series of dilations and erosions to remove small artifacts from the image
5. Calls cv2.threshold() to create a binary threshold, converting the image to black and white
6. Calls cv2.findContours() to find contoured rectangles of the separate sections within the chip. 
7. Filters the rectangles by size, only keeping the ones with an area of greater than 100 pixels. 
8. Iterates through the list of rectangles again, adding a small amount of padding (10 pixels) and checks if they overlap. If both overlapping rectangles have an area of less than 30000 pixels, it will call the merge() function on them. 
9. Repeats step 8, but checking for rectangles contained inside another rectangle, instead of checking for overlapping rectangles. 
10. Filters out rectangles with an area of 25000, then returns the list of rectangles. 

#### crop_to_rectangle
This function takes in a cv2 image object and a single rectangle as parameters. Given this rectangle and the cv2 image, it will crop the image according to the dimensions of the rectangle. 

#### crop_num_rec
Given a cv2 image that has already been cropped to the precise location of the chip, this function will return a smaller image cropped to the section of the chip that contains the number we use for number recognition. 

#### crop_chips
This function takes a list of rectangles and a cv2 image, and crops out all of the rectangles using the crop_to_rectangle function. It also crops out the number using crop_num_rec function. It returns a cv2 image of the number, a cv2 image of the chip, and the number of chips that were cropped out. If the write parameter is checked, this will then save all the cropped chips to a chip directory and all the cropped numbers to a number directory. 

#### find_nums
This function takes in a directory of chip images, and loads them into cv2 images. It then calls the find_chips() function followed by the crop_chips() function on all these images. Overall, this takes the directory of chip images and creates a directory of number images. This is the ONLY function that should be called from this file when integrating the entire number recognition process. 

#### find_single_num
If instead of using a whole directory of chip images to create a directory of number images, you wish to merely extract a single number from a single chip, you may instead use this function. It takes in a single chip image and outputs a single number image. 

### `ExtractDigits.py`
#### find_digits
This function does the bulk of the work in the ExtractDigits.py file. It has several steps:  
1. Inverts the colors of the cv2 image that is passed in as its only parameter. 
2. Converts to grayscale
3. Applies blur to smooth out image
4. Apples an adaptive threshold to find highlight the edges of the numbers in black and white
5. Inverts the image to undo the earlier inversion.
6. Applies cv2.findContours() to draw contour rectangles around the digits
7. Iterates through the list of contours, filtering them out if they are too big or small, checking both height and overall area. Also excludes rectangles that touch the left edge if they are thinner than a zero.
8. Sorts the order of the rectangles
9. Shows the image if there are not exactly three rectangles. This is for debugging purposes. 
10. Calls crop_dimensions (see below) on each of the three digits. 

#### crop_dimensions
This function takes a picture of an image of a number, as well as a rectangle as its parameters. The rectangle is defined as the [x, y, x + w, y + h] where x is the x-coordinate of the bottom-leftmost corner of the rectangle on the image. Likewise, y is the y-coordinate of the bottom-leftmost corner of the rectangle. w is the width of the rectangle and h is the height of the rectangle. It outputs the passed-in image cropped to the dimensions of the passed-in rectangle. 

#### extract_digits
This function takes in a directory of numbers and directory to place digits in. It iterates through the directory of numbers and calls find_digits on each one. Upon finding the digits, it places them in the digits directory that was passed in. 


### LabelBuilder.py (Exists in the dev folder.) 
Takes in a directory that has sub directories of each class of labeled data. In this case, folders named 0-9. Outputs a .csv file with the locations of each image in the first column and their label in the second column

### DatasetBuilder.py
This file defines a custom dataset class to be put through a convolutional neural network. To do so, it requires a .csv file created using the LabelBuilder.py file, as well as the name of the directory where all the digits have been outputted to. Using this dataset, it creates dataloaders that can be fed into a convolutional neural network. 

### DigitRecognitionTraining.py
#### Class: Network
Defines the convolutional neural network layers

#### SaveModel
Saves the trained CNN model to a .pth file

#### TestAccuracy
Tests the accuracy of the across the whole test set and outputs the final accuracy.

#### Train
Trains the convolutional neural network using Cross Entropy Loss as the loss function and Adam as the optimizer. Detects if the device has a GPU to use that for training, if not, uses the CPU. 

#### showImage
Shows a single image from the custom-defined dataset. 

#### testBatch
Runs the CNN on a single batch taken from the test set. 

#### recognize_digits
Trains the model and then tests it, outputting the accuracy of each epoch. 


### `trained_model.py`
#### classify
First loads in the pretrained weights created in the DigitRecognitionTraining.py file, then runs a passed-in image through the model. Outputs a predicted digit.

#### predict_num
Takes in an image path, opens it as a cv2 image, and calls classify.

## Computer Vision
### `get_chip_img.py`
#### start_cam
This starts the two cameras (overhead and close up) using the `cv2.VideoCapture` function.  It also tries to set the buffer size to 0, though we don't believe that to have worked.

####  readImg
This reads an image from a given camera.  This function is designed to mitigate the effects of the video buffer that CV2 implements so that we get the exact image we are looking for from the cameras.  This function has a tp parameter which is the time period over which we read the buffer and continuously clear it, taking the image that comes out at the end of the time period.  Additionally, if the user specifies the iters argument then it will instead read from the buffer iters times and return that image. Finally, if the user specifies reticle as true a read crosshair will be placed over the image.


## `get_chip_img.py`
####  find_general_loc
This method is a wrapper for the object detection code specified in `Nano_yolo.py`. This method is passed:` the camera object and (optionally) a number of times to attempt the object detection`. This is important because there is sometimes delay in the picture taken vs the machines movement. The method calls the object detection up to three times by default. If it is able to fine a _traveler_ and a _clamshell_ then it will return: 
* center x position of the traveler in mm, 
* center y position of the traveler in mm, 
* a list of dictionaries each item of which has 
> * center x position of the clamshell in mm 
> * center y position of the clamshell in mm 
> * confidence of the guess in decimal 0-1  

***

#### find_top
This method is used to precisely locate the edge of an object. It takes as parameters ` a movement controller object(tinyg), a camera object, a center confidante point in mm for the center of the object`. This method works by taking steps up/ to the left of center. At each step the camera on the actuator arm takes a picture. The method *is_edge_in_center* determines if the edge of the object is in frame. If it is then the method *get_percent_of_img*. Given the fixed height of the camera we are able to determine the of set in mm that the edge we detected is from the current step. The step is then added to the center point and to the fractional step from the percentage step to return an edge location. Although this code currently finds the top it can easily be modified to find the sides.  

***

#### find_top_clamshell
This function uses the find_top function to find the tip ede of a given clamshell, the moves to that top left edge of the clamshell, taking the row as an argument so that it knows the Y coordinate.

***

#### find_top_traveler
This function uses the find_top function to find the Y-coordinate of the traveler and then moves to the top left corner of the traveler (the x-axis coordinate is fixed and known).

***

#### clamshell_chip_start
This function finds the top-left corner of the first slot in the clamshell based on the top-left coordinate of the clamshell as a whole.  This is done using a tuned parameter that indicates a fixed offset.

***

#### traveler_chip_start
This function finds the top-left corner of the first slot in the traveler based on the top-left coordinate of the traveler as a whole.  This is done using a tuned parameter that indicates a fixed offset.

***

#### move_cam_to_chip_in_trav
This function takes as input the top left corner of the first chip in the traveler and moves to the location of any chip in the traveler based on the getTravChipCoord function.

***

#### move_cam_to_chip_in_clam
This function takes as input the top left corner of the first chip in the clamshell and moves to the location of any chip in the clamshell based on the getClamChipCoord function.

***

#### getTravChipCoord
This function takes as input the top left corner of the first chip in the traveler and computes the location of any chip in the traveler.  This is done by calculating the X and Y indexes given the overall index in the 8x8 grid, then multiplying using fixed offsets for the distance in both X and Y.

***

#### getClamChipCoord
This function takes as input the top left corner of the first chip in the clamshell and computes the location of any chip in the clamshell.  This is done by calculating the X and Y indexes given the overall index in the 2x2 grid, then multiplying using fixed offsets for the distance in both X and Y.

***

#### map_traveler
This function is a debug function. It is meant to validate the precision of offsets when tuning. It takes as inputs: *a movement object*, *a camera object*, *The x position of the top left corner of chip 0*, *The y position of the top left corner of chip 0* `. When run the method take 12 images in a 3x4 grid using the camera on the actuator. These images are then stitched together to get something that looks like this [[https://github.com/BostonUniversitySeniorDesign/NanoView_G33/blob/main/doc/images/ml_2.png]]. 

***

#### is_edge_in_center
This function is used to determine weather or not a image has an edge in it. The function takes as its parameters: *the image object*, * the threshold for the lower value of dark*,*the value that the set-point must exceeded to count as an edge* *the threshold for the upper value of white*, * and a boolean that allows for verbose debugging*. The way this function works is by breaking an image into 4 quadrants. The quadrants are labeled like on a cartiesian plane. In each quadrant an average is taken of all the brightness values on a processed image. If the average brightness exceeds a certain level then we know that that particular quadrant does not have anything in it. There is a look up table for possible states given weather or not a quadrant is past the white threshold. The look up tables values are meant to correspond to a number pad. For example if the function returns 5 then all of the quadrants are dark. If it returns 8 then quadrants 1 and 2 are white. If it returns 9 then quadrants 1,2,4 are white. etc. a return value of 0 means that all of the boolean were false. The preprocessing that this function image gets is as follows: 
* first the image has all green pixels mapped to black
* then the image is turned to grey scale and has its contrast increase. 
* then an erode step is done to decrease the smaller pixel noise, a blur step does  this additionally. 
* finally the image is inverted. With all objects mapped to black.
(to get an idea of these steps run the function with debug on.) 
 This function is only able to tell weather a object has broken the middle of the image  not the exact location. To get the exact location we use `get_percent_of_image`.
***
#### get_percent_of_image
This method is used to determine where exactly in the middle of an image an edge lies. It takes as input: *The image object*, *weather or not is is for the x axis*, *the percentage of the image that a we should search for the middle in*, *the granularity that we should search with*,  the threshold for the lower value of dark*,*the value that the set-point must exceeded to count as an edge* *the threshold for the upper value of white*, * and a boolean that allows for verbose debugging*.  All but the first argument for this function have default values. This function is cool! It works by first doing the preprocessing that we did on the previous method. Then it takes the fourie transform of the image an runs a low pass filter on it. This produces an image whose output is white where edges are detected. It is a noisy edge however. To combat this, in the user specified direction we crop the edge detection image to the middle of the screen( user defined width but always centered around the middle) on the axis that we are looking at. Then across this cropped image we sum the perpendicular elements in a window defined by the user. For example given an image with a white line at 40% of its total height and solving for the middle with y. If the window size is 5% we first would average all of the pixels in a box that is 5% of the image height tall and spans the width of the image. This box would start at 30% of the image height. For each row in the section we are looking for the center we repeat this process, keeping track of the object values. The highest value will be the window with most white line in it. This happens to be the edge. When we find the max window we return the midpoint of that window as a percentage of the image in the direction we were looking in. This allows us later to transfer these numbers to mm coordinates. 
***
***
### `image_methods.py`
This is the file that we keep most of our image processing functions on. The descriptions for these functions will be brief. 
***
#### overlay_image_alpha
##### **Parameters** 
* input image larger image 
* input smaller image
* x offset for start of smaller image
* y offset for start of smaller image 
* rotation angle deg
##### **Function**
* overlays the smaller image. Supports alpha images.
##### **Output**
* a image object  
* a image mask  


***


#### RotateImageSafe
##### **Parameters** 
* input image 
* rotation angle deg
##### **Function**
* rotates the image but adds padding to make sure that the result is not cropped, the padding is in the alpha channel.
##### **Output**
* a image object   

***


#### warpImage
##### **Parameters** 
* input image 
* point 4 points to map image to
* resulting image width
* resulting image height
##### **Function**
* warps the image to a given shape. Used to flatten fish eye images. 
##### **Output**
* a image object   

*** 

#### imageWarpCalibration
##### **Parameters** 
* input image 
##### **Function**
* gives user ability to move dots to corners of a square to allow generation of point. Prints out coordinates when done.  

*** 

#### ps_imageWarpCalibration
##### **Parameters** 
* input image 
##### **Function**
* gives user ability to move dots to corners of a square to allow generation of point. Prints out coordinates when done.    

***

#### cv2_to_PIL
##### **Parameters** 
* input image in opencv image format
##### **Function**
* converts image to PIL image format. 
##### **Output**
* a PIL image object   

***

#### fig_to_cv2
##### **Parameters** 
* figure from a matplotlib plot
##### **Function**
* converts image to opencv image format. 
##### **Output**
* a opencv image object 

***

#### stitch_image
##### **Parameters** 
* a list of image objects 
* a boolean allowing verbose debug
##### **Function**
* stitches 12 images together. 
##### **Output**
* a opencv image object 

***

#### Intersecting
##### **Parameters** 
* a set of points describing two object on the same plane.
##### **Function**
* Figure out weather or not two objects are intersecting. 
##### **Output**
* a boolean for X intersection 
* a boolean for Y intersection 

***

#### makeCanvas
##### **Parameters** 
* width of desired canvas.
* height of desired canvas.
* background of desired canvas.
##### **Function**
* make an image object with an alpha channel with a certain width and height. 
##### **Output**
* a opencv image object

***

#### blur
##### **Parameters** 
* image.
* blur amount.
##### **Function**
* blur image by certain amount. 
##### **Output**
* a opencv image object

***

#### add_noise
##### **Parameters** 
* image object.
* amount or random noise. 
* type of random noise ( 1 = gauss, 2 = salt & pepper, 3 = poisson, 4 = speckle)
##### **Function**
* add random noise of a given type and with a given amount of randomness. 
##### **Output**
* a opencv image object

***

#### randomGradientLight
##### **Parameters** 
* image object.
* amount or random noise. 

##### **Function**
* add random brightness gradient going in a random direction. 
##### **Output**
* a opencv image object

***

#### randomPas
##### **Parameters** 
* image object.
##### **Function**
* run random random noise functions on an image. 
##### **Output**
* a opencv image object

***

#### white_balance
##### **Parameters** 
* image object.
##### **Function**
* auto white balance an image. 
##### **Output**
* a opencv image object

***

#### crop
##### **Parameters** 
* image object.
* top of the crop in pixels
* bottom of the crop
* right of the crop
* left of the crop 
##### **Function**
* crops an image to designated size. 

##### **Output**
* a opencv image object

***

####  increaseContrast
##### **Parameters** 
* image object.
##### **Function**
* increase the contrast of an image object. 
##### **Output**
* a opencv image object

*** 

####  make_image_list
##### **Parameters** 
* matplotlib figure.
* list of images formatted with each item as (image title, image object)

##### **Function**
* creates an array of images on one single figure 
##### **Output**
* matplotlib figure object 

***

####  return_open_cv_img_from_list
##### **Parameters** 
* list of images formatted with each item as (image title, image object)

##### **Function**
* puts all tuple together then returns an image.  
##### **Output**
* opencv image object

*** 
#### showImageList
##### **Parameters** 
* list of images formatted with each item as (image title, image object)

##### **Function**
* uses opencv2 show to show images as a grid.

***

####  edge_detection
##### **Parameters** 
* opencv image object. 
##### **Function**
* creates an image that shows edge in white.  
##### **Output**
* opencv image object. 

***
####  green_to_black
##### **Parameters** 
* opencv image object. 
* tuple with upper color values.
* tuple with lower color values.
##### **Function**
* maps all green to black. green is defined by upper and lower color values   
##### **Output**
* opencv image object.

***
####  green_to_white
##### **Parameters** 
* opencv image object. 
* tuple with upper color values.
* tuple with lower color values.
##### **Function**
* maps all green to white. green is defined by upper and lower color values   
##### **Output**
* opencv image object.
***
####  formate_edge_guess
##### **Parameters** 
* bool q1 pasted threshold val. 
* bool q2 pasted threshold val. 
* bool q3 pasted threshold val. 
* bool q4 pasted threshold val. 
##### **Function**
* acts as a lookup table mapping truth values to locations.   

##### **Output**
* int object representing location of edge.

*** 

####  edge_window_x
##### **Parameters** 
* opencv image object. 
* window length of section being serched for edge.
* section length of sections that a average is taken in.
##### **Function**
* iterates over rows to find index with highest average value.  
##### **Output**
* index of middle. 

***

####  edge_window_y
##### **Parameters** 
* opencv image object. 
* window length of section being serched for edge.
* section length of sections that a average is taken in.
##### **Function**
* iterates over columns to find index with highest average value.  
##### **Output**
* index of middle. 

***

####  readConfig
##### **Parameters** 
* name of a config file. 
##### **Function**
* reads a config file and returns a dictionary object.  
##### **Output**
* python dictionary. 

***
***

## Motor Control
### `tinyg.py`
The first step is to get a consistent and efficient communication setup with the TinyG.  Communication is done over a USB cable, and we used the PySerial library in python to facilitate communication.  We first wrote a function called `SetupConnection` that opens the serial connection, automatically finding the TinyG board out of the list of available serial ports using the TinyG’s GPID in `FindTinyGPort`.  There is also a function called `CloseConnection` which closes the serial connection safely, killing any running threads.

Then we have `ReadString` and `WriteString` functions that send signals to the board and read the responses back from the board accordingly.  One advance we made partway through the semester was to introduce threading so that reading would occur continuously, but at the same time would indicate when we could safely write.  This allowed for a latency insensitive design w.r.t our communication and greatly improved the speed at which we could move the machine and reduced the number of errors. This is facilitated by the `ReadThread` and `WriteThread` functions.

Next, to use the TinyG effectively, there are over a hundred parameters that must be considered and configured to move the board.  Tuning these parameters takes time.  We wrote a few functions which together query the board for its current configuration information (`CheckConfig`) at the start of a run of the machine, and if any parameters are not what is desired based on a JSON file, then we set them accordingly (`SetConfig`), and query the board again to double-check that they have been set.  This is all facilitated by the `Config` function.

Next, we needed to write several functions to home the machine.  Homing is the process wherein the machine moves along each axis until it hits one of its two limit switches on that axis.  After it hits the switch, it backs off the desired amount (such that the switch is not depressed) and defines that as a zero point along that axis.  Outside of homing the two limit switches on each axis are used to stop the machine before it exceeds its bounds.  Getting the machine home consistently took time but was a necessary step to ensure that we have consistent coordinates.  `Home` homes all axes in the desired order, but homing of a single axis can be done with the `HomeAxis` command.  In addition, `SetPosition` does not move the machine, but sets the coordinate of the specified axes to 0 at its current position, useful for rotating axes but not really for us.

Finally, once all these setup functions were complete, a small library of functions needed to be written which given some inputs constructed and sent G-code commands over the serial connection. 
* `SavePos1`, `SavePos2`, `GoPos1`, `GoPos2` save a position and return to a saved position respectively. 
* `Jog` moves the machine a small amount using a linear move command and `CancelJog` cancels that move (Warning: not tested). 
* `MoveLinear` moves at a given speed (feed rate) to the absolute coordinates it takes as input.  Note that coordinates need to be converted from mm to units the tinyg uses, for which the conversion factors are in [config_distance.yml](src/config_distance.yml).
* `MoveRapid` moves at the maximum speed on all specified axes to the absolute coordinates it takes as input. Note that coordinates need to be converted from mm to units the tinyg uses, for which the conversion factors are in [config_distance.yml](src/config_distance.yml).
* `SolenoidOn` and `SolenoidOff` turn on an off the pump output, switching the solenoid on or off on the relay.
* `GetCurrPos` queries the machine for its current coordinates (at least what the tinyg thinks are its coordinates) and returns them (Warning: not tested).
* `SoftwareHardReset` sends a signal to clear the error state on the TinyG board which is ASCII 0x24 or ctrl-x.


## Helper
### `csv_parse.py`
Since we get a CSV as input from the previous step in the packing process, this needs to be parsed.  We choose to parse this as a list of dictionaries.  The way it is done is to first parse it as a dictionary of lists using the `parse_dl` function and then convert it to a list of dictionaries in the `parse_csv` function (Note: it could just be parsed directly as a list of dictionaries with better code).  Then we convert the final column specifying the clamshell (e.g. A2) to two columns specifying the clamshell letter as a number instead (e.g. A = 1) and the index within the clamshell (e.g. 2).  Finally, there is a function called `find_chip_order` to reorder the CSV so that we iterate from right --> left, top --> bottom over the traveler.  Note that we assume the numbering on the traveler to be as follows, if you are looking at the chip numbers right side up:
| 0 	| 8 	| 16 	| 24 	| 32 	| 40 	| 48 	| 56 	|
|---	|---	|---	|---	|---	|---	|---	|---	|
| 1 	| 9 	| 17 	| 25 	| 33 	| 41 	| 49 	| 57 	|
| 2 	| 10 	| 18 	| 26 	| 34 	| 42 	| 50 	| 58 	|
| 3 	| 11 	| 19 	| 27 	| 35 	| 43 	| 51 	| 59 	|
| 4 	| 12 	| 20 	| 28 	| 36 	| 44 	| 52 	| 60 	|
| 5 	| 13 	| 21 	| 29 	| 37 	| 45 	| 53 	| 61 	|
| 6 	| 14 	| 22 	| 30 	| 38 	| 46 	| 54 	| 62 	|
| 7 	| 15 	| 23 	| 31 	| 39 	| 47 	| 55 	| 63 	|

### `findPaths.py`
Deprecated way of finding the paths for various libraries, we now use glob.

### `Pipe.py`
Defines the pipe class for use by the python control script to communicate with the .NET frontend.

