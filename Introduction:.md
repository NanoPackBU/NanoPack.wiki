# Problem: 

In the field of bioscience, there is a demand for precise,
portable cell imaging technologies. Our client, **NanoView BioSciencesTM**, has developed a proprietary imaging technology that allows labs either to take in-house samples and then
process them with the help of a specialized machine, or send
them to NanoView for analysis. This imaging process involves
placing the desired biological medium onto a specialized
silicon chip and then inserting the chip into the machine for
analysis. The machine is capable of detecting exosomes as
small as 50 nanometers and can identify up to 5 separate
biomarkers on the sample using fluorescent light and dye.
This technology allows _NanoView_ to command a competitive
advantage in their field. Hence, the company must expand
production in the future.

Currently, _NanoView_ is experiencing a manufacturing bottleneck. To get the product to the market more efficiently,
_NanoView_ started off doing most of their production by
hand. As they have grown, they have attempted to increase
throughput at each step in their production line. To decrease
bottlenecks, they have decided to have a central tray that
carries chips between manufacturing processes, called the
traveler. The manufacturing processes are conducive to this
model as many of them involve scanning the chips or coating
the chips (here the chips do not need to be removed from
the tray). The final processes in the manufacturing of
the silicon chips is packaging these chips for the
customer. This step is a bottleneck for the company which
our project aims to alleviate. Currently, chips are pulled from
the tray by hand, checked visually against a spreadsheet, and
then placed in their corresponding packaging. This process is
vulnerable to human error, ties up employees on menial tasks,
may damage the chips, and, most importantly, is slow. 
# Our Solution 
We aim to automate the final packing step, thereby increasing the speed
at which the step is performed. To automate this process we will provide NanoView with
two things: a packaging machine and a software program. The
packaging machine will be a CNC-style device capable of
moving along three axes. Fitted to the end of the moving arm
will be a tweezer-like actuator, which will be used to transport
the chips. Attached to the machine will be two cameras, one
to capture a broad view of the entire device and one attached
to the arm to capture the chip number at a given point in
time. The images that these cameras take will allow us to use computer vision to capture,
in real-time, the chip numbers, the positions of the chips, traveler, clamshell, and arm. The
software program will provide the user with the ability to start
the packing, monitor the machines status, detect errors in the packaging process, and
terminate it if need be. The software package will be portable
so that it can be installed on any Windows device.
With our system, the lab technicians will be able to insert
a full traveler and empty open clamshells, open the software
package, load a CSV with the chip information, and begin
packing. This will allow NanoView to pack with far greater
efficiency. In addition, should the machine detect
discrepancies between the chip numbers and the CSV, it will
alert the user. In this way, we provide NanoView automated
packing and error detection for a part of their manufacturing
process.