---
layout: post
title: "A test bench for DDR work on the Radxa ROCK 4D"
date: 2026-09-11 21:15:00 +0000
---

There are many RK3576 boards on the market. The first one I got is a
[Radxa ROCK 4D](https://radxa.com/products/rock4/4d), and this post is about how I turned it into a test bench: a
board I can load code into, watch, debug and reset without touching it.

It suits this work for two reasons. Radxa publishes the
[schematic](https://dl.radxa.com/rock4/4d/docs/hw/Radxa_ROCK_4D_SCH_V1.12.pdf), so I can check every pin I connect
to. And it has a Maskrom button and a serial console on the 40-pin header.

## What is on my board

My ROCK 4D has 4 GB of LPDDR5 soldered on. Storage is a small SPI flash on the board and a microSD slot. There is
no eMMC on mine.

The SPI flash holds the first boot stages: Rockchip's DDR trainer (the closed binary I want to replace) and U-Boot
SPL behind it. So the board starts by itself and prints something even with no SD card in. The operating system
lives on the SD card.

## The first thing I did: read the boot log

I connected a 3.3 V USB-UART adapter to the 40-pin header J19 and opened it at 1500000 baud, the Rockchip
default:

| Header pin | Signal | Adapter |
|---|---|---|
| 8 | UART0 TX | RX |
| 10 | UART0 RX | TX |
| 6 | ground | ground |

This is what my board prints after power-on, before I changed anything:

```
DDR 9071d8ccd4 wesley.yao 25/06/26-19:42:11,fwver: v1.10
ch0 ttot6
ch1 ttot6
ch0 ttot7
LPDDR5, 2736MHz
channel[0] BW=16 Col=10 Bk=16 CS0 Row=16 CS=1 Die BW=16 Size=2048MB
ch1 ttot7
channel[1] BW=16 Col=10 Bk=16 CS0 Row=16 CS=1 Die BW=16 Size=2048MB
Manufacturer ID:0x6
CH0 RX Vref:26.1%, RX DQS Vref:31.2%, TX Vref:21.0%,0.0%
DQ roc:
p5 n4, p0 n0, p2 n1, p1 n0, p5 n0, p7 n0, p4 n0, p0 n0, p2 n0,
p2 n1, p7 n0, p0 n0, p1 n0, p5 n0, p4 n7, p6 n1, p6 n0, p1 n0,
DQ rds:l0 l0 l0 l0 l0 h1 l0 l0
, l0 l0 l0 l0 l0 l0 l0 l0
DQS roc: p3, n0, p1, n0
CH1 RX Vref:26.1%, RX DQS Vref:28.8%, TX Vref:23.0%,0.0%
...
stride=0x3, ddr_config=0x2
hash bank_mask0-3 0x0 0x2100 0x44200 0x88400, rank_mask0 0x0
change to F1: 534MHz
ch0 ttot6
ch1 ttot6
change to F2: 1320MHz
ch0 ttot8
ch1 ttot8
change to F3: 1968MHz
ch0 ttot6
ch1 ttot6
change to F0: 2736MHz
ch0 ttot7
ch1 ttot7
U-Boot SPL 2026.01-g0738d2bc0c63 (Feb 02 2026 - 15:47:07 +0100)
Trying to boot from SPI
```

Everything above the `U-Boot SPL` line comes from the DDR trainer in the SPI flash. It is the only description of
itself that the trainer gives, so I read it line by line:

- **Version.** My flash has trainer v1.10. `rkbin` has newer ones.
- **Memory found.** LPDDR5 at 2736 MHz. Two channels, each 16 bits wide with one chip select (`CS=1`), 16 row and
  10 column address bits, built from 16-bit dies, 2048 MB per channel.
- **Manufacturer ID 0x6.** This is mode register 5 of the memory. 6 is SK hynix.
- **Per-channel results.** Reference voltages for reading (`RX Vref`, `RX DQS Vref`) and writing (`TX Vref`), then
  three tables with one entry per data line (`DQ roc`, `DQ rds`, `DQS roc`). The values differ between the two
  channels, so they are measured, not constants.
- **Address map.** `stride`, `ddr_config` and the bank masks describe how the two channels are combined into one
  address space.
- **Four frequencies.** After training at 2736 MHz the trainer visits 534, 1320 and 1968 MHz and comes back. These
  look like set points for changing the memory speed later, at run time.
- **`ttot`.** Printed once per channel at every step. I don't know yet what it counts.

After that the trainer hands over to U-Boot SPL, also from the SPI flash. On my board SPL then rejects one
firmware segment in the flash with a hash error and continues from the SD card. I haven't looked into why. It
doesn't matter for this work, because I am not going to boot from the flash.

This log fooled me at first. I read the console through `ser2net` with a plain TCP client, and the whole
DDR section was missing. I decided the trainer printed nothing. It does: `ser2net` opened the serial port about
four seconds after my client connected, because it was waiting for telnet negotiation, and by then the trainer
was done. Now I read the serial device directly.

## Loading my own code: Maskrom

I don't want to write anything to the SPI flash or the SD card. A broken DDR trainer in the flash means a board
that doesn't start. The RK3576 boot ROM has a better way: Maskrom mode, where it waits on USB and takes code
straight into RAM.

To get there I hold the Maskrom button while the board powers up. On the schematic the button (SW2) pulls
`SARADC_VIN0_BOOT` to ground through 22 Ω. The boot ROM reads that input at reset to choose where to boot from.

The download port is the upper USB 3.0 Type-A socket, so I need an A-to-A cable. The USB-C socket is power only.
With the cable in and the board in Maskrom, the PC sees it:

```
$ rkdeveloptool ld
DevNo=1	Vid=0x2207,Pid=0x350e,LocationID=101	Maskrom
```

In this mode the boot ROM takes two pieces of code, known by their USB request numbers:

- **0x471** goes into the on-chip SRAM and is started at once. There is no DRAM yet. This is the DDR trainer's
  slot. When the code returns, the boot ROM asks for the next piece.
- **0x472** goes into DRAM and is started. Normally this is U-Boot SPL, and a whole system can follow from there,
  all of it in RAM.

`rkdeveloptool db loader.bin` sends both from one "loader" file. So testing a DDR trainer is simple: I build a
loader with my trainer as the 0x471 part, send it, and read the console. After a power cycle nothing is left of
it.

Two things I learned by getting them wrong:

- **One upload per power cycle.** After the 0x471 code has returned, the boot ROM only accepts 0x472. When I sent
  0x471 again, the tool hung. Every test needs a fresh Maskrom entry.
- **The cable powers the board.** With a normal A-to-A cable the PC feeds 5 V into the board, and switching the
  power off no longer switches the board off. I cut the 5 V wire in the cable.

## Getting JTAG: it is in the SD card slot

A console only shows what the code decides to print. To see where it is stuck, or what it wrote to a register, I
need a debugger. The RK3576 has an ARM debug port (SWD, the two-wire form of JTAG), but the ROCK 4D has no debug
header. The pins are shared with the SD card interface, so to get access I have to connect to the microSD slot:

| microSD contact | SD signal | Debug signal |
|---|---|---|
| 1 | DAT2 | SWCLK (`JTAG_TCK_M0` on the schematic) |
| 2 | DAT3 | SWDIO (`JTAG_TMS_M0`) |
| 6 | VSS | ground |

The SD card has to come out, and the card-detect contact has to stay open: with a card detected, the pins belong
to the SD controller. The schematic shows a second routing of the same debug signals, but it lands on the console
pins, and I need the console more.

This has a consequence I had to accept. With the debugger connected there is no SD card, so there is no operating
system on the board. Everything I run, Linux included, has to be loaded into RAM over USB.

My adapter is an FT2232H board. I use its channel B: BD0 drives SWCLK, BD1 drives SWDIO through a resistor (820 Ω
on my board), and BD2 reads SWDIO back. I have not measured the voltage on the SD pins with no card in. The
adapter is a 3.3 V one and it works.

This OpenOCD configuration connects to core 0 while the board sits in Maskrom:

```
adapter driver ftdi
adapter usb vid_pid 0x0403 0x6010
ftdi channel 1
ftdi layout_init 0x0000 0x000b
ftdi layout_signal SWD_EN -data 0
ftdi layout_signal SWDIO_OE -data 0
transport select swd
adapter speed 1000
swd newdap rk cpu -expected-id 0x2ba01477
dap create rk.dap -tap rk.cpu
target create rk.apb mem_ap -dap rk.dap -ap-num 0
cti create cti0 -dap rk.dap -baseaddr 0x81018000 -ap-num 0
target create core0 aarch64 -dap rk.dap -coreid 0 -cti cti0 -dbgbase 0x81010000
```

When I type `halt`, core 0 stops inside the boot ROM, in AArch64 at EL3 with the MMU and caches off. That is
exactly the state a DDR trainer starts in.

One warning about OpenOCD. The 0.12.0 release packaged by my Linux distribution connected and halted the core,
but gave me wrong values for some CPU registers. I built OpenOCD from git instead, and that works. The
configuration above is written for the git version; the release spells two of the options differently.

## Hands off: relays

Holding a button and replugging power is fine ten times. I expect to do it thousands of times, and I want to do
it from another room. So the buttons and the power went onto relays, switched by a small microcontroller board
that takes commands over a serial port:

| Relay | Wired to | Effect when pulled |
|---|---|---|
| Power | 5 V into the USB-C socket | board off |
| Maskrom | across the Maskrom button (SW2) | button held |
| Power key | across the power button (SW1) | button held |

Entering Maskrom is now a script: pull the Maskrom relay, cut power for two seconds, restore it, release the
button two seconds later.

A Linux PC next to the board runs everything, and I log in to it over SSH. This is the whole bench:

![Test bench wiring for the ROCK 4D]({{ '/assets/img/rock4d-bench.svg' | relative_url }})

The Ethernet cable is not needed for DDR tests. It is there for the day Linux runs on my own trainer, so I can log
in and start a memory stress test.

## One test run

```
capture the console to a file, in the background
relays: Maskrom entry
rkdeveloptool db loader.bin
wait for the expected line in the capture, or a timeout
relays: power off
```

The order matters. The trainer prints within milliseconds of the upload, so the capture has to be running before
the relays move. And only one program may read the serial port: two readers each get part of the bytes.

A run of a trainer alone takes well under a minute. Nobody touches the board, and a build that hangs the SoC
costs me nothing but the timeout.

## Parts

- Radxa ROCK 4D and a 5 V supply
- Linux PC
- USB-UART adapter, 3.3 V
- FT2232H adapter board
- USB A-to-A cable with the 5 V wire cut
- three relays and a microcontroller board to switch them
- wires to the microSD slot contacts
