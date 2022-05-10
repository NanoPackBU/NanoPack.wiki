# [Overview block diagram](https://github.com/BostonUniversitySeniorDesign/NanoView_G33/blob/main/doc/images/control_1.png) 

Our system uses a .NET frontend that communicates with a Python backend. Within the Python backend, ML models perform number recognition and object detection, commands are sent to a GCode-based motor control board, and the main control script is executed. The Python process communicates with the .NET front end with a pipe and talks to the TinyG over a Universal Serial Bus.
[[https://github.com/BostonUniversitySeniorDesign/NanoView_G33/blob/main/doc/images/control_4.png]]

The Python control module runs through a state machine to pack chips. 

[[https://github.com/BostonUniversitySeniorDesign/NanoView_G33/blob/main/doc/images/control_2.png]]

*Note: there is a physical constraint in the traveler which necessitates that we pick up chips from right to left for a given row.  Ideally, we would have designed our loop to skip over chips that error, and alert the user about them after packing, but if a chip errors to the right of another chip, we cannot pick up that chip on the left due to this constraint.  As such, the user will be prompted in these moments to decide whether to kill the packing process or ignore the chip that it cannot pick up.*

# User interface


For the user interface, we built a Windows Form application in C# .NET. This user interface is capable of being run on Windows, matching the specification set for us by our client, Nanoview Biosciences. The UI starts the python backend, and thus is the only script that needs to be run to use the NanoPack machine. Once opened, the UI has a total of three pages. 

### Setup Page:

[[https://github.com/BostonUniversitySeniorDesign/NanoView_G33/blob/main/doc/images/nanopack_ui_0.png]]

On the setup page, there is only one task to complete. This task is selecting the path to where the activate.bat script is for your installation of Anaconda. Once this is provided, you can press continue to go to the main page of the application. Once this process has been completed, it should not need to be repeated on subsequent runs of the program. 

### Main Page: 

[[https://github.com/BostonUniversitySeniorDesign/NanoView_G33/blob/main/doc/images/nanopack_ui_2.png]]

On the main page, there are three buttons. 
1. Upload file - Uploading the file must be done first. Simply click the button, which will open your system file explorer. The chosen file must match the format set by NanoView. Once the file is uploaded, the data will be visible in a table, and a traveler visualization will be loaded. 
2. Initiate Packing - This button will send the chosen .CSV to the backend and start the packing process.
3. Cancel - This button cancels the packing process by sending a stop command to the backend. Note: This button is only designed to work if the machine is operating normally. In case of error, the physical emergency stop button should be pressed instead. This can be found on the back of the microcontroller container. 

#### Traveler View
Upon .CSV upload, a visualization of the traveler will be loaded. It is useful for ensuring the traveler and the .CSV match as you can easily compare the position of the chips within the grid displayed on the UI and those within the physical traveler. 

### Camera View Page
On this page, you will see a button called "Load Images from Machine." Pressing this button will enable you to view the pictures of the chips taken by the camera. These pictures will continuously update as the machine runs. In order to disable this stream, simply press the button again. 

### Console Debugging Page
Again, this page is not necessary to complete the packing process. It allows you to see the messages being sent by the backend to the frontend. This is useful if you want to see packing status reports. It is also useful for seeing how many iterations are completed before an error occurs.

####  Manual Port Selection

[[https://github.com/BostonUniversitySeniorDesign/NanoView_G33/blob/main/doc/images/nanopack_ui_1.png]]

Manual port selection is something that should never need to be dealt with, as NanoPack automatically attempts to detect the Windows COM port it is plugged into. However, in the event that automatic detection fails, the UI will display a popup message manually allowing you to select which port to use. 



# Physical description
Our client will receive a system consisting of two principal
components. First we will deliver a physical machine capable of packaging a silicon wafer chip into a set of
containers. This machine will be constructed primarily out of
aluminum extrusion bars which are fastened together. It will
be able to fit in our client's facility, having dimensions that
do not exceed 2’ x 2’ x 2’. There will be an interior area called
the _packing bed_ that will be a flat surface with dimensions of
2’ x 1.5’. The machine will be able to move an actuator with
4 degrees of freedom within the packing bed.
This movement will be powered by a series of NEMA
stepper motors all running on 12 v DC. They will be controlled
by a series of motor drivers taking input from a microcontroller. These motor drivers will be powered by a 50 watt
12 volt dc power supply running off of 120 volts 60 hz ac.
The microcontroller will also have an lcd panel to display the
current progress of the packing procedure. There will also be
two emergency stop switches.
The actuator will be controlled in the Z
axis by a screw motor and a mechanical solenoid that when powered will close the tweezers. The actuator will grab the chips, with
dimensions of 9.5mm x 9.5mm x 2.5mm, by closing a moving
arm onto a fixed arm to create gripping force through the use
of either a stepper motor or a servo. This force shall not exceed
520 N to avoid deforming the silicon wafer.

[[https://github.com/BostonUniversitySeniorDesign/NanoView_G33/blob/main/doc/images/cad_3.png]]


