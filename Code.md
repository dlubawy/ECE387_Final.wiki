## Source Code

For this project I was having problems getting a proper transmission with OOK modulation which I blamed on myself for setting up the registers wrong and my poor knowledge in radio usage. So in order to get the settings right, I searched online for a better base code and found [this](https://github.com/texane/castoplug).

## Changes to Source

The first change I did was adding a Makefile to the src as the original used a shell script and it was easier to get the Makefile setup with my computer: [Makefile](https://github.com/dlubawy/ECE387_Final/blob/3c592c4a80fc85eada7782d72adc9f63b025b88a/src/rfm22/Makefile)

The next change I made was setting up the code for use with an Arduino Uno instead of the original source's chip. I also needed to change the OOK code that will be transmitted to the outlet: [Code Diff](https://github.com/dlubawy/ECE387_Final/commit/3c592c4a80fc85eada7782d72adc9f63b025b88a#diff-67cc3c50913ec4c39c4e30a81ed38267)

After that came the changes to the code for getting the signal sent when I desired the signal to be sent. I also added some uart printing so I could debug things with a terminal running: [Code Diff](https://github.com/dlubawy/ECE387_Final/commit/3c592c4a80fc85eada7782d72adc9f63b025b88a#diff-99fd07871714c27ef804dd64da93ec4b)

The [uart.c](https://github.com/dlubawy/ECE387_Final/blob/master/src/rfm22/uart.c) and [uart.h](https://github.com/dlubawy/ECE387_Final/blob/master/src/rfm22/uart.h) files were added for extra functionality similar to my Makefile.