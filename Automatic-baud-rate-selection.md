# Introduction

Usually the baud rate for downloading the user programs is selected during the build process
and it is a fix value like 9600, 19200, 57600 or 115200. 
The maximum selectable baud rate depends on the clock rate of the AVR processor. 
Problems with the baud rate can be caused by a AVR operation without a stable clock source
or if you select a too high baud rate. 
If the download of a user program fail, you must build a new bootloader with a different lower
baud rate and retry the download of the user program.
Therefore it is a good idea to match the baud rate to a measured baud rate of the first character, 
that the PC send to the bootloader.
Fortunately, the first character that the program avrdude sends to the AVR is known, so that the baud rate can also be determined from the periods between signal changes.
For the time measurement of bit changes a 16 bit counter of the AVR is used.

#  How many bits of the first character can optiboot use for the baud time measurement?

You can choose between a group of 2, 4 or 9 bits. Usually you get the shortest bootloader code by selection of a 2 bit measurement.
The measurement of 9 bits starts with the begin of the start bit and end with the begin of the stop bit.
When we assume, that the measurement of the baud time has a inaccuracy due to the polling loop, the
resulting baud time accuracy will be greater with a larger number of bits. Unfortunately the highest
selection does not match to /8 clock prescaler of the AVR UART. So the 4 bit choice has
the most advantage like short program and stable measurement.
But you are free to select the measurement you prefer. All versions of measurement does the job.

# Which time base is used for the baud rate measurement?

Whenever a first bit change of the Rx pin is detected. a 16 bit counter of the AVR processor is started.
The first bit change should be the start bit of the serial transmission of course.
You can select, if the counter for the time measurement runs with the full clock rate or with a /8 prescaler.
With a /8 prescaler you can monitor a longer time, so that lower baud rates are detectable.
The full clock rate counter gives you a higher precision of measured time, but you should keep in mind, that the
real resolution is also given by the loop time of the polling loop.

# extra features of the time measurement

You can select a feature, that the baud time measurement is aborted at the maximum counter value or that the
period between different Rx bit changes is compared to each other to check the received character.
But what is to do, when any of this check fails? 
I see no better way as to retry the user program download, which can **not** be done with the optiboot program.
So these options are experimental and it is not recommended to use this options.
Especially the character check of the received need significant more flash space and
I did not find any advantage.

# selecting of features with the BAUD_RATE

All BAUD_RATE settings below 100 select a version of automatic baud rate adaption.

The following table give you a overview of the feature selection:

    BAUD_RATE | checked |time  | data
       Area   |   bits  |limit | check
    ----------+---------+------+-------
      10-19   |    9    |  -   |   -
      20-29   |    2    |  -   |   -
      30-39   |    4    |  -   |   -
      40-49   |    2    | yes  |   -
      50-59   |    4    | yes  |   -
      60-69   |    2    | yes  |  yes
      70-79   |    4    | yes  |  yes
      80-89   |    9    | yes  |  yes

So you can see, that the most interesting numbers are between 10 and 39, because 
the data check and time limit control is not very helpful.
A last digit of your selection between 0 and 4 selects a time counter with /8 prescaler,
a last digit of 5 to 9 selects a time counter at full clock speed.
For the operation with the **hardware UART** there is currently no difference between
a last digit selection between 0 and 4 or between 5 and 9.
This means, that a selection of 22 produces the same code as the selection of 24.
Your selection is recorded in plain text in the log of the optiboot creation.

# Automatic baud selection with software UART

Additional to the selections of the time measurement features you have further choices for
the delay loop used for the serial character generation.
The most important difference of choices is the use of a 8 bit or 16 bit loop counter.
The 8 bit loop counter gives you a finer resolution for better match of high baud rates.
With a 16-bit loop counter you can handle lower baud rates.
So I think, that the 8 bit loop is a better choice in most cases.

The following table gives you a summary for the selection with the last digit

    BAUD_RATE  | No. of cycles   | loop counter | Time measure |  Comment
    last digit | delay loop pass |      bits    |   resolution |
    -----------+-----------------+--------------+--------------+-----------------------------
      0        |   6 or 8        |      8       |    8/CLK     |  Slow calculation, 8 cycles only for 9 Bit
      1        |      10         |     16       |    8/CLK     |
      2        |       6         |      8       |    8/CLK     |  
      3        |      16         |     16       |    8/CLK     |  Increased number of cycles for a loop pass
      4        |       8         |      8       |    8/CLK     |  Increased number of cycles for a loop pass
      5        |      10         |     16       |    1/CLK     |  Slow calculation
      6        |       6         |      8       |    1/CLK     |  
      7        |      10         |     16       |    1/CLK     |
      8        |       8         |      8       |    1/CLK     |  Increased number of cycles for a loop pass
      9        |      16         |     16       |    1/CLK     |  Increased number of cycles for a loop pass

The selection with last digit 2 is the best choice with the CLK/8 counter measurement.
With the full clock counter measurement you should select a 6 as last digit for the BAUD_RATE. 

## Slow calculation note

For loops with a cycle time of 6 or 10 tics, no shift command can be used to calculate the number of cycles.
So we must use a divide operation instead. 
Because this type of command is missing in AVRs, a subtraction loop must be used here. 
With the slow version for this delay loop pass count calculation (last digit 0 and 5)
for the serial communication you get a shorter optiboot as with a accelerated version.
But note, that the risk is high, that the calculation for the number of loop passes is not finished
before the Stop-Bit transmission is done.
With this modes the transmission of the next Rx byte could have started before the receiver is prepared.
Probably you must modify your avrdude to use 2 stop bits for the TXD data to use this setting.
You can not solve the calculation time problem with a lower baud rate, because the calculation time grow 
with the longer baud period!

## Increased number of cycles note
 
The shortest software loop to generate a baud period is 6 clock tics.
This is different to the operation of the hardware UART, which can use only the /8 prescaler clock.
To make the software solution more simular to the hardware UART, the program loop can be extended to 8 cycles or 16 cycles.
With this setting allways the shift operation can be used for calculating the loop pass count.
That was especially interesting for my research, but you can still use it. 

# Best choice for automatic baud rate

You should select 32 or 36 as a good selection and look, if you can get a optiboot,
which match to 512 bytes. If there is no way to fit the 512 byte limit,
you can also try the 22 or 26 selection.
These numbers can be used for the hardware UART and the software UART emulation. 

 
 