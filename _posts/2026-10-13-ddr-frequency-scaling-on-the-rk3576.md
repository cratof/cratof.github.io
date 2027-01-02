---
layout: post
title: "How DDR frequency scaling works on the RK3576"
date: 2026-10-13 18:30:00 +0000
---

My trainer brings the memory up at one frequency and leaves it there. Rockchip's software does more: on a
running system it lowers the memory clock when little is going on and raises it again under load. Every list
of open points I wrote so far has the line "frequency scaling: not done". Before I try to do it, I wanted to
know how the vendor's stack does it: which piece decides, which piece makes the switch, and what the DDR
trainer has to leave behind for them.

This post is the map I ended up with. It comes from public sources and from a board running the vendor's
Android. I did not disassemble anything for it, so the two closed pieces in the middle stay boxes, and I say
where I am guessing.

## The short version

- The DDR trainer trains **four** set points at boot, not one, and leaves the results behind: in the
  controller, in the PHY, and in a table in DRAM.
- The **kernel** decides when to switch. It never touches the memory controller or the PHY. It asks the
  secure firmware, TF-A `bl31`, with a secure monitor call.
- `bl31` does not make the switch itself either. It starts a small **Cortex-M0** inside the SoC, the DDR MCU,
  and the kernel waits for an interrupt that says "done".
- The code of that M0 is **a part of the `bl31` file**.
- The kernel also changes a **supply voltage** together with the frequency.
- The kernel side is open source. `bl31`, the M0 code and the trainer are closed. The open TF-A for this chip
  has no frequency change.

![DDR frequency scaling on the RK3576]({{ '/assets/img/rk3576-ddr-dfs.svg' | relative_url }})

A switch, by the numbers in the picture:

1. The kernel driver gets the load of the memory bus from the DDR monitor and the state of the system
   (screen off, video playing, a touch) and picks a frequency.
2. When the frequency goes up, it raises the supply first. When it goes down, it lowers it afterwards.
3. It writes the target into a memory page it shares with `bl31` and calls `bl31`: "set rate".
4. `bl31` answers "wait".
5. The kernel calls `bl31` again: "start the MCU". `bl31` starts the M0.
6. The M0 switches the PLL, the controller's frequency set, the PHY's register set and the memory's own set
   point. This step is the one I have not seen: it follows from everything around it.
7. The M0 raises the interrupt "complete".
8. The interrupt handler calls `bl31` a last time: "post set rate".

## Where I looked

| Source | What it gave |
|---|---|
| Rockchip's kernel, [`rockchip-linux/kernel`](https://github.com/rockchip-linux/kernel/tree/77168c8d5ab82399f65a80e9f807b50ba37cf483), branch `develop-6.1`, commit `77168c8` (Linux 6.1.172), GPL | the driver `drivers/devfreq/rockchip_dmc.c`, the call numbers, the device tree |
| Rockchip's firmware package, [`rockchip-linux/rkbin`](https://github.com/rockchip-linux/rkbin/tree/3e288fe814e059dd06833495f845cab04ac20a5c), commit `3e288fe` | which files make up the boot chain, the release notes, and the ELF headers of `rk3576_bl31_v1.25.elf` |
| The open TF-A, [`ARM-software/arm-trusted-firmware`](https://github.com/ARM-software/arm-trusted-firmware/tree/1776a4e6c9e9c4d30206e5260a52525f1a518658/plat/rockchip/rk3576), commit `1776a4e` | what the open firmware has for this chip |
| The public RK3576 TRM, V1.2 | the registers of the DDR MCU |
| My notes on Rockchip's trainer, in the [trainer repository](https://github.com/cratof/rk3576-open-ddr-trainer/tree/main/research/blob) | what the trainer does at boot |
| A board with LPDDR4X, running the vendor's Android with kernel 6.1.172, trainer v1.13 and `bl31` v1.25 | boot messages and what the running system does |

The kernel source is the same version as the kernel on the board, and the driver's messages on the console
are the ones in the source. Of `bl31` I only listed the section table of the file. No code of it was read.

## At boot: four set points

On the board the trainer prints this on every start:

    LPDDR4X, 2112MHz
    ...
    change to F1: 528MHz
    change to F2: 1068MHz
    change to F3: 1560MHz
    change to F0: 2112MHz

With LPDDR5 the four are 534, 1320, 1968 and 2736 MHz. I knew this part from the trainer itself
([notes](https://github.com/cratof/rk3576-open-ddr-trainer/blob/main/research/blob/4-freq-change.md), written
for v1.15). For each set point the trainer switches both channels to that frequency and trains there. What it
leaves behind is spread over four places:

- **The controller** has four sets of timing registers, "frequency sets" 0 to 3, and a field that selects
  the one in use. All four are filled.
- **The PHY** has one normal set of its per-frequency registers and two more, called DVFS sets.
- **The memory** has two set points of its own (FSP), each with its own mode registers, so that one can be
  written while the other is in use.
- **A table in DRAM** at `0x40100000`: four entries of `0x4c8` bytes, one per set point, with the frequency,
  PLL settings, mode register values and training results. The trainer copies it there as one of its last
  steps.

Each DDR clock unit also has two PLLs. The trainer programs the one that is not in use and then switches
over, and the memory's set point follows the PLL.

So the trainer does not only train for the frequency the system starts at. It prepares the other three and
leaves a description of them for whoever comes later.

## bl31 and the code for the M0

The next stage loads the firmware. On the console:

    ## Checking atf-1 0x40060000 ... sha256(f3db9df674...) + OK
    ## Checking atf-2 0x400f0000 ... sha256(1810daca7d...) + OK
    ## Checking atf-3 0x3fe70000 ... sha256(3af77266ca...) + OK

Three parts. The section table of `rk3576_bl31_v1.25.elf` (`llvm-readelf -S`, some columns left out) shows
what they are:

    [Nr] Name              Type      Address          Off    Size
    [ 1] .text_pmusram     PROGBITS  000000003fe70000 010000 004000
    [ 2] .ddr_m0_bin       PROGBITS  00000000400f0000 040000 005000
    [ 3] ro                PROGBITS  0000000040060000 020000 019000
    [ 4] .sram.text        PROGBITS  0000000040079000 039000 000240
    [ 5] .data             PROGBITS  0000000040079240 039240 004ba1
    ...

`ro` and what follows is `bl31` itself. `.text_pmusram` goes into the SRAM of the power management unit. And `.ddr_m0_bin`,
`0x5000` bytes, is loaded to `0x400f0000`: by its name, the program for the DDR MCU. That answers a question
I had for a while, where the M0 gets its code from. It is not a file of its own in the firmware package (the
`busmcu` and `scp` files there are for other cores), and the trainer does not load it: in my recording of
every register write of the trainer there is no write to the M0's memory, and the M0's reset is never
released.

The table of the trainer sits at `0x40100000`. That is the next 64 KB boundary after `.ddr_m0_bin`.

Then `bl31` starts and prints:

    NOTICE:  BL31: v2.3():v2.3-980-g73314437f:derrick.huang, fwver: v1.25
    INFO:    dfs DDR fsp_params[0].freq_mhz= 2112MHz
    INFO:    dfs DDR fsp_params[1].freq_mhz= 528MHz
    INFO:    dfs DDR fsp_params[2].freq_mhz= 1068MHz
    INFO:    dfs DDR fsp_params[3].freq_mhz= 1560MHz

Four entries, numbered like the trainer's F0 to F3. `bl31` cannot know these numbers by itself: LPDDR5
boards have other frequencies, and the tool that configures the trainer can change them. My guess is that
`fsp_params` is the trainer's table at `0x40100000`: four entries, the same order, and the frequency is the
second word of each entry. I have not verified it.

## The kernel driver

The driver is `drivers/devfreq/rockchip_dmc.c`. For this chip it uses the code written for the RK3588:

```c
{ .compatible = "rockchip,rk3576-dmc", .data = rk3588_dmc_init },
```

([line 2159](https://github.com/rockchip-linux/kernel/blob/77168c8d5ab82399f65a80e9f807b50ba37cf483/drivers/devfreq/rockchip_dmc.c#L2159))

Everything it does to the memory goes through one secure monitor call, `SIP_DRAM_CONFIG` (`0x82000008`), with
a sub-command
([list](https://github.com/rockchip-linux/kernel/blob/77168c8d5ab82399f65a80e9f807b50ba37cf483/include/soc/rockchip/rockchip_sip.h#L10-L28)).
Parameters travel in two pages of memory that `bl31` hands out with a second call, `SIP_SHARE_MEM`. These are
the sub-commands on the path of this chip:

| Sub-command | Number | Used for |
|---|---|---|
| `DRAM_GET_VERSION` | `0x08` | is the firmware there? The driver prints "current ATF version" |
| `DRAM_INIT` | `0x00` | sets the service up in `bl31` |
| `DRAM_GET_FREQ_INFO` | `0x0e` | `bl31` writes the list of frequencies into the shared page |
| `DRAM_GET_STALL_TIME` | `0x11` | how long a switch stops the memory |
| `DRAM_SET_RATE` | `0x01` | switch to the frequency in the shared page |
| `MCU_START` | `0x0c` | start the DDR MCU |
| `DRAM_POST_SET_RATE` | `0x09` | the switch is complete |
| `DRAM_SET_AT_SR` | `0x03` | automatic self refresh on or off |

### The frequencies come from bl31

The device tree has a table of operating points for the memory: 528, 1068, 1560 and 2736 MHz
([`rk3576.dtsi`](https://github.com/rockchip-linux/kernel/blob/77168c8d5ab82399f65a80e9f807b50ba37cf483/arch/arm64/boot/dts/rockchip/rk3576.dtsi#L1260-L1346)).
My board offers 528, 1068, 1560 and 2112 MHz. The driver does that: it asks `bl31` for the list and writes
it over the table. Each frequency of `bl31` takes the place of one entry and gets the voltages of the first
device tree entry that is not lower; entries that are left over are switched off
([`rockchip_dmcfreq_adjust_opp_table()`](https://github.com/rockchip-linux/kernel/blob/77168c8d5ab82399f65a80e9f807b50ba37cf483/drivers/devfreq/rockchip_dmc.c#L1276-L1373)).
So 2112 MHz runs with the voltages written down for 2736 MHz. The chain for the frequency list is: the
trainer's configuration, then the trainer, then `bl31`, then the kernel. The device tree only supplies
voltages.

### A switch

```c
static int rockchip_ddr_set_rate(unsigned long target_rate)
{
	struct arm_smccc_res res;

	ddr_psci_param->hz = target_rate;
	ddr_psci_param->lcdc_type = rk_drm_get_lcdc_type();
	ddr_psci_param->vop_scan_line_time_ns = rockchip_drm_get_scan_line_time_ns();
	ddr_psci_param->wait_flag1 = 1;
	ddr_psci_param->wait_flag0 = 1;

	res = sip_smc_dram(SHARE_PAGE_TYPE_DDR, 0,
			   ROCKCHIP_SIP_CONFIG_DRAM_SET_RATE);

	if ((int)res.a1 == SIP_RET_SET_RATE_TIMEOUT)
		rockchip_dmcfreq_wait_complete();

	return res.a0;
}
```

([lines 344 to 361](https://github.com/rockchip-linux/kernel/blob/77168c8d5ab82399f65a80e9f807b50ba37cf483/drivers/devfreq/rockchip_dmc.c#L344-L361))

`ddr_psci_param` is the shared page. Besides the frequency it carries the type of the display and the time of
one scan line. That suggests the switch is timed to the display, so that the moment without memory falls
where the display does not need any. I have not followed that up.

`SIP_RET_SET_RATE_TIMEOUT` is -6, and on this path it is the normal answer. Then:

```c
	} else if (wait_ctrl.dcf_en == 2) {
		res = sip_smc_dram(0, 0, ROCKCHIP_SIP_CONFIG_MCU_START);
		...
	}

	wait_event_timeout(wait_ctrl.wait_wq, (wait_ctrl.wait_flag == 0),
			   msecs_to_jiffies(wait_ctrl.wait_time_out_ms));
```

([`rockchip_dmcfreq_wait_complete()`](https://github.com/rockchip-linux/kernel/blob/77168c8d5ab82399f65a80e9f807b50ba37cf483/drivers/devfreq/rockchip_dmc.c#L1149-L1195))

`dcf_en == 2` is set in `rk3588_dmc_init()` under the comment "start mcu with sip_smc_dram". The wait is at
most 85 ms. It ends with the interrupt named "complete" (SPI 150 in the device tree), whose
handler makes the `DRAM_POST_SET_RATE` call. If the interrupt does not come, the driver makes that call
itself, to "clear the IRQ and stop the MCU", as its comment says.

One more comment in the driver, where it reads the load counters, says who touches the hardware:

```c
	/*
	 * RK3588 platform may crash if the CPU and MCU access the DFI/DMC
	 * registers at same time.
	 */
```

After the switch the driver reads the frequency back from a clock, `SCLK_DDR`, that `bl31` offers through
SCMI, and compares.

### The voltage goes along

Before the call when the frequency goes up, and after it when it goes down, the driver sets the supply
([lines 461 to 531](https://github.com/rockchip-linux/kernel/blob/77168c8d5ab82399f65a80e9f807b50ba37cf483/drivers/devfreq/rockchip_dmc.c#L461-L531)).
The device tree gives the values:

```
opp-1560000000 {
	opp-hz = /bits/ 64 <1560000000>;
	opp-microvolt = <750000 750000 850000>,
			<750000 750000 800000>;
	...
opp-2736000000 {
	opp-hz = /bits/ 64 <2736000000>;
	opp-microvolt = <825000 825000 850000>,
			<750000 750000 800000>;
```

Each entry has two supplies; by a comment in the table they are `vdd_ddr` and `vdd_logic`. The first is the
one that moves: 0.75 V up to 1560 MHz and 0.825 V at the top set point. The table has lower values for chips
with a higher leakage number in their OTP memory. So part of the saving at a low frequency is a lower
voltage, and a trainer that is to work at the top set point has to be tested at the voltage the kernel will
set there.

### Who decides

The rules are in the device tree as well
([the `dmc` node](https://github.com/rockchip-linux/kernel/blob/77168c8d5ab82399f65a80e9f807b50ba37cf483/arch/arm64/boot/dts/rockchip/rk3576.dtsi#L1226-L1258)):

```
system-status-level = <
	/* system status	freq level */
	SYS_STATUS_NORMAL	DMC_FREQ_LEVEL_MID_HIGH
	SYS_STATUS_REBOOT	DMC_FREQ_LEVEL_HIGH
	SYS_STATUS_SUSPEND	DMC_FREQ_LEVEL_LOW
	SYS_STATUS_VIDEO_4K	DMC_FREQ_LEVEL_MID_HIGH
	...
	SYS_STATUS_BOOST	DMC_FREQ_LEVEL_HIGH
	SYS_STATUS_PERFORMANCE	DMC_FREQ_LEVEL_HIGH
	...
>;
auto-freq-en = <1>;
```

With four frequencies the levels are simply the four in rising order
([`rockchip_dmcfreq_level_rate_init()`](https://github.com/rockchip-linux/kernel/blob/77168c8d5ab82399f65a80e9f807b50ba37cf483/drivers/devfreq/rockchip_dmc.c#L3053-L3086)).
On the board the driver prints what came out:

    rockchip-dmc dmc: current ATF version 0x100
    rockchip-dmc dmc: normal_rate = 1560000000
    rockchip-dmc dmc: reboot_rate = 2112000000
    rockchip-dmc dmc: suspend_rate = 528000000
    rockchip-dmc dmc: video_4k_rate = 1560000000
    rockchip-dmc dmc: boost_rate = 2112000000
    rockchip-dmc dmc: performance_rate = 2112000000

Other parts of the system report states ("a 4K video plays", "the screen is off"), and each state asks for at
least its level. With `auto-freq-en` the governor `dmc_ondemand` then works above that floor
([`devfreq_dmc_ondemand_func()`](https://github.com/rockchip-linux/kernel/blob/77168c8d5ab82399f65a80e9f807b50ba37cf483/drivers/devfreq/rockchip_dmc.c#L2769-L2874)):
the DDR monitor counts how busy the memory bus is. Above 40 % the governor goes to the top, between 20 and
40 % it stays where it is, and below 20 % it picks a frequency in proportion to the load. A touch on the screen asks for the top frequency for a moment.
It is a normal Linux devfreq device, so it can be watched and driven from `/sys/class/devfreq/dmc`.

Two minutes after a boot, with the screen off, the board had this to say:

| Frequency | Time there |
|---|---|
| 528 MHz | 82.3 s |
| 1068 MHz | 1.5 s |
| 1560 MHz | 0.07 s |
| 2112 MHz | 32.3 s |

26 switches in that time. The usual round is from 528 MHz straight up to 2112 MHz, down to 1068 MHz and back
to 528 MHz: eight times up and eight times back. Every wake-up of the screen takes the memory to 2112 MHz for
a moment.

## The M0

The TRM calls it the DDR MCU: a Cortex-M0 with its own clock and reset in the clock unit and a bit in the
system GRF that hands the debug pins to it. I had tried that on a ROCK 4D with nothing loaded, before I knew
where its code comes from: release its reset (`CRU_SOFTRST_CON22`, bit 15), set `jtag_ddrmcu_sel` in
`SYS_GRF_SOC_CON7`, and the debug adapter finds a "Cortex-M0 r0p0" on the same two pins that otherwise show
the big cores.

What the M0 can see says what it is for. It sees the SoC's addresses shifted (SoC address A at
`0x40000000 + A - 0x20000000`), and through it I could read the DDR GRF, a memory controller, a DDR clock
unit and a DDR PHY, and its own small memory. The system GRF, the main clock unit, the UART and the system
SRAM gave bus errors. It is a core that can reach the DDR blocks and little else.

In that state, without code, it sits in lockup. What it does with `.ddr_m0_bin` I can only put together from
the outside: the kernel's call is named "MCU start", the driver's comments speak of the MCU using the DDR
registers, and the M0 is the only thing that runs between that call and the interrupt. I have not looked at it
while a real system runs.

## What is open and what is not

| Piece | State |
|---|---|
| Kernel driver `rockchip_dmc`, governor, device tree | open, in Rockchip's kernel. Mainline Linux has no such driver for this chip, so behind any trainer the memory stays at the frequency it was started at |
| TF-A `bl31` with the DDR calls | closed: `rk3576_bl31_v1.25.elf`. The open TF-A has the RK3576, but no frequency change and no code for the M0; its DDR part is [one file](https://github.com/ARM-software/arm-trusted-firmware/blob/1776a4e6c9e9c4d30206e5260a52525f1a518658/plat/rockchip/rk3576/drivers/dmc/suspend.c) that saves and restores low-power settings around suspend |
| Code of the DDR MCU | closed, a section of the `bl31` file |
| DDR trainer | closed (Rockchip's), or mine, which trains one set point |

## What I do not know yet

- **What `bl31` and the M0 take from the trainer.** The table at `0x40100000` is the candidate. I know its
  layout only as far as the trainer's code shows it being filled, and not which of it is used later.
- **What happens in step 6.** Which registers change during a switch, in which order, and how long the
  memory is stopped.
- **Where the M0 runs its code:** in place at `0x400f0000`, or from a copy in its own memory.
- **How the switch is timed to the display,** and what the fields for drive strength and deskew in the
  shared page are for.
- **Suspend.** With the screen off the memory goes to the lowest frequency. For a real suspend the driver
  stops the scaling and sets the supply to the value of the highest frequency, and the firmware has code in
  the SRAM of the power management unit. I have not looked at what a resume needs from the trainer.

## What this means for my trainer

The good news is that the kernel side needs nothing from me. The driver talks to `bl31` and to nothing else.

The rest is the work. For frequency scaling to run behind my trainer, it has to leave what Rockchip's
trainer leaves: all four frequency sets in the controller (the timing model already computes them), the PHY
sets and the memory's second set point trained, and the table, in the form `bl31` and the M0 code expect. The
first three are more of what the trainer already does. The table is a contract between two closed programs,
and I can only learn it by comparing: what the vendor trainer writes there on two boots and on two boards,
and what changes in the registers when the running system switches.

The next step is therefore a dump of everything Rockchip's trainer leaves behind, for all four set points,
and then the same behind mine, side by side.
