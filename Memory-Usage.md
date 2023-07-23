## General
  
| Module   | MCU           | RAM  | ROM   |
|----------|---------------|------|-------|
| teletype | AT32UC3B05123 | 96kb | 512kb |
| ansible  | AT32UC3B05123 | 96kb | 512kb |
| trilogy  | AT32UC3B0256  | 32kb | 256kb |

The address space is unified, so a 32-bit pointer can refer to a location in RAM or in ROM. The RAM starts at location 0x0, the ROM starts at 0x80000000 (2147483648).
  
Every loadable or allocatable output section has two addresses. The first is the VMA, or virtual memory address. This is the address the section will have when the output file is run. The second is the LMA, or load memory address. This is the address at which the section will be loaded. In most cases the two addresses will be the same. An example of when the LMA and VMA might be different is when a data section is loaded into ROM, and then copied into RAM when the program starts up. In this case, the ROM address would be the LMA and the RAM address would be the VMA.

## RAM

RAM usage is governed by the size of .data, .bss and .stack. These are the things we have control over. Any free RAM is allocated to the .heap, in effect this is how much free RAM you have (malloc use aside).

`.data` initialised data  
> This takes the form `int x = 10;` and is stored in .data in both ROM and RAM. ROM stores the initial values and is copied into RAM after the bootloader has run. Unfortunately the ROM address is not given in the output of avr32-size, use avr32-objdump for that.
    
`.bss` uninitialised data  
> This takes the form `int x;` and is stored in .bss in RAM only.
  
`.stack` the call stack  
> The size is set by the linker script, it may be changed by updating the linker variable __stack_size__, ideally by updating LDFLAGS in config.mk, e.g. `LDFLAGS = -Wl,-e,_trampoline,--defsym=__stack_size__=0x1000` for a 4096 byte stack. Current value used for teletype / ansible is 0x2000 (8kb).

`.heap` all unused RAM  
> By default all unused RAM is allocated to the heap for use with malloc and such.

## Measuring memory

overall sizes/addresses;

```
pr -w 85 -m -t \
   <(avr32-size -Ad teletype.elf) \
   <(avr32-size -Ax teletype.elf | cut -c 19-) \
| grep '^\..*' \
| grep -v '^.debug.*' \
| sort -k 3
```

VMA/LMA:

```
avr32-objdump -h teletype.elf
```

## Links
  
Sam Doshi "AVR32 RAM and ROM usage" https://samdoshi.com/post/2016/10/avr32-ram-and-rom-usage  
Thread discussion: https://llllllll.co/t/teletype-firmware-discussion/13961/102  
