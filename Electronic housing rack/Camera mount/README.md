# Juneer 2021 Front camera part documentation

# Inner frame
The documentation of the inner frame of JUNEER 2021 AUV 'Celestial Ocean' is divided into five parts:
* Introduction of the inner frame of the AUV
* Description of each part
* Difficulties
* User experience follow-up and discussion
* Future improvements

<HR>

<B><U>Introduction of the inner frame of the AUV</U></B>
The inner frame of the AUV is divided into two parts:
1. Front camera part
    - Rotating mechanism
3. Main part
    - Rail mechanism
    - PCB and battery holder
    - Bottom CSI camera mount

<HR>

<B><U>Description of each part</U></B>
1. Front camera part
* After consulting the CE team, they want the stereo camera to have a rotating mechanism with it
* A separate front camera mount needs to be designed in order to hold the 180-degree servo motor, gears, and front camera mount
    * After consulting both the CE team and the EE team, they both agree that the front camera can be placed permanently in the AUV
    * After the completion and implementation of the front camera system, members even can take out the front camera directly by disassembling the hemisphere in the front, which is convenient for the CE team to test the front camera only
* ![](https://i.imgur.com/lBwxqey.png)
	Figure 1. The purple part is the front camera system

2. Main part
* The main part is used to hold several things
    * Motherboard
    * Battery
    * Bottom CIS camera
* A rail mechanism is deployed in order to have a more convenient debugging and disassembling
    * A pair of 8-inch rails are being used
    * The rail requires two rings (with the same inner diameter as the acrylic tube to support and be held inside the tube
    * ![](https://i.imgur.com/SmODHxC.png)
        Figure 2. The pink part is the rail mechanism
* PCB and battery holder are combined into one mount
    * Two 8mm acrylic board is added to make the PCB placed higher and give spaces for the EE team to design their PCB with bottom space
    * Several M3 holes are given on each side in order to give convenience to the EE team to make holes on their PCBs based on their design
    * A thin layer is designed to separate the battery and the motherboard
    * M3 holes are given in the back of the PCB and battery holder for installing the magic tape to hold the battery
    * ![](https://i.imgur.com/q7l0KsO.png)
        Figure 3a. The green part is the PCB and battery holder
* The bottom camera is separated from the PCB and battery holder to facilitate 3D printing
    * ![](https://i.imgur.com/I59ktdt.png)
    Figure 3b. The front part is the bottom camera mount
    * Several M3 holes are given in the front for the CE team to choose which height is the best for the bottom camera
    * Several M2 holes are given on the bottom camera mount for the CE team to choose which position is the best for the bottom camera

<HR>

<B><U>Difficulties</U></B>
* Rail mechanism
    * Nuts must be used to hold the M4 screws on the rail mounts
        * After prototype testing, nuts will be loosened after moving the rail a few times
    * Anti-loose nuts are used
        * After prototype testing, anti-loose nuts did fit our needs. However, they are too thick
    * Anti-loose nuts need to undergo machining to reduce the thickness
        * Anti-loose nuts will be heated during the process and make the holes on the 3D printed rail mount melted
        * Surprisingly screw threads are made after the process
        * Normal nuts can then be applied
    * Thread locker is used for the screws and normal nuts
        * Make the normal nuts anti-loose
        * IT WORKS !!!
    * Learned from the experience of the senior, 3D printing will easily be melted under the bright sunlight
        * We would like to have customized aluminum CNC for the rail mount with thread holes
        * Too expensive (RMB 1350)
        * Luckily the weather in Singapore is not that good during SAUVC :)

<HR>

<B><U>User experience follow-up and discussion</U></B>
1. Front camera mount
    * So far so good

2. Rail mechanism
    * Only 10 cm of the motherboard is outside when pulling the rail out
    * Is quite a little, hope can have more parts is outside
    * A pair of 8-inch 3-section rails can be used

3. PCB and battery holder
    * Is quite hard to debug the bottom part
    * Although already consult Andy about this problem and he said the bottom layer is for power conversion usage and will not have a problem and needs to debug frequently
    * But still .......
    * Maybe can try separating the PCB and battery holder

4. The connection between the front camera part and the motherboard
    * Ideally is to use spring wires (10cm-40cm) to connect both parts
    * But the designer forgot to give space to hold the spring wires and lack of testing the mechanism
    * Lastly, the team just uses jumping wires to connect and needs to be careful when pushing the rail to avoid the wires blocking the bottom camera
    * AJ advocated a design for connection
        * Add some female/male connectors on the camera board
        * When the rail is pushed, plugs from both sides can be connected accordingly
        * When the rail is pulled, plugs from both sides will be disconnected accordingly

<HR>

<B><U>Future improvements for Celestial Ocean 1.0</U></B>
* Try to use a pair of 8-inch 3-section rails
* Make good use of the spaces beside both sides of the battery mount
* Separate the PCB and battery holder
* Design a better connecting mechanism between the front part and the main part