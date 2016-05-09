##Download
To download the code, you need to have git installed. Then use: `git clone https://github.com/dlubawy/ECE387_Final`

##Compile and Run
Ensure you have make, gcc, avr-gcc, and avrdude installed. Also, in it's current form this only works for Arduino Uno, but it can work with others with some minor changes.

Change directory to the code: `cd ECE387_Final/src/rfm22/`.

Use an editor to change the Makefile for your library locations and com port.

Then compile using: `make`

To program the board use: `make program`

##Editing the code
You will need to make changes to the OOK code found in castoplug.c in order to get the code working for your own outlet. This code can be found with the RFM22 as a receiver or using another radio such as an RTL-SDR. I personally used an [RTL-SDR](http://www.rtl-sdr.com/) with two programs: [ook-decoder](https://github.com/jimstudt/ook-decoder) and [rtl_433](https://github.com/merbanan/rtl_433). You may also want to make changes to the main.c file for different usages.