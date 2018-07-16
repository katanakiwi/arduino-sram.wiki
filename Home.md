Welcome to the arduino-sram wiki!

Enlightenment on BEP project files

Jasper van der Zandt
0744735
j.v.d.zandt@student.tue.nl
Arduino folder

The arduino has a setup part and a loop part.
In arduino_final.ino the setup function first adresses the locations of the PUF bits (HW adress 1024-1278). Then the serial port is opened.

The main function loop() checks what operation to perform. Each operation has its own functions to enroll a device, authenticate or change its ID.
Python code

Logger folder:
powerOff.sh and powerOn.sh are scripts for linux. They need to be executed with root privileges in order to work. The uhubctl program must be installed from (https://github.com/mvp/uhubctl). Note that uhubctl is a unix program and does not work on windows. Local permissions were changed in the sudoers file such that these particular scripts can be executed as root without entering a password.

.m files are used to generate the plots and data in the paper, as well as initial analysis of all the startup data.

temp.py and temp2.py are short scripts used to generate the long defines of HW adresses for the PUF values in the arduino.

scheme.py is the final program used for the demonstration.
It mirros the code on the arduino and also has an enroll, authenticate and change ID function.
	The Enroll_Device() function stores a new ID on an arduino and saves its PUF response as a file in the folder defined in the startup variables.
	The Authenticate() function checks for attached arduino’s. An ID is returned. ECC data is retrieved from file and send in parts to the arduino. The arduino returns a key which is matched against the key stored from the enrollment phase.
	The Open_Serial() function checks for attached arduino’s with the getArduinoLocatio() function and opens a link to the first one encountered.
	The Hex2bin() functions convert the returned data from the arduino to binary format.