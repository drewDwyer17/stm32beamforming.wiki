1. Setting up VS code for firmware development 
- git 
- gcc set up, path resolution, msys shell 
- makefile, rules.mk
- import libopencm3 as submodule 
- build libopencm3 
- build app binaries 


Outcomes. Linker .ld, .elf/.bin, successful compilaiton 

2. Setting up debug shell 
- import cortex debug 
- import svd file 
- downloads: gbd server, JLINK software installation 
- settings.json, launch.json, task.json 


3. Unit Test / Sign of life programming 
a. pin toggle

b. phase shifter SPI 
- command format 
- spi comm requirements, pin mapping with hardware schematics, PE448 datasheet
- unit testing and debugging comm

c. VGA spi
- command format 
- spi comm requirements, pin mapping, F0480 datasheet 
- unit testing 
- hardware bug resolution 

3. Outcomes of first phase 
- confirmation of successful communication with the phase shifter 
- confirmation of successful communication with the vga 
- communication with phase shifter and vga at the same time. 