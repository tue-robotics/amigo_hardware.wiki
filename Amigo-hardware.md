#Amigo hardware#
Low lever control software. Directories src, launch, include

Before the Amigo hardware can be controlled, the software must be aware of it. This is realized by means of a number of .launch files. These files, in the launch directory, establish a connection between the Beckhoff/EtherCAT I/O system and the Orocos control layer for the respective piece of hardware. Basically, these are configuration files for AMIGO's controllers.

The launchfiles relate to the SOEM EtherCAT master, the base, spindle, left arm, right arm, head and the RGB lights.
