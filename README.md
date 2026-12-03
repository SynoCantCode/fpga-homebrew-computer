# FPGA Computer

A computer I built from scratch on a Tang Nano 20K FPGA. The CPU, the graphics card and the operating system are all mine. The hardware is Verilog and the software is written in my own assembly language for my own CPU.

Still in progress.

![The computer at my desk: its own desktop on the screen, driven by the board](docs/images/desk-setup.jpg)

*The computer at my desk, running its own desktop on the monitor.*

![The running board: the Tang Nano 20K on a breadboard with its Ethernet module](docs/images/board-running.jpg)

*The board running: the Tang Nano 20K on a breadboard, with HDMI out and the Ethernet module on the right.*

## Documentation

- [Architecture document, version 0.7](docs/fpga-computer-architecture.pdf) (PDF): requirements, hardware diagrams, the memory map, the software and the assembler, with a clickable architecture map and photos of the computer inside

## What it has

Hardware

- 32-bit CPU with my own instruction set, over 120 instructions
- 8 MB of SDRAM with an instruction cache
- HDMI graphics card with text, 256 colour pixels, a mouse pointer and a blitter
- PS/2 keyboard and mouse, SD card, ethernet, a clock chip

Software

- kernel and shell
- FAT32 file system on the SD card
- network stack with DHCP, ping and a small browser
- window manager with a desktop, taskbar, icons and wallpapers
- apps: files, settings, clock, pong, browser, terminal
- Studio, for making app windows on the computer itself

## Folders

- hardware: the Verilog, split into cpu, graphics, memory, io, bus and top
- sw/os: boot ROM, kernel, shell, file system, network
- sw/apps: the desktop apps
- sw/graphics: window manager, drawing code, sprites and window designs
- sw/programs: the editor and some example programs

## Notes

I designed the OS, but a decent portion of its code was written by AI, as a proof of concept for a custom language. All of it is in my own assembly language, for the instruction set and assembler I made. It's still super cool to see how it's designed, so I recommend checking it out.

The assembler, test benches and build scripts are not in this repo, so it will not build straight from here.
