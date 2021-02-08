# Requirements

The avr-assembler-optiboot package itself requires about 10 MByte disk space.
You can save space, if you remove the documentation path, which is not required for operation.
Also the ee_test directory path can be removed. This path is used for testing the functionality only
and is currently not well documented.
The operational path optiboot requires about 2 MByte with its subdirectories.
But you should know, that you can use the optiboot build process only, if
you have installed some packages.
 
# Required packages for Linux

Some packages must be installed before you can use the assembler optiboot version. 
* avrdude
* avr-libc
* binutils-avr
* gcc-avr
* make
* bash
* bash-completion
* grep
* bc

Probably some of these packages are already installed by your distribution or if you have previous 
installed the arduino package.
Linux systems with apt package manager can install all tools with one command line:

sudo apt install avrdude avr-libc binutils-avr gcc-avr make bash bash-completion grep bc

The bash-completion package only increases the ease of use.


# Packages only required for changes in the Documentation Path

* texlive-full
* xfig
* xfig-libs

# Requirements for Windows 10

The AVR programs are best supported by installing the **arduino package**.
You should install this package, if you didn't it before. 

Basic Windows 10 does not know the most of the required GNU tools, so you should look
for a extension with these tools.
You **need** the commands **bash, bc, cat, cut, echo, grep, make and tr**.

I found the cygwin64 package that meets all the requirements for this extension.
Cygwin uses a special installation programm, where you can select all of the required commands
and additional commands you like.

After installation of the packages, you have to extend your Windows10 **Path** variable
with the cygwin path (usually C:\cygwin64\bin\).
Of course the path to the executables of the arduino package should also be also
a part of the **Path** variable.
The entry for the arduino package is something like c:\Arduino\hardware\tools\avr\bin . 
With this change and a reboot you can use the cygwin tools from the normal Windows console.
You need not to start the cygwin terminal.
