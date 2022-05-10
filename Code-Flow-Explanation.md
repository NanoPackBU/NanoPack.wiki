# Diagram of Repo 
```
-root
    - .git
    - build
    - images*
    - src
    - dev
    - test 
    - archive.zip 

```
The repository should always look like this and the layout is important to various functionally. This page will try to show each director and give a short summary of each programs purpose and how it connects to the wider program. 
# src 
The src folder has the current running build and looks like this: 
```
 - helperscripts(general)
     - CSVparse.py
     - findPaths.py
     - Pipe.py 
 - machine_learning
     -  chip_outputs(images)
     -  chips_in_traveler(images)
     -  clamshell_photos(images)
     -  digit_outputs(images)
     -  num_outputs (images)
     -  yoloML 
         - runs 
            - output 
              - ml_guess.jpg
         - yolov5 
            - utilities
              - activations.py
              ─ augmentations.py
              ─ autoanchor.py
              ─ autobatch.py
              ─ benchmarks.py
              ─ callbacks.py
              ─ datasets.py
              ─ downloads.py
              ─ general.py
              ─ __init__.py
              ─ loss.py
              ─ metrics.py
              ─ plots.py
              ─ torch_utils.py
            - __init__.py
            - detectMOD.py
            - yolo.py
            - experimental.py
            - common.py
         - new_class_spec.yml
     -  ClamshellSlotExtraction.py
     -  Datasetbuilder.py
     -  digit_detection_pl.py
     -  Digit_recogniton_training.py
     -  ExtractDigits.py
     -  FindChipsAndNums.py 
     -  image_methods.py
     -  Nano_yolo.py
     -  trained_model.py 
 - tinyg
     - tinyg_full_config.json
     - tinyg.py 
 - config_distance.yml
 - control_functions.py 
 - Control.py
 - get_chip_img.py
 - loop_functions.py
```
All of the files in the `/yolov5/` directory are parts of the yolov5 machine learning model and should not be changed 
| Program                      | function                                                                                              | tests          |
|------------------------------|-------------------------------------------------------------------------------------------------------|----------------|
| CSVparse.py                  | Takes the Nanoview input csv and parses it into a list of dictionaries                               | no             |
| findPaths.py                 | An old function used to help find paths before we understood the Pathlib module                       | no             |
| Pipe.py                      | A wrapper class to allow us to use win32 pipe to connect to the GUI                                   | no             |
| ClamshellSlotExtraction.py   | NOT USED: finds clamshell slots with image processing                                                 | no             |
| Datasetbuilder.py            | Used to turn folder of images into datasets for ML training                                            | no             |
| digit_detection_pl.py        | Strings together all of the image processing scripts to allow for an image to be scanned for numbers  | no             |
| Digit_recogniton_training.py | Used to train weights to digit recognition CNN                                                         | no             |
| ExtractDigits.py             | Used to get individual digits from a rectangle of the number                                             | no             |
| FindChipsAndNums.py          | Used to find chip number rectangles from images taken by camera that faces down.                      | no             |
| image_methods.py             | Methods for transforming images with open cv and numpy                                                | no             |
| Nano_yolo.py                 | Wrapper Class to allow object detection on Traveler and clamshells                                    | yes            |
| trained_model.py             | The applied number recognition model that uses pretrained weights                                     | no             |
| tinyg.py                     | The class that sends commands to the tinyg over serial                                                | part way done  |
| control_functions.py         | Has all the basic commands grouped together                                                           | no             |
| Control.py                   | runs the loops, meant to be closely conforming to block diagram of system execution.                  | no             |
| get_chip_img.py              | runs the methods for finding edges of objects and for moving in traveler.                             | part way done  |
| loop_functions.py            | runs control functions in loops for control.                                                          | no             |
# build 
This is the folder used to create an environment that runs our program in python. 
| Program         | function                                                                                 | tests | 
|-----------------|------------------------------------------------------------------------------------------|-------|
| condaConfig.yml | a conda env file that describes the required versions of all the python packages we need | NA    | 

# test
This folder contains all of the tests we have written for various programs.

# archive.zip 
This contains parts of our code that are no longer being used, however are still useful as reference for further development. we are not going to bother explaining all of the files in this folder. 
# .git 
This file is the git anchor and is also what is used for pathing. The issue we ran into is that it was hard to figure out a good pathing schema across different files and computers. The lines of code that we repeated use are something like this 
``` 
ROOT = ".git"
def get_root():
    new_path = Path(__file__)
    for i in str(new_path).split("/"):
        if (len(glob.glob(str(new_path / ROOT)))>0): break
        new_path = new_path.parent.absolute()
    return new_path
root = get_root()
```
it works by finding root based on an existing file. This allows us to find a consistent root path across systems. it may break however if another .git file/folder is included in the repo. 
# images
This folder has no code and is used to populate the wiki. 
