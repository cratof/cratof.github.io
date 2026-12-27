---
layout: post
title: "RK3576 DDR trainer blob research"
date: 2026-09-03 19:40:00 +0000
---

Every RK3576 board boots through one closed binary: Rockchip's DDR trainer. I want to replace it with open code.
This first post is the survey I did before writing anything: what the blob is, and what is public about the
hardware it drives. It is mostly links.

## What the blob is

The RK3576 has no usable DRAM after reset. The boot ROM loads a first stage into 512 KB of on-chip SRAM, and that
stage has to bring up the memory controller and PHY, initialise the LPDDR4 or LPDDR5 chips, and train the
interface (find the delays and reference voltages at which data is read and written reliably). Then it returns to
the boot ROM, which loads the next stage (U-Boot SPL) into DRAM.

That first stage is `rk3576_ddr_lp4_2112MHz_lp5_2736MHz_v1.xx.bin` from Rockchip's
[`rkbin`](https://github.com/rockchip-linux/rkbin) repository. U-Boot takes it as `ROCKCHIP_TPL`
([build instructions](https://github.com/u-boot/u-boot/blob/master/doc/board/rockchip/rockchip.rst)) and puts it
in front of its own SPL. There is no source for it. For the RK3588, Collabora called the same piece the last
closed part of the boot chain in
[their 2024 post](https://www.collabora.com/news-and-blog/blog/2024/02/21/almost-a-fully-open-source-boot-chain-for-rockchips-rk3588/).

The `rkbin` [licence](https://github.com/rockchip-linux/rkbin/blob/master/LICENSE) allows redistribution and
forbids decompiling and reverse engineering. So I started clean-room: public documents and open code only, without
opening the binary. Everything below was found that way.

## The TRM is public, and it has a DDR chapter

This was the surprise. Khadas hosts the RK3576 Technical Reference Manual V1.2 (June 2024) on its
[download server](https://dl.khadas.com/products/edge-2l/datasheet/): Part 1 is 40 MB, Part 2 is 81 MB. A
[third-party mirror](https://github.com/DeciHD/rockchip_docs/tree/main/rk3576) has the same files. The TRM carries
a Rockchip copyright notice that forbids reproduction, so I link to it and do not quote it.

What matters for DDR:

| Where | What |
|---|---|
| Part 1, ch. 1 | address map, system boot |
| Part 1, ch. 2 | clocks and resets, including the DDR PLLs and the per-channel `DDR0_CRU` and `DDR1_CRU` |
| Part 1, ch. 5 | the GRF blocks, including `DDR_GRF` and `PMU1_GRF` |
| Part 2, ch. 7.4 | register descriptions for the controller (`DDRCTL`) and the PHY (`DDRPHY`), about 400 pages |
| Part 2, ch. 7.6.3 | the LPDDR5 initialisation sequence for two interleaved channels, as numbered steps |
| Part 2, ch. 7.6.5 | the LPDDR5 training procedure: command bus training, DQS clean, read and write DQ calibration, periodic and DVFS training |

From the overview pages: two identical channels, 32 data bits, up to 16 GB, two ranks per channel, LPDDR5 with
clock ratios 1:1:2 and 1:1:4, and a PHY with a built-in training engine. Each channel has two PLLs so that the
frequency can be switched quickly.

What the TRM does not have: the secure GRF and firewall registers (no chapter), and some clock registers marked
"internal only". A kernel maintainer
[noted in 2024](https://lists.infradead.org/pipermail/linux-rockchip/2024-October/052040.html) that some RK3576
PHY documents are confidential.

## Whose controller and PHY?

The TRM only says "DDRCTL" and "DDRPHY". The controller's register names (`DRAMSET1TMG0`, `PWRCTL`, `STAT`) follow
Synopsys DesignWare naming, and TF-A calls its base `UMCTL_BASE_CH`, so it is probably a Synopsys controller of
the LPDDR5 generation. No primary source says so. The PHY's register groups (`LP_CON`, `CAL_CON`, `MDLL`, `ZQ`,
`CBT`) do not look like a Synopsys PHY, and I could not find out whose it is. It matters less than I expected,
because the TRM documents both register sets directly.

## Base addresses, from open code

The TRM's address map is thin, but
[TF-A's `rk3576_def.h`](https://github.com/ARM-software/arm-trusted-firmware/blob/master/plat/rockchip/rk3576/rk3576_def.h)
(BSD-3-Clause) lists everything:

| Block | Address |
|---|---|
| System SRAM, 512 KB | `0x3ff80000` |
| DRAM start | `0x40000000` |
| `DDRCTL0`, `DDRCTL1` | `0x28000000`, `0x29000000` |
| `DDRPHY0`, `DDRPHY1` | `0x2a020000`, `0x2a030000` |
| DDR monitor 0, 1 | `0x2a000000`, `0x2a010000` |
| `DDR_GRF` | `0x26012000` |
| `DDR0_CRU`, `DDR1_CRU` | `0x27228000`, `0x27230000` |
| `CRU` | `0x27200000` |
| `PMU0_GRF`, `PMU1_GRF` | `0x26024000`, `0x26026000` |
| `SYS_SGRF` | `0x26004000` |
| UART0 (debug console, 1500000 baud) | `0x2ad40000` |

TF-A's [`plat/rockchip/rk3576`](https://github.com/ARM-software/arm-trusted-firmware/tree/master/plat/rockchip/rk3576)
also has a small suspend file for the memory controller that names a few controller, PHY and `DDR_GRF` bits.
Other useful files:

- Linux [`rk3576.dtsi`](https://github.com/torvalds/linux/blob/master/arch/arm64/boot/dts/rockchip/rk3576.dtsi)
  and [`clk-rk3576.c`](https://github.com/torvalds/linux/blob/master/drivers/clk/rockchip/clk-rk3576.c): UARTs,
  timers, the clock tree.
- U-Boot [`arch/arm/mach-rockchip/rk3576`](https://github.com/u-boot/u-boot/tree/master/arch/arm/mach-rockchip/rk3576):
  what SPL sets up after the trainer.
- Rockchip's U-Boot
  [`grf_rk3576.h`](https://github.com/rockchip-linux/u-boot/blob/next-dev/arch/arm/include/asm/arch-rockchip/grf_rk3576.h):
  register structs for all GRFs, including `DDR_GRF`. This header is not in mainline.

## Open DDR code for Rockchip chips

No open code initialises or trains LPDDR5 on any Rockchip SoC.

In mainline U-Boot's [`drivers/ram/rockchip`](https://github.com/u-boot/u-boot/tree/master/drivers/ram/rockchip),
[`sdram_rk3576.c`](https://github.com/u-boot/u-boot/blob/master/drivers/ram/rockchip/sdram_rk3576.c) is 36 lines
and only reads the memory size that the blob left behind. The RK3588, RK3568, RK3528 and RK3506 files are the
same kind of stub. Rockchip's own
[`next-dev` tree](https://github.com/rockchip-linux/u-boot/tree/next-dev/drivers/ram/rockchip) is no different.

Full trainers exist only for older chips:

| File | Memory | Notes |
|---|---|---|
| `sdram_rk3399.c` | up to LPDDR4 | Cadence Denali controller and PHY |
| `sdram_rv1126.c` | up to LPDDR4 | the newest open one; several frequency set points |
| `sdram_px30.c`, `sdram_rk3328.c`, `sdram_rk3288.c` and older | up to LPDDR3 or DDR4 | |

The RV1126 driver is the closest in style: same common code, same way of reporting the memory size. Its controller
is an older generation and its PHY is a different design, so none of the register code carries over.
coreboot has only RK3288 and RK3399; barebox reads the size and nothing more.

## Other attempts

- **A U-Boot RFC for the RK3576**, posted in May 2026:
  ["rk3576: BLOB-free TPL DRAM init"](https://patchwork.ozlabs.org/project/uboot/list/?series=505758), 14 patches,
  with a [companion repository](https://github.com/OpenHorse/rk3576-dram-init). It is written from the TRM. By its
  author's own words it has not brought up DRAM on hardware, its timing tables are TRM reset values, and it is on
  hold. The companion repository also has a tool that dumps parameters out of the blob, so I did not read its
  documents.
- **A U-Boot RFC for the RK3568**, posted a week earlier:
  ["rk3568: add DRAM controller driver"](https://patchwork.ozlabs.org/project/uboot/cover/20260517-rk3568-raminit-v1-0-a24e16302a13@ya.ru/),
  tested by its author with LPDDR4. Different controller and PHY, but it shows how upstream wants such a driver
  structured.
- A [Hacker News comment](https://news.ycombinator.com/item?id=50685656) claims open training code exists for
  Rockchip chips up to the RK3588. I found no repository.

## What Rockchip says about the blob in text

`rkbin` has three text files worth reading:

- [`RKBOOT/RK3576MINIALL.ini`](https://github.com/rockchip-linux/rkbin/blob/master/RKBOOT/RK3576MINIALL.ini): how
  the loader is packed. The DDR stage loads at `0x3ff81000`.
- [`doc/release/RK3576_EN.md`](https://github.com/rockchip-linux/rkbin/blob/master/doc/release/RK3576_EN.md): the
  release notes. They hint at what the trainer does: CA Vref configuration, read DQS Vref training, a "master die
  check" for LPDDR5, refresh margins at high temperature, a fix for read eyes skewed to the left. The default
  LPDDR5 frequency became 2736 MHz in v1.03.
- [`tools/ddrbin_param.txt`](https://github.com/rockchip-linux/rkbin/blob/master/tools/ddrbin_param.txt) and the
  user guide next to it: every parameter name the blob accepts. For LPDDR5 the list is long: drive strengths,
  ODT, slew rates, Vref, CA skews, pin swaps, six frequencies. The values are blank; the defaults live inside the
  binary.

From the guide: the blob initialises frequencies f1, f2, f3 and then f0, and boots at f0.

## Getting in and out

How the boot ROM starts the trainer, from open code:

- **Load address** `0x3ff81000`, in SRAM (from the `.ini` above).
- **Packing**: U-Boot's [`rkcommon.c`](https://github.com/u-boot/u-boot/blob/master/tools/rkcommon.c) knows the
  RK3576 header format, and
  [`rockchip-u-boot.dtsi`](https://github.com/u-boot/u-boot/blob/master/arch/arm/dts/rockchip-u-boot.dtsi) shows
  that the USB download image `u-boot-rockchip-usb471.bin` is the trainer alone.
- **Return**: [`bootrom.c`](https://github.com/u-boot/u-boot/blob/master/arch/arm/mach-rockchip/bootrom.c)
  returns 0 to the boot ROM to continue with the next stage.
- **Next stage**: SPL is linked at `0x40000000`, so DRAM must work when the trainer returns.
- **USB**: [`rkdeveloptool`](https://github.com/rockchip-linux/rkdeveloptool) sends the two stages as requests
  `0x471` and `0x472`.

What the open sources do not say: the exception level and register state at entry, and whether the boot ROM checks
anything in the payload.

What the later stages expect from the trainer:

- **`PMU1_GRF` `OS_REG2` and `OS_REG3`** (`0x26026208`, `0x2602620c`): memory type, channels, ranks, rows,
  columns and bus width, packed as described in U-Boot's
  [`sdram.h`](https://github.com/u-boot/u-boot/blob/master/arch/arm/include/asm/arch-rockchip/sdram.h). U-Boot,
  barebox, TF-A and Linux all read them. LPDDR5 is type 9.
- **`OS_REG6`**: Linux's
  [`rockchip-dfi.c`](https://github.com/torvalds/linux/blob/master/drivers/devfreq/event/rockchip-dfi.c) reads the
  LPDDR5 clock ratio and bank mode from it.
- **ATAGs** at `0x401fe000`: a tag list with the memory layout. Mainline U-Boot falls back to `OS_REG2` if it is
  missing ([`sdram.c`](https://github.com/u-boot/u-boot/blob/master/arch/arm/mach-rockchip/sdram.c)).

## The memory side

The LPDDR5 standard is JEDEC [JESD209-5](https://www.jedec.org/standards-documents/docs/jesd209-5c). A full
functional description can also be downloaded without a login: the SK hynix H58G56CK8BX146 datasheet, 619 pages,
[hosted by a distributor](https://www.uttc.com.tw/wp-content/uploads/2026/02/H58G56CK8BX146_Rev1.0-3.pdf). It
covers power-up, ZQ calibration, command bus training, WCK2CK levelling, read DQ calibration, WCK-DQ training and
every mode register. Its pages are marked confidential, so again: a link, no quotes.

Micron's product datasheets on distributor sites are short addenda that point to three "General LPDDR5
Specifications" documents, which I could not find.

Two more open references:

- coreboot's
  [`memory_parts.json`](https://github.com/coreboot/coreboot/blob/main/spd/lp5/memory_parts.json): geometry and
  speed data for 54 LPDDR5 parts.
- coreboot's [MT8183 code](https://github.com/coreboot/coreboot/tree/main/src/soc/mediatek/mt8183): a complete
  software LPDDR4X trainer for a different PHY. Good for seeing what the training steps look like in code.

## What I could not find

- Open LPDDR5 init or training code for any Rockchip chip.
- A working open trainer for the RK3576 or the RK3588.
- Documentation of the secure GRF and DDR firewall registers. TF-A's firewall driver is the only description.
- The default values of the blob's parameters.
- The boot ROM's entry conditions.
- The vendor of the PHY.

## Where this leaves me

The register descriptions and the init and training sequences are public. What is missing is every value: timing
parameters for a given frequency, drive and termination settings, and the order of the small things the TRM's
steps leave out.

Next: the bench. To try anything I need a board, a debugger, a serial console, and a way to load code without
writing it to storage.
