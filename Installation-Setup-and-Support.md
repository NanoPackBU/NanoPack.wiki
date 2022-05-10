## Notes
* __This application will only work on Windows devices.__

## Installing NanoPack App
### Clone the GitHub repository
If you already have git installed ignore this section.
* Download [Github Desktop](https://desktop.github.com/).
* Follow the tutorial [here](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) released by git to guide you through cloning a repository with the URL of this repository instead.

### Python Environment Installation
* Install Miniconda using the installer found [here](https://docs.conda.io/en/latest/miniconda.html).
* Once Miniconda is installed, search on the taskbar for __Anaconda Powershell Prompt__ and open it.
* Navigate to where the GitHub repository has been cloned using: `cd <REPO_PATH>`
* Then run the following commands:
    * `cd .\build\`
    * `conda env create -f condaConfig.yml`
* Finally test the installation by running the command `conda activate NanoPackEnv`.

[[https://github.com/BostonUniversitySeniorDesign/NanoView_G33/blob/main/doc/images/setup_and_install_miniconda.png]]

### Install the .NET Application
* Our application is built with .NET to the following folder: `<REPO_PATH>\NanoView_G33\src\NanoPackUI\bin\publish`

* In this folder, you should run the __NanoPackUI.exe__ file to install the app on your device, so that you can run it like any other app; from the search icon.
  * When you see this screen [[https://github.com/BostonUniversitySeniorDesign/NanoView_G33/blob/main/doc/images/path_selection.png]] choose the scripts directory within the path where you installed anaconda to in the previous step in order for the program to work. e.g. C:\Users\{username}\Miniconda3\Scripts


* If this application runs successfully, then you have installed the NanoPack App.

## Physical Installation

You should be provided with the physical machine, though on arrival it will require some tuning and validation to ensure that everything is working correctly.

### Camera Tests and Configuration

The overhead camera can rotate somewhat, which could seriously impact the ability of the machine learning algorithms to find the traveler and clamshells.  First, ensure that the USB cables for the two cameras are connected to the Windows PC and open the Camera app.  You should see both a close-up angle from the perspective of the gantry and (if you switch the camera views) a wide-angle view of the whole setup.  The bed of the machine is green to support the machine learning so verify that only the green portion of the bed is captured.  Please ensure that the overhead camera is angled to capture only the usable space.

### Wiring Setup

The TinyG board should already be wired to the machine and placed inside its enclosure.  Take a minute to ensure that three stepper motors are connected to the board, with their 4 pin connections placed correctly.  A relay should be within the enclosure and connected to the SprDir pin, 3.3V pin, GND pin, and 12V pin to drive the actuator.   Additionally, ensure that the power supply is connected to the board.  There should be a standard US power cable with three wires connected to the power supply, which will be plugged into the wall to turn on the machine before running any programs. Finally, there are six limit switches, four on the gantry which should be wired through the cable chains to the TinyG control board, and two on the outside of the machine also wired to the TinyG control board.

### Limit Switch Alignment

The last physical devices to configure are the limit switches. The limit switches are designed to hit the machine and trigger just before the machine would collide with the housing.  It may be necessary to loosen the bolts, adjust the limit switches, and then tighten them again.  However, doing so will change the machine's zero-point thereby introducing an error.  This error could be avoided by re-tuning the code, but this is a lengthy and complex process.  Making these limit switches as precise as possible will greatly help the program function consistently.
