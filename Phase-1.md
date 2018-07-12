# **Phase 1 -Setup Xilinux operating system environment**
***

## **Description:**
The first phase is about setting up the Xillinux operating system on the Zybo board using a microSD card. The typical setup requires Zybo board, microSD card, a monitor for displaying the game, USB keyboard and mouse and cables required for the connection. This includes a USB hub, a HDMI cable, 5V power adapter, and an ethernet connection. Once all the peripherals are connected and the board is powered up, we will be able to see the display on the monitor. We will also be needing an ethernet connection through which we will be able to download the required libraries on the OS for displaying the mouse pointer.

## **Hardware Implementation:**
For the implementation of hardware in phase one, we used Vivado through which we generated the bitstream required for the Operating system. Typical steps include downloading the boot partition kit for the Zybo and SD card image for Xillinux. Once these two files are generated we unzip them. There is a pre-defined project in the boot partition kit which we will be opening with vivado. Once the project is opened open the block design and check whether all the ip’s required for the project are included or if not add those ip’s. The ip’s that we need are XillyVga, Xillybus_lite and Xillybus_ip. Once all ip’s are included we generate the bitstream. We will be loading the image to the SD card and the steps for loading the image and bitstream will be presented in detail in the theory section.

## **Software Implementation:**
Once the bitstream is generated using Vivado, we will be loading that bitstream in the microSD card. For loading the bitstream on the SD card we will be needing Win32 Disk imager software. Once loading the image to the sd card is finished, we will add the bitstream file to that sd card. Finally, we need two boot files on the microSD to load the image. They are boot.bin and devicetree.dtb. Once all the four files are on the SD card, we can mount it on the Zybo board.
Outcome:
We mount the microSD on the zybo board, and make sure all the peripherals required for the project are connected. Now power on the monitor and the board. Once the board is powered up, sequence of steps should run on the screen after which we type startx command in the terminal to load the GUI. Once it is done, we will be able to see the command line module on the display through which we will be installing the libraries required for achieving the desired goal.
