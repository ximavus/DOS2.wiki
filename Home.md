# Welcome to the DOS2 wiki!
The DOS2 OS is very minimalistic because its a bootsector OS.<br/>Which means all of the code and data is stored in 512-bytes.
<br/>This is a big limitation but not as much as many people think, there are people that made boot sector OSes which can do much much more.<br/>But because I'm new to osdev while writing this it is gonna be minimalistic for now.<br/>
Commands:

`help`: prints a list of commands to the console

`echo`: prints the text that is given as an argument

`cls`: clears the console

`ver`: prints the version of the OS (0.3 while writing this)

`graph`: switches to VGA mode 0x13 and prints a image based on the ticks since midnight (given by BIOS interrupt 0x1A with ax=0)

`desc`: prints a minimalistic description

`quit`: turns off the computer