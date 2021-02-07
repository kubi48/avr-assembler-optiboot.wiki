# Adapter board for suppression of local echoes when the serial interface is operated on one pin. 

Here we see two suggestions for suppressing echoes from TXD to RXD with the bootloader One-Pin operation.
You can configure this optiboot version to use only one Pin for transmitting data (TX) and receiving data (RX).
Of course this special mode is only possible with the software UART mode without use of a build-in serial interface.
You can choose this special mode by selecting the same Pin with the UART_TX and UART_RX parameter at a make call.
Usually the program avrdude is used to load the user program data to the AVR target.
The serial interface is used only in half-duplex mode by the protocol used with avrdude.
So at the same time only one side is talking and the other side is listening.
But the serial interface of the PC (usually a USB-serial converter) supports also the full duplex operation with no selection of a half duplex mode. So the transmitted data from the PC is also monitored by the own serial receiver.
This property disrupts the protocol flow and no data can be transferred.

The first figure shows a circuit for a interface module to enable the One-Pin operation.

![](https://raw.githubusercontent.com/kubi48/avr-assembler-optiboot/main/Documentation/FIG/OneWire_min.svg)

The data send by the PC side are passed on to the AVR via the 1k resistor. The AVR pin is in input mode at this time. When the AVR sends the answer, the TX level of the PC is in the idle state, i.e. 5V. The 1k resistor then serves as a pull-up resistor for the TX function of the AVR, which only activates the 0V level. Both circuits shown forward the 0V data of the AVR with a slight delay via the CMOS gates to the RX pin of the PC. If the PC itself sends the 0V level, the feedback of the 0 level to the RX pin of the PC is prevented either via the second NAND gate input (pin 6) or via the diodes of the second circuit. So that no impulses get through to the switching edges, the 0V level is only slightly delayed the first time it is switched and the return to the 5V level is delayed significantly longer. The 0V delay must be smaller than the gate delay of the first NAND gate. In the second circuit, a diode blocks the 0V signal directly, the second diode blocks the 0V signal delayed by two inverters and an additional RC element. This enables the unchanged avrdude to be operated.
It is strongly recommended to use a reset signal derived from the CTS signal to start the bootloader at the right time.

The second figure shows a alternative circuit for a interface module.

![](https://raw.githubusercontent.com/kubi48/avr-assembler-optiboot/main/Documentation/FIG/OneWire2_min.svg)

I believe, that it is easy to build a interface module at a breadboard with any of both circuits.