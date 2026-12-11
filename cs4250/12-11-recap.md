
# Semester Recap

## Metal of Service

To Cooper, for starting a trash fire or something.

## Upcoming Stuff

- Assignments are complete except the final project
- Presentations next Friday at 9am
- Make sure to actually read the three project assignments on Inkfish

## Semester Recap

What did we do this semester?

- Learned a computer architecture (ISA = Instruction Set Architecture)
  - An assembly language (which implies a set of instructions, etc)
    - Registers
    - Rules for accessing memory
  - Hopefully some sort of standardized boot sequence
  - In addition to hardware interface, we specify stuff like
    Appliation Binary Interface which includes calling conventions

## ISA with no memory, just registers?

- Code registers
  - I think that's just memory
- Plan A: We've got 64k registers

## Our Dev Board

We had a specific system on a chip

- Our board should be readily available for $9.99 with good software support.
- A very similar board was available for $12.99

- Sophgo SG200x (2000 or 2002)
  - RISC-V (or maybe ARM sometimes) Dev Board
  - Main core and realtime core
    - 1GHz RISC-V with some caches
      - Run Linux
    - 700 MHz RISC-V with worse caches and no MMU
      - Runs RT stuff or Arduino
  - 512 MB of DRAM
  - Ethernet, Wifi, GPIO (stuff like I2C, PWM, etc)

## Did some labs with the dev board

- Build, boot image, connect to network
- I2C Display
- Blink an LED
- Mess with cache, pipeline
- Got really confused with NPU stuff
- Lots of work on project

Homework over winter break: Make your own compiler.

## Hardware Model for Computers

Simplest model:

- The CPU is the center of the computer
- RAM, IO, devices, etc connected through the CPU

Much better model

- The memory bus is the center of the computer
- Everything's connected to that

Most complicated simple model

- There are more busses (e.g. PCIe)

## Physical Memory Addresses

- Real hardware addresses
- Normal programs running on full operating systems can't
see physical addresses at all

## More stuff we hit

Boot sequence details:

- CPU starts executing code at a fixed physical memory address, which refers
to a hard-wired ROM
- A million handovers
- Linux executes pid 1 and we have virtual addresses

# Computer Architecture Stuff

## How CPUs work

- We did start at transistors
- We mostly worked with a five step CPU
  - Fetch, Decode (and read regs), Execute, Mem, Write Back

## Cache Details
