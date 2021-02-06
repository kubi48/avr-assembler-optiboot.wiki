Welcome to the avr-assembler-optiboot wiki!
# Introduction
The optiboot bootloader was developed with C language by Peter Knight and Bill Westfield. Version 6.2 was used as the basis for the revised assembler version described here. The optiboot bootloader was not completely redeveloped, but merely optimized and further developed. Parts of the STK500 communication protocol published in the AVR061 documentation by Atmel are used. The complete program was rewritten in the AVR assembly language and the generation of the .hex file was moved to a bash shell script. The program length is automatically processed further and the start address of the bootloader and the fuses of the ATmega are set accordingly. The aim for this step was mainly to get a bootloader that fits into 512 byte flash memory even if the ability to write to EEprom is integrated. A complete description of the investigations and the methods used can be found in German in the subdirectory Documentation/german and in English in the directory Documentation/english with the file name bootloader.pdf

# Properties of the assembler version of optiboot 
In order to avoid many pitfalls when creating an executable boot loader, the creation of the boot loader file has been largely automated. In addition, settings are also checked and generation is aborted with a corresponding error message if, for example, the selected operating frequency (AVR_FREQ) does not match the options for the clock set with the fuses (CKSEL, CKDIV8). Receipt of program data for optiboot is currently only possible via a serial interface. 

Here are some of the capabilities of the optiboot program 

* Supports a large number of AVRs, almost all have been tested for function. 
* Supports loading data into the EEprom memory.
* In most cases it fits in 512 bytes of flash memory.
* The program size is adapted and the necessary fuses are changed automatically. 
* The start address, which depends on the program size and the AVR model, is calculated automatically and displayed on the screen. 
* Can emulate the serial interface via software. This means that ATtiny processors without UART are also supported. In addition, the TX and RX pins for SOFT_UART can be freely selected. l serial interfaces available with the respective AVR processor can be freely selected. The first UART is always used as standard. 
* With the SOFT_UART solution, serial communication can also be done via just one AVR pin.
* Can adjust the baud rate automatically. The baud time is measured from the first received data byte. Different methods of baud time measurement can be selected. If the optiboot configured in this way should still fit in 512 byte flash, the LED blink function must be deselected at the program start. 
* Can also be used for AVRs without bootloader support. This VIRTUAL_BOOT_PARTITION capability can of course also be used for AVRs that have bootloader support. The optiboot program becomes larger, but can then start on any flash memory page. 
* Makes a connected LED flash three times by default (LED_START_FLASHES=3). If serial data arrives, however, the flashing is stopped immediately. 
* Instead of the LED flashing at start-up, you can also let the LED light up when waiting for serial data (LED_DATA_FLASH=1). Continuous lighting of the LED can also be selected with LED_DATA_FLASH=4. The LED only goes out after the watchdog reset.
* The length of the generated program only depends on the selected AVR processor and the selected options. The version of the avr-gcc compiler does not matter if the assembler sources are used. This makes a subsequent check (verification) of the installed bootloader easier, even with a different PC. 
* Supports the adjustment of the oscillator frequency for the AVR internal RC oscillator. This enables the use of a bootloader with a fixed baud rate even in problem cases. 
* The loading of the optiboot program into the respective AVR processor can be done automatically with the avrdude program and a connected ISP programmer. All you need to do is enter ISP=1 when you call make. The alternative entry ISP=2 would cause a verification with avrdude. With ISP=3, the entire program memory (Flash) of the connected AVR is read out and with ISP=4, the entire EEprom memory of the connected AVR is read out.

The following capabilities apply only to the bootloader manufacturing process: 
* Customized C sources can also be used to generate the optiboot bootloader. Most functions are also possible here. Of course the generated optiboot program will be bigger! 
* The scope of the screen output when generating optiboot can be changed with the VerboseLev system variable. The value can be between 1 and 4, with 2 as default. 
* The screen output can be made more colorful with the WITH_COLORS=1 system variable. With WITH_COLORS=2, pure text is output.
* The generation of the optiboot program is controlled in a bash script file, whereby the text file avr_params.def provides the necessary data for all supported AVR processors. This avr_params.def file also defines standard values for the fuses, operating frequency and baud rate for each supported processor. 
* The script file can find pin assignments available for the respective processors in the avr_pins directory in a suitable file. If necessary, standard values for the pins used by SOFT_UART and for the LED are also found here.
* The generation of the optiboot program runs under Linux with installed avr packages. Generation under Windows 10 is possible if, in addition to the Arduino package, program packages are installed that provide the programs required for generation such as bash, bc, echo and others. I checked the Cygwin64 package on a Windows10 laptop with a previously installed Arduino package. 
* The selected parameters with program creation are recorded both at the end of an .lst file and in a .log file.
