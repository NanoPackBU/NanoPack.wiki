## Setup

Prior to operating NanoPack for the first time, set up must be completed. To complete set up, simply run NanoPack for the first time. This will show a page that asks for the path to the activate.bat script for your installation of Anaconda. Once this path has been provided, pressing continue will finish the set up process and load the main page of the program. Once this process has been completed, you will not need to repeat it unless you use a different computer. 

## Normal operations

Once NanoPack is fully set up and operational, getting started with the packing process is quite simple. Please ensure the lights in the room are on to ensure NanoPack can take pictures of the chips. On the bed of the machine, you will see a space labeled "traveler" and a space labeled "clamshells." Please place the traveler and a sufficient number of clamshells in their respective sections in NanoPack. Both the traveler and clamshell should be oriented in the same direction (facing the user). Once this is done, you are ready to begin packing.

In order to start the packing process, simply run the NanoPack.exe file. From there, you will see a user interface with some different options. The only necessary steps to initiate packing are to:
1. Upload CSV 
2. Initiate packing

Once these steps have been completed, NanoPack will begin packing chips. Lastly, you will receive a message on the user interface stating that the program exited with the exit code, "NormalExit."

## Abnormal Operations

In the event that NanoPack cannot find the specified chip in the location specified by the chip location .csv file, it will scan the entire traveler to look for it. If it cannot find the chip anywhere on the traveler, it will simply skip this specific chip and continue on with the operation of the machine. The user will be notified at the end of any missing chips. Any chips in the traveler that are not in the .csv will simply be left in the traveler. We recommend that if any leftover chips are still in the traveler after operation, that they be moved to their proper clamshell by hand. In the event that this occurs, you will receive a different exit codes in the user interface other than "NormalExit." These exit codes specify why the machine did not run properly, e.g., "TooFewClamshells," "TravelerNotFound."

## Safety Issues

Although NanoPack does not move with enough force to cause serious bodily injury, we still recommend that you do not place any body parts in or above the operating bed once packing has begun. It is only safe to retrieve the empty traveler and filled clamshells once you have received a message on the UI stating that packing is complete.