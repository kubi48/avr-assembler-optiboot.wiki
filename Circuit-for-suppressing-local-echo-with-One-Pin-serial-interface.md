# Adapter board for suppression of local echoes when the serial interface is operated on one pin. 

Here we see two suggestions for suppressing echoes from TXD to RXD with the bootloader One-Pin operation.
You can configure this optiboot version to use only one Pin for transmitting data (Tx) and receiving data (Rx).
Of course this special mode is only possible with the software UART mode without use of a build-in serial interface.
You can choose this special mode by selecting the same Pin with the UART_TX and UART_RX parameter at a make call 
to build a optiboot bootloader.
Usually the program avrdude is used to load the user program data to the AVR target.
The serial interface is used only in half-duplex mode by the protocol used with avrdude.
So at the same time only one side is talking and the other side is listening.
But the serial interface of the PC (usually a USB-serial converter) supports also the full duplex operation with no selection of a half duplex mode. So the transmitted data from the PC is also monitored by the own serial receiver.
This property disrupts the protocol flow and no data can be transferred.
I don't know of any way to get avrdude to ignore these echoes.

The first figure shows a circuit for a interface module to enable the One-Pin operation.

![](https://raw.githubusercontent.com/kubi48/avr-assembler-optiboot/main/Documentation/FIG/OneWire_min.svg)

The data send by the PC side are passed on to the AVR via the 1k resistor. The AVR pin is in input mode at this time. When the AVR sends the answer, the TXD level of the PC is in the idle state, i.e. 5V. The 1k resistor then serves as a pull-up resistor for the Tx function of the AVR, which only activates the 0V level. Both circuits shown forward the 0V data of the AVR with a slight delay via the CMOS gates to the RX pin of the PC. If the PC itself sends the 0V level, the feedback of the 0 level to the RXD pin of the PC is prevented either via the second NAND gate input (pin 6) or via the diodes of the second circuit. So that no impulses get through to the switching edges, the 0V level is only slightly delayed the first time it is switched and the return to the 5V level is delayed significantly longer. The 0V delay must be smaller than the gate delay of the first NAND gate. In the second circuit, a diode blocks the 0V signal directly, the second diode blocks the 0V signal delayed by two inverters and an additional RC element. This enables the unchanged avrdude to be operated.
It is strongly recommended to use a reset signal derived from the CTS signal to start the bootloader at the right time.

The second figure shows a alternative circuit for a interface module. Please note, that the circuits can be used with any bootloader, which is able to operate with one Tx/Rx pin.

![](https://raw.githubusercontent.com/kubi48/avr-assembler-optiboot/main/Documentation/FIG/OneWire2_min.svg)

# External test of the circuit

I believe, that it is easy to build a interface module at a breadboard with any of both circuits.
But I would recommend you test the circuit before using it. 
You can test your circuit by connecting the 5V power and a square wave signal generator to TXD.
One possibility is to use the serial interface of your PC as signal generator.
Simply send the U character in a loop to your serial interface to get a signal near to square wave. 
A USB-serial converter can also provide the 5V supply voltage for the adapter board. 
You should check, that the RXD signal stay stable at **high** signal level in this condition.
The best way to check the RXD signal is a oscilloscope, but you can check the RXD signal
also with a counter. 
Another way to check the RXD signal is a bright LED and a serial 1k resistor connected to VCC and RXD.
The LED should stay dark with the square wave signal at TXD.
You can test the other transfer direction with a square wave test signal at Tx/Rx.
With this test condition you should get a square wave signal at the RXD pin.
Please note, that you need a stable high level signal at TXD to build a pull-up resistor, if you use a 
open collector signal generator at the Tx/Rx pin.
