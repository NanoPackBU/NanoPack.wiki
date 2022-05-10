&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Our machine packs chips into clamshells by using a heavily modified, circuit-board - placing, C.N.C. (computer numerical control) machine in tandem with AI. It also uses computer vision to increase accuracy. 

# CNC Control
[[https://github.com/BostonUniversitySeniorDesign/NanoView_G33/blob/main/doc/images/build_5.jpg|Alt Text]]

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The C.N.C machine that we used for our project is intended to be used to place circuit components on circuit boards before they are soldered. It came in a kit, but only included the mechanical components. Our team did all of the complex wiring and assembly ourselves. The machine also comes with accompanying CNC software. This is software that lets a user input a particular pattern of circuit components via a Graphical User Interface and turn that into instructions for where to place chips. The software that comes with the kit automatically turns the instructions from the GUI into a machining language called G-code. These instructions is then sent from the computer to the controller CNC module via a USB cable. G-Code is a low level language that is hard for humans to conceptualize but is an industry standard for CNC machines. Typical CNC machines are rigid, only cutting a predetermined path. However, our modified CNC machine adapts to the environment and can move to pick up the chips in many different locations. We wrote software that takes our movement algorithms and turns them into G-code commands before sending them over USB to fix this problem. This software replaces the software included in the kit which did not suit our purposes. 

# YOLO ML

[[https://github.com/BostonUniversitySeniorDesign/NanoView_G33/blob/main/doc/images/ml_6.jpg|Picture Of Machine Learning]]
[[https://github.com/BostonUniversitySeniorDesign/NanoView_G33/blob/main/doc/images/build_2.gif]]

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;We also are able to detect many things using AI and Computer Vision. Using a camera we take an image of the whole bed. Then an AI algorithm ([yolov5](https://github.com/ultralytics/yolov5)) that is used for finding objects within a picture is run to find the location of the traveler. This algorithm is a pre-existing machine learning model that we re-trained using our data. However, due to changes in light, movement of the camera, slippage of the belt, and general bad luck, the position that the machine learning gives is not accurate enough. However, this location does give a good point from which to start. When the location is found, we move the grabber head over the traveler. This head is equipped with another camera and takes pictures of what is below it. Using photo-processing techniques, it is able to tell where the edges of a certain object are and then find the top of the traveler. We are then able to repeat this step as we pack for each of the clamshells.  

# Number Recognition ML
[[https://github.com/BostonUniversitySeniorDesign/NanoView_G33/blob/main/doc/images/ml_1.png]]

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Then we use AI again to read the chip numbers off the top of the chips. This is a hard problem because the chips have a reflective coating and numbers which are not standard. We used a Convolutional Neural Network  with four convolutional layers and one max pooling layer. This type of image classification AI is useful for classifying digits into different categories. We created this model. Both models run in a lightweight deployment environment with pre-trained weights making them faster than easier to implement machine learning algorithms. 

# Image Processing
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;For both of these computer vision tasks we do extensive image processing.(LINK TO GITHUB PYTHON FOLDER AFTER CONSOLIDATION OF CODE BASE)

# Actuator Design
[[https://github.com/BostonUniversitySeniorDesign/NanoView_G33/blob/main/doc/images/cad_3.png]]
[[https://github.com/BostonUniversitySeniorDesign/NanoView_G33/blob/main/doc/images/cad_2.png]]


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Mechanically, we have designed a custom actuator for the head of the machine. This actuator is used to pick up the chips after the software has located them. It is 3D printed and holds the solenoid that was custom wired for the machine. The parts geometry is designed to allow the machine to move further to the left by adding a cut-out for the belt pulleys. Additionally, it can hold the tweezers steady with a self-ratcheting 3D printed shim. There is also a custom camera mount to hold the wide angle camera used for machine learning. There are also custom built and mounted restraints to keep the lids of the clamshells open and to keep both the traveler and clam shells perpendicular to the actuator. 
# Actuator Control 
[[https://github.com/BostonUniversitySeniorDesign/NanoView_G33/blob/main/doc/images/build_1.png]]

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Apart motors included in the kit, we also use a  solenoid valve to close the tweezers. This is a good solution because the solenoid has enough force to hold the chips in place but would hurt the chips directly. The flexibility of the tweezers allows them to firmly grip the chips while deforming themselves to lessen the force experienced by the chip. The solenoid is controlled by a 12 volt fan pin coming from the CNC controller that is toggled on and off using a relay that is controlled by 3.3v logic.  

# Custom Wiring 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Additionally, we included our own wiring for all the controls. All of the wiring is shielded so that the inductance generated from one stepper motor does not interfere with the accuracy of the others. Each of these motors also has easy disconnect switches so that the replacement process is relatively similar to replacing a burnt out motor or a single bad wire. 
