---
layout: post
title: "LPDDR4X on the open RK3576 DDR trainer"
date: 2026-10-05 18:10:00 +0000
---

The list of open points in the
[post about the first implementation]({% post_url 2026-09-19-first-rk3576-open-ddr-trainer %}) had this line:
"LPDDR4 and LPDDR4X. Not supported. The trainer stops with a message." That is a big hole: many RK3576 boards
carry LPDDR4X and not LPDDR5. So this was the next thing to do.

The short version: my trainer now brings up 8 GB of LPDDR4X at 2112 MHz on three boards, with training and
tuning, and passes the memory tests on all of them, and Linux runs on all three. It is not finished: one
frequency, and memory layouts I could only partly test. This post is about how I got there and what I do not
understand yet.

The work was done on the branch `lpddr4` and is now merged into `main`. The notes are in
[docs/lpddr4.md](https://github.com/cratof/rk3576-open-ddr-trainer/blob/main/docs/lpddr4.md).

## Where it started

An ArmSoM Sige5 was the first LPDDR4X board on my bench. Its memory is a Rocfour MC4X2GM32CQ200A-42T: 8 GB,
two channels, two ranks per channel. I loaded my trainer on it to see whether the error path works:

    init: detection pass at WCK 528 MHz, 16-bit latencies, DLL lock 1e0 1df
    FAIL detect: no LPDDR5 memory answers on channel 0 (other memory types are not supported)
    FAIL: detection of the memory (lp5_detect()), returning 6

It does. The blob (`ddr-v1.15`) on the same board prints this:

    LPDDR4X, 2112MHz
    channel[0] BW=16 Col=10 Bk=8 CS0 Row=17 CS1 Row=17 CS=2 Die BW=8 Size=4096MB
    channel[1] BW=16 Col=10 Bk=8 CS0 Row=17 CS1 Row=17 CS=2 Die BW=8 Size=4096MB

Two things in these lines matter later.

`2112MHz` is not the same kind of number as the 2736 MHz of my LPDDR5 boards. LPDDR5 has a slow command clock
(CK, 684 MHz there) and a fast data clock (WCK), and the blob prints the fast one. LPDDR4 has one clock, so
2112 MHz is CK: 4224 Mbit/s per data line, and a command bus that runs three times as fast as the LPDDR5 one.

`Die BW=8` means byte-mode dies: the 16 data lines of a rank are served by two dies of 8 lines each. Byte-mode
memory needs longer latencies than memory with 16-bit dies, so there are two sets of timing values, and with
one board I could see only one of them.

## The rule: LPDDR5 must not break

The LPDDR5 path has hundreds of cold starts and hours of stress tests behind it, and I did not want to pay for
LPDDR4X with that. So:

- The work is on a branch until the long tests have run on both memory types.
- The trainer tries LPDDR5 first, exactly as before. Only when nothing answers on channel 0 does it try
  LPDDR4X.
- The LPDDR4X init is a file of its own. Steps that are the same for both memory types are called from the
  LPDDR5 file and not copied.
- After every change to shared code, both LPDDR5 boards ran again, and I compared all DDR registers with the
  dump of the old build. Only training results and status bits may differ.

## What I took from the blob

Two things, the same as for LPDDR5: a recording of every register write it makes, and dumps of the registers it
leaves.

The recording on the Sige5 has 23330 writes and took 79 minutes, because a debugger stops the CPU at every one
of them. Reading 23330 lines is no fun, but I did not have to. I already had the same kind of recording from the
LPDDR5 boards, and each line has the address of the code that made the write. Lined up by code address, the two
recordings are nearly the same list. The blob runs the same code for both memory types, and every difference
is a value or a branch. Those differences fit in one table:

| Step | LPDDR5 | LPDDR4X |
|---|---|---|
| Clocks in the PHY | controller : CK : WCK, mode 2 or 4 | controller : CK : DQS = 1:2:2 |
| Who initialises the memory | software, mode register by mode register | the controller, with four mode register values it is given; software waits |
| Mode registers written by software | all, MR1 to MR41 | five |
| Impedance calibration | memory, PHY, then the switch to the PLL | PHY, the switch to the PLL, then memory |
| Read-delay sweep | starts at the read latency | starts 3 cycles below it |
| Termination of clock and command lines | MR11 and MR17 | MR11 and MR22; switched off in rank 1, which shares these lines with rank 0 |
| Fine tuning with a pseudo-random pattern | through a FIFO in the memory | without it |
| Reference voltage of the memory's receivers | two mode registers, 0.5 % per step | one, 0.6 % per step |

A funny detail made the first step cheaper. The blob does not know what memory is fitted, and it tries LPDDR4X
first. So its LPDDR4X attempt was at the top of every LPDDR5 recording I had made, and I had been skipping over
it all the time.

## First 528 MHz, then 2112

The first goal was modest: init at 528 MHz without termination, detect the memory, pass a pattern test. At that
speed little has to be trained. It worked after the differences from the table were in: both channels,
the right geometry, 8192 MB tested with no wrong word.

The way from there to 2112 MHz is the part of LPDDR4 I like. The memory keeps two complete sets of its
frequency-dependent mode registers, called frequency set points. One bit in MR13 says which set is in use, and
another says which set a write goes to. So the trainer lets the memory run from set 1, writes the termination
and reference voltage for 2112 MHz into set 0, switches the SoC's clock to the PLL and then flips the bit.
There is no pass at a frequency in between.

With that in, read training found the same read delay as the blob, write training and the fine tuning passed
on both ranks, and the pattern test passed at full speed. The tuning of the reference voltages needed the rest
of the recording. It follows the LPDDR5 procedure with another scale for the memory's reference. One thing I
did not copy: the blob writes that reference to MR15 as well, as it does on LPDDR5. In LPDDR4, MR15 is a
different register. I leave it alone.

A run on the Sige5 now looks like this (shortened):

    detect: no LPDDR5 memory answers on channel 0, trying LPDDR4X
    init: LPDDR4X detection pass at CK 528 MHz, DLL lock 1da 1d9
    read ch0: rdlat 10, pass 8..18, ttot 10
    detect ch0: 2 ranks, MR8 50 50, rows 17 17, 8-bit (byte mode) dies, 4096 MB
    detect ch1: 2 ranks, MR8 50 50, rows 17 17, 8-bit (byte mode) dies, 4096 MB
    init: LPDDR4X final pass at CK 2112 MHz, DLL lock f0 ee
    read ch0: rdlat 40, pass 14..18, ttot 16
    prbs ch0 rd rank0: offset -6 -4, eye 49+37 45+37, 1 run
    prbs ch0 wr rank0: offset +0 -1, eye 49+49 45+42, 1 run
    CH0 RX Vref:24.1%, RX DQS Vref:28.2%, TX Vref:24.8%,23.8%
    handover: OS_REG2 3a061a06, OS_REG3 300010f5, 8192 MB
    mem: address test over 8192 MB, 0 wrong words
    stage6 done: training and memory tests pass on both channels

It takes 0.7 s.

## From copied numbers to a model

Up to here, every timing value in the code was a number copied out of the recording. That is fine for one board
and useless for the next one: memory with 16-bit dies needs other latencies, and I had no recording of it.

For LPDDR5 I have a small Python model that computes the controller's timing registers from the frequency and
the die width. I worked out the same for LPDDR4X. The recording gave me six passes to fit it to, because the blob
also prepares three more frequencies for frequency scaling at the end of its run: 528, 1068 and 1560 MHz next
to 2112. Most fields turned out to be a time from the LPDDR4 standard, rounded up to clock cycles, sometimes
plus a constant.

That gave formulas, and formulas make predictions: what the registers should be for 16-bit dies, at all four
frequencies. I had no board with such memory to check them. Then I got one.

## Boards without a debug probe

The second and third board are a Luckfox Omni3576 and one I will just call the unknown board. The Omni3576 has
byte-mode dies like the Sige5; the unknown board has 16-bit dies. Neither has a debug probe attached on my
bench, and all my tools for reading registers go through the probe.

So I wrote a tiny second loader stage. The boot ROM starts it right after the trainer returns, and it prints
all 1791 documented DDR registers on the serial console. A script turns the log into the same file the probe
tools write. On a board that has a probe, the two ways agree, except for values that change while the memory
runs.

With this, the order on a new board is always the same:

1. Run the blob from RAM with the dump stage behind it.
2. Compare drive strength, termination and reference voltages with what my trainer would write. My trainer has
   one fixed set, and wrong values here are the kind of mistake that can damage hardware. On all three boards
   the blob uses the same set.
3. Only then run my trainer.

The dump of the unknown board was the test of the formulas. Every controller field I had predicted for 16-bit
dies matched.

One field of the PHY I had fitted wrongly. A scheduler time looked like "write-to-read delay plus 4" at the two
frequencies I had first. The PHY keeps copies of this register for two more frequencies, and they said no: it
is the read latency minus the write latency plus 8. Two points fit many formulas.

The model is now checked on every build against everything recorded: four frequencies, both die widths, two
boards.

## Results

| Board | Dies | Pattern test over 8192 MB | Cold starts | Linux with `stress-ng` |
|---|---|---|---|---|
| ArmSoM Sige5 | byte mode | 0 wrong words | 10 of 10 | pass, 30 min |
| Luckfox Omni3576 | byte mode | 0 wrong words | 5 of 5 | pass, 2 min |
| unknown board | 16-bit | 0 wrong words | 5 of 5 | pass, 30 min |

All at 2112 MHz. The ten starts and the 30 minutes on the Sige5 were made one step earlier, before the model
and the change to rank 1's termination went in; the current code passed the pattern test and a 2-minute
`stress-ng` run there.

The tuning lands next to the blob's values on the same board:

| Board | | Mine, over the cold starts | Blob |
|---|---|---|---|
| Sige5 | receiver reference | 24.1 to 25.8 % | 24.9 and 25.8 % |
| | strobe receiver reference | 28.2 to 30.7 % | 27.8 and 29.6 % |
| | memory's reference | 24.8 or 25.8 % | 25.8 % |
| Omni3576 | receiver reference | 25.8 and 26.6 % | 25.8 % |
| | strobe receiver reference | 29.1 and 32.4 % | 27.8 and 32.1 % |
| | memory's reference | 22.8 to 24.8 % | 22.8 to 24.8 % |
| unknown board | receiver reference | 26.6 and 27.4 % | 26.6 % |
| | strobe receiver reference | 29.9 to 33.2 % | 30.0 and 32.1 % |
| | memory's reference | 21.8 and 22.8 % | 22.8 % |

For Linux I needed a next stage for these boards. U-Boot can build its SPL and U-Boot proper as a stage that
is loaded over USB, and I put the test kernel and its initrd into the same image, so nothing touches the
board's storage. Mainline U-Boot has a configuration for the Sige5 and the Omni3576; for the unknown board I
used a fork that has one. Behind my trainer, U-Boot reports 8 GiB, the kernel sees 7937 MB, and `stress-ng` with
verification finds nothing.

And the LPDDR5 boards still pass, with unchanged registers.

## What I do not understand

**One number in the model.** The controller wants the gap between a read and a write. Most of it is read
latency minus write latency. The rest is 20 cycles at 528 MHz, 27 at 1068, 26 at 1560 and 27 at 2112, and I
found no formula that gives these four numbers. They are a table in the model. That is why the model refuses
any frequency that is not one of the four.

**One value of the blob.** For the time to leave self-refresh at 2112 MHz the blob leaves 0x360 in the
register. The standard gives 0x260 clock cycles for this memory: the refresh time plus 7.5 ns. The blob's start value is
0x333, and its result looks as if only the low 8 bits were replaced. I use 0x260. If the larger value has a
reason, I have not found it.

**One bit.** The controller can be told that both ranks share one calibration resistor. The blob sets this
bit on the two boards with byte-mode dies and clears it on the board with 16-bit dies, and I do not know what
it decides that by. I set it everywhere: the ranks are then calibrated one after the other, which is correct
in both cases.

## What is missing

- **Other frequencies.** Only 2112 MHz, and 528 MHz as a build option. For 1068 and 1560 MHz I have the
  controller's timing, but not the PHY and mode register settings.
- **A board with one rank.** All three boards have two ranks per channel, so I have never seen what the blob
  writes for one. I derived the address map for one rank from the two-rank map, by the rule that separates
  the two LPDDR5 maps, and tested it by letting the trainer use only the first rank of these boards: 4 GB,
  the memory tests pass and Linux runs. What a real one-rank board needs for its termination, I do not know.
- **Other boards.** Three boards that use the same drive settings are not proof that every board does.
- **LPDDR4 with 1.1 V signalling.** No board with it here.
- **The low-power end state**, the same gap as on LPDDR5.
- **Other conditions.** Everything ran at room temperature, on one unit of each board.

## The long tests, and the merge

Ten cold starts and half an hour of stress were far from what the LPDDR5 path has behind it, so the branch
stayed a branch until the long tests had run. They ran on all five boards at the same time, with one build of
the trainer:

| | LPDDR4X: Sige5, Omni3576, unknown board | LPDDR5: two boards |
|---|---|---|
| 100 cold starts, each with 256 MB written and verified twice | 100 of 100 pass on each | 100 of 100 pass on each |
| Full pattern test over all memory, two passes | 0 wrong words | 0 wrong words |
| Stress in Linux | `stress-ng` with verification, 60 minutes: passes | stressapptest 1 hour, memtester 1 hour: no error |

Nothing failed, so the branch is merged into `main`. One detail from the logs: on LPDDR5 about one
fine-tuning step in forty needed a second run (61 of 2400). On LPDDR4X, of 4800, not one.

The next step is a board with one rank, if I can find one.
