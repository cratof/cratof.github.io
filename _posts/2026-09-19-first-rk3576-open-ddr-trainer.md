---
layout: post
title: "First implementation of an open DDR trainer for the RK3576"
date: 2026-09-19 18:25:00 +0000
---

It works. My own code initialises and trains LPDDR5 on the RK3576 at 2736 MHz, the same speed Rockchip's closed
trainer uses, and Linux boots on it and passes a memory stress test. I have run it on four boards with four
different memory chips. The source is here:
[github.com/cratof/rk3576-open-ddr-trainer](https://github.com/cratof/rk3576-open-ddr-trainer).

It is a first implementation and it is experimental. It does one frequency where the blob does four, it has run
only at room temperature, and there are things in it that I copied from the blob's behaviour without
understanding them. This post is the whole story in one piece: how I worked, where I got stuck, what I measured,
and what I still can't explain.

## What exists now

The trainer is about 31 KB of C with a little assembly and no dependencies. The boot ROM loads it into SRAM as
the first loader stage (the `0x471` slot from the [previous
post]({% post_url 2026-09-11-rock-4d-test-bench %})), it runs for well under a second, and it returns to the
boot ROM with the memory up. In between it:

1. starts a console and a timer,
2. prepares the SoC blocks around the two memory controllers,
3. initialises both channels at 528 MHz and asks the memory what it is: channels, ranks, die width, density,
4. initialises again at 2736 MHz with timings for what it found,
5. trains: a read-delay sweep, read and write training of every rank, a fine tuning step with a pseudo-random
   pattern (PRBS), scans of the reference voltages, and searches for receiver offsets,
6. sets the refresh timing and starts the PHY's periodic write training,
7. writes the address map and the memory description that U-Boot and Linux read,
8. tests the memory and prints the result.

This is the console of a good run on a board with 8 GB, shortened:

```
open-ddr rk3576 stage0 <build ID>
cpu: midr 410fd034 part d03, EL3, sctlr_el3 00c50838 (mmu 0, dcache 0, icache 0)
timer: ok, the counter counts (changed at read 3)
...
init: detection pass at WCK 528 MHz, 16-bit latencies, DLL lock 1d3 1d5
read ch0: rdlat 8, pass 4..18, ttot 6
detect ch0: 2 ranks, MR8 19 19, rows 16 16, 16-bit dies, 4096 MB
detect ch1: 2 ranks, MR8 19 19, rows 16 16, 16-bit dies, 4096 MB
init: final pass at WCK 2736 MHz, 16-bit latencies, DLL lock b2 b2
read ch0: rdlat 15, pass 5..17, ttot 7
prbs ch0 rd rank0: offset -3 -4, eye 32+26 37+28, 1 run
prbs ch0 rd rank1: offset -3 -4, eye 33+26 36+28, 2 runs
prbs ch0 wr rank0: offset +0 +0, eye 33+33 33+33, 1 run
...
mem ch0: walking-bit test at 40000000, 0 wrong words
CH0 RX Vref:25.8%, RX DQS Vref:32.4%, TX Vref:21.0%,21.0%
...
handover: OS_REG2 3bf53bf5, OS_REG3 30001005, 8192 MB
mem: address test over 8192 MB, 0 wrong words
stage6 done: training and memory tests pass on both channels
stage0 done, returning 0
```

The `ttot` that puzzled me in the blob's log two posts ago is in there too. It is the read delay that the sweep
settles on.
[docs/how-it-works.md](https://github.com/cratof/rk3576-open-ddr-trainer/blob/main/docs/how-it-works.md) in the
repository follows the code through every step and says for each one which section of the TRM it implements.

## The boards

| Board | Memory | Layout |
|---|---|---|
| Radxa ROCK 4D | SK hynix H58G56BK7BX068, 4 GB | 2 channels, 1 rank each, 16-bit dies |
| 8 GB board | SK hynix H9JCNNNFA5MLYR-N6E, 8 GB | 2 channels, 2 ranks each, 8-bit dies (byte mode) |
| 8 GB board, second revision | RS2G32LO5D4FDB-31BT, 8 GB | 2 channels, 2 ranks each, 16-bit dies |
| 8 GB board, third unit | SCY SL5D64G32C4A, 8 GB | 2 channels, 2 ranks each, 16-bit dies |

The ROCK 4D is the bench from the previous post. The other three are units of a second RK3576 board design with
8 GB. I don't name it here; the repository calls it "the 8 GB board" and so will I. Most of the trainer was
written on the first of them, and the ROCK 4D turned out to be the harder board.

## One command per experiment

Everything below came out of one loop: change the code, run it on the board, look at what happened. So the first
thing I built was that loop, before any DDR code. `make test` builds the payload, puts the board into Maskrom
mode, uploads the payload over USB, records the console, and prints one line:

```
PASS stage6-<build ID> (x0=0, 0.8 s)  runs/<date>-<time>-stage6-<build ID>
```

Every run gets a folder with the console log and, if I ask for it, a dump of all controller and PHY registers
read over SWD after the payload returned. Nothing is ever written to storage. A hang costs a timeout. Over this
work the loop ran many hundreds of times, near the end in unattended batches of a hundred.

The first payload did nothing with memory at all. It printed a line, reported any CPU exception with its
registers, and returned to the boot ROM. Then it read, without writing, the first words of every DDR block. That
was worth doing: a second tool read 1783 DDR registers over SWD in the state the boot ROM leaves, and 1745 of
them held exactly the reset value from the TRM. The 38 that differ are status fields and a few PLL and PHY
defaults. So the public TRM describes this silicon.

## Stage one: the TRM alone

I started [clean-room]({% post_url 2026-09-03-rk3576-ddr-trainer-blob-research %}): the TRM, a memory datasheet
and open-source code, without opening Rockchip's binary. The TRM gives the LPDDR5 initialisation as some forty
numbered steps, and I implemented them one at a time, each with its own check on hardware:

| TRM steps | What | Result on the board |
|---|---|---|
| 2 to 14 | clocks and resets at 24 MHz, PLLs in bypass | PHY reads back LPDDR5 mode |
| 15 to 21 | 37 controller timing registers, computed from the datasheet | all read back, controller acknowledges |
| 24 to 27 | handshake between controller and PHY | completes in about 5 us |
| 28 to 30 | start of the memory | both controllers report "normal operating mode" |

And then nothing. Every mode register read returned 0, on both channels, for every read latency I tried. The
PHY's read monitors stayed at 0 too. I could not tell whether my commands reached the memory at all.

I found one real thing while looking: the DDR pads come out of reset in a retention state, held by a register in
the PMU, and nothing in the TRM's sequence releases them. Releasing them changed nothing. I had a list of
further experiments, and each of them was a guess.

That code is still in the repository, in
[research/trm-only-bringup](https://github.com/cratof/rk3576-open-ddr-trainer/tree/main/research/trm-only-bringup),
with a note on where it stops.

## Stage two: watching the blob

At this point I gave up the clean-room rule. From here on I studied Rockchip's trainer itself (version 1.15): I
read its disassembly, and I recorded what it writes on real hardware. The repository says this at the top, lists
every source, and contains my notes and the recorded writes. It does not contain the binary or its disassembly.

The recording was the most useful single thing I did. The debugger sets hardware watchpoints on the controller,
PHY and clock register blocks. The CPU stops at every store into them, a script notes the code address, the
register and the value, performs the store, and lets the CPU go on. Each write costs about a tenth of a second,
so the blob's sub-second run takes 43 minutes. It still completes, and the result is an ordered list of all
25602 register writes of one cold start:

```
3ff8a4a0 W32 27228a00 00160016
# uart: ch0 ttot6
```

The first trace answered the question I was stuck on. **The blob never reads from the memory at 24 MHz.** It
does the reset and init steps with the PLL bypassed, as the TRM says, and then, before the first read, it
switches to the PLL at 528 MHz and waits for the PHY's DLL to lock. My code tried to read right after the init,
at 24 MHz with the DLL off. There were other differences as well: the blob programs the PHY's latencies, drive
strengths and reference voltages before the handshake, writes fourteen mode registers where I wrote one, and
uses the 1:1:2 clock mode at low speed. I never went back to find out which of these alone was fatal.

One more thing from the trace: the blob does not know what memory is fitted. It tries LPDDR4X, then LPDDR4, then
LPDDR5, each time with a full reset and init, and keeps the first one that answers.

## From their sequence to my code

A recorded sequence is not a trainer. It is right for one board at one moment. The work of the next stretch was
to replace every recorded value with code that computes it.

First my payload replayed the recorded init writes as they were. Then I replaced them block by block and
compared the register dump after my init with the dump after the replay. The values come from two places:

- **Timings.** The controller needs about thirty values that depend on the frequency: latencies, refresh
  intervals, command spacings. They turned out to be plain JEDEC formulas plus a few terms for the PHY. A small
  Python model computes them; it gives all thirty values the blob wrote at both frequencies I had traced, and it
  also matches the blob's tables for 534, 1320 and 1968 MHz. The build runs the model and generates a header.
- **Board values.** Drive strength, termination and reference voltages are properties of a board design. They
  are tables in the generator, taken from what the blob writes on the first 8 GB board.

When the two dumps were equal except for status fields, I deleted the replay.

## Training at 2736 MHz

The TRM's overview says the PHY has a built-in training engine, and that is how it works: software sets up a
training run, starts it, waits, and reads the results. The TRM describes read and write training well. It does
not describe the sweep that finds the read delay, the PRBS fine tuning, or the tuning of reference voltages and
receivers. For those my code does what the blob does. Command bus training, gate training and write levelling
are in the TRM, and the blob contains code for them, but the build I studied never calls them, and neither do I.

When the full sequence ran, the reference voltages my trainer chose were within one or two codes of what the
blob prints on the same board. Linux booted, at full speed, with everything loaded into RAM.

To compare the two trainers properly I made mine print the same table the blob keeps: the window of every data
line, read and write, in delay steps of about 2 ps. One command takes cold runs of both trainers alternately and
compares the averages. Mean window over all lines and the narrowest single line, in picoseconds:

| Board | Read, blob | Read, open | Write, blob | Write, open |
|---|---|---|---|---|
| ROCK 4D | 150 / 136 | 156 / 144 | 156 / 144 | 156 / 144 |
| 8 GB board | 146 / 130 | 151 / 140 | 148 / 127 | 149 / 129 |
| 8 GB board, second revision | not measured | 154 / 138 | not measured | 152 / 140 |
| 8 GB board, third unit | not measured | 151 / 140 | not measured | 150 / 136 |

Write windows are equal within the noise. My read windows come out 5 to 6 ps wider on both boards where I could
compare, and I don't know why. No single line is more than about 2 steps (4 ps) narrower than with the blob.

## Don't assume the memory

Up to here the code was written for one memory chip. The first 8 GB board has byte-mode dies, which use their
own latency tables, so even "LPDDR5 at 2736 MHz" is not one set of numbers. The trainer now makes a first pass
at 528 MHz with safe settings, reads mode register 8 of each rank, works out ranks, die width and density, and
then starts again at full speed with timings, address map and refresh settings for what it found.

The second revision and the third unit of the 8 GB board came later, with memory chips I had never seen. Both
ran on the first try with the code unchanged, and both passed the full test set.

The ROCK 4D was not like that.

## Problem one: the ROCK 4D forgot its data

The ROCK 4D has one rank per channel, and that needed a handful of small changes that I found by recording the
blob on this board too and comparing the two traces: a different termination code in the memory, a per-rank bit
in the PHY that must be off, things of that size. After that it trained and passed the memory test.

Then I added a test that the blob doesn't have: write a pattern to 256 MB, verify it, leave the memory alone for
30 seconds, verify again. The second verify found around a thousand wrong words. The memory was losing its data,
slowly, which is what missing refresh looks like.

But refresh was not missing, as far as I could see. The refresh registers held the same values as after the
blob. Switching the controller's refresh off on purpose gave the same count of wrong words. And the blob held
the data: I ran the same check as a second loader stage behind it, and it found 0 wrong words.

What found it in the end was not thinking but a transplant. With both trainers stopped at their end, I had a
register dump of each. A script wrote the blob's final PHY register values over my trainer's final state through
the debugger, and the memory held its data. Then I narrowed the set of transplanted registers until two were
left. They belong to **periodic write training**: once a second the PHY re-trains its write delays by itself.
The TRM lists it as a step after training. My trainer did not have that step.

With periodic write training on, the board holds its data. But see the open questions below, because this story
has a second half.

## Problem two: one cold run in twenty failed

Before publishing I did what I should have done earlier: long series of cold runs on each board. Until then a
board "worked" if it passed a few runs and a stress test. In the long series about one run in twenty failed:

| Payload before the fix | Cold runs | Failed |
|---|---|---|
| ROCK 4D | 40 | 1 |
| 8 GB board, third unit | 40 | 3 |

The failure was always the same. In the PRBS fine tuning the PHY measures the eye of a rank with a pseudo-random
pattern and reports the margins left and right of the centre. In the failed runs it reported the largest value
the field can hold, `0x3ff`, which is no measurement at all. My code repeated such a run at once, up to three
runs. All three failed, and the trainer gave up.

I built a version that prints every PRBS run, not only the final result. It showed that this is not rare:
**about 3 % of all PRBS runs fail, with a wide open eye**, and a repeat that starts immediately often fails too.
Three in a row is then only a matter of running often enough. I ruled out the two things that touch the bus in
the background: the failures stayed with the controller's temperature reads paused, and its periodic PHY updates
are off anyway.

Then I looked at the blob's traces again, and the repeats are there. In the trace from the ROCK 4D, 16 of its
149 PRBS runs are repeats; on the 8 GB board 31 of 282 (some of those are at the ends of its voltage scan, where
the eye really is closed). The blob makes up to three runs of a step, and after the third it carries on whatever
the result is. So Rockchip's trainer sees the same failed runs, and handles them by not looking too closely.

I did not want to copy that. What my trainer does now: it waits before a repeat, 1 ms the first time and twice
as long each further time, and allows up to 8 runs. If the last one still fails, the whole training fails with a
message. The console line of each step ends with the number of runs it took. With this, in a hundred cold runs
on each board:

| PRBS steps that took | ROCK 4D | 8 GB board, third unit |
|---|---|---|
| 1 run | 772 | 1545 |
| 2 runs | 27 | 53 |
| 3 runs | 1 | 2 |
| more | 0 | 0 |
| Cold runs passed | 100 of 100 | 100 of 100 |

This fix works around the failed runs. It does not explain them.

## What a review found

Before publishing I also read the whole code again against the TRM, line by line. It found bugs that no test had
shown:

- After a CPU exception the trainer returns an error code to the boot ROM, but it did not give back the
  registers the boot ROM expects to keep across the call.
- The check that the timer runs would have hung forever on a timer that doesn't.
- One training result of rank 1 was written to the wrong PHY offset, on top of an unrelated register.
- After changing the refresh timing the controller must be told to take the new values over, with a toggle bit.
  The last change of a run had no toggle after it.
- Several failure paths returned an error code without printing which step failed.

All fixed, and the register dump after a run differs from the one before the fixes only where a fix changes a
register.

## Test results

The tests, from short to long:

- **Walking bit and address test**, in every run: a word made from its own address in every 64 KiB of the
  memory, and every word of the first and last megabyte. It catches wrong address decoding and ranks or channels
  mapped onto each other.
- **Full pattern test**: every 64-bit word written and verified, then the inverse. About 5 minutes per pass for
  8 GB.
- **Retention check**: the 30-second test from above.
- **Linux from RAM**: the trainer, then U-Boot SPL, TF-A and a kernel with a small initrd, all over USB, and
  `stress-ng --vm 8 --vm-bytes 80% --verify`.

With the current code, on the two boards that are on my bench now:

| Test | ROCK 4D | 8 GB board, third unit |
|---|---|---|
| Cold runs | 100 of 100 pass | 100 of 100 pass |
| Full pattern test | 1 pass over 4 GB, 0 wrong words | 2 passes over 8 GB, 0 wrong words |
| Retention check, 30 s | 0 wrong words, 4 of 4 runs | not run |
| Linux from RAM with `stress-ng` | 2 min, passes, 3919 MB | 30 min, passes, 7937 MB |
| Time for one run | 0.6 s | 0.8 s |

The other two boards passed with the code as it was before the PRBS fix and the review, and I have not had them
back since:

| Test | 8 GB board | 8 GB board, second revision |
|---|---|---|
| Full pattern test, 2 passes over 8 GB | 0 wrong words | 0 wrong words |
| Linux with `stress-ng`, 30 min | passes, on the system installed on the board | passes, from RAM |
| Boot of the installed Linux, with the trainer and U-Boot loaded over USB | works | not tried |

The console logs of both trainers on each board, the window captures and the comparison tables are in
[results/](https://github.com/cratof/rk3576-open-ddr-trainer/blob/main/results/README.md). They were taken
before the last fixes; the README there says exactly which build made which file.

## What is not done

- **One frequency.** The blob also trains 534, 1320 and 1968 MHz and leaves the results for the kernel, so that
  Linux can change the memory speed at run time. My trainer trains 2736 MHz only. A kernel that wants to scale
  the DDR frequency will not find what it needs.
- **Low power.** No automatic power-down of idle memory, no resume from suspend.
- **LPDDR4 and LPDDR4X.** Not supported. The trainer stops with a message.
- **Boot from storage.** I have only ever loaded it over USB. It has not been written to flash and started by
  the boot ROM from there.
- **Corners.** Four boards, room temperature, at most 30 minutes of stress. No heat, no cold, no supply
  variation.
- **Other board designs.** The drive strength and termination tables are those of one board design. The ROCK 4D
  runs on them too, but that is a measurement on one more board, not a rule.

[docs/status.md](https://github.com/cratof/rk3576-open-ddr-trainer/blob/main/docs/status.md) has the full list,
including the code paths that are written and have never run.

## Open questions

These I could not answer, and I would be glad to hear from anyone who can.

**Why do PRBS runs fail with an open eye?** Three in a hundred, on two different boards with different memory,
in my trainer and in Rockchip's. Waiting a millisecond helps. I don't know what the PHY is waiting for.

**Why did the ROCK 4D lose data?** This is the second half of problem one. After all the fixes above I repeated
the experiment and left periodic write training out again. The memory kept its data, in 5 of 5 runs. The old
code without it loses data in 6 of 6. So I went looking for the change that made the difference:

| Code, with periodic write training left out | Runs that lost data |
|---|---|
| as before the review | 6 of 6 |
| that code with one group of fixes: entry, init or training | each lost data |
| all fixes, but PRBS repeats as before | 2 of 3 |
| current code | 0 of 5 |

No single change removes the loss, and in these few runs the one that seems to matter most is the pause before a
PRBS repeat, which has nothing to do with refresh or with write training. I don't understand this. Periodic
write training stays on, because the TRM lists it and the blob enables it, but I can no longer say that it is
what the board needed.

**Why is the PHY's ZQ fail flag set on boards that work?** The PHY calibrates its own drivers against a
reference resistor and has a status bit that the TRM calls the fail indication. On the ROCK 4D it is set in 86
of 100 runs, and all of those runs pass every test. It is set after the blob's run on an 8 GB board as well. My
trainer prints the flag and goes on.

**Why are my read windows wider than the blob's?** 5 to 6 ps on average, on both boards, with the window centres
about 2 steps later. Wider is not automatically better: it may mean I measure differently, not that I train
better.

**What do the unknown writes do?** A handful of writes in the SoC preparation go to security and firewall
registers that the TRM does not document, and one goes to a controller register that is not in the TRM's list.
They are in my code because the blob makes them. I have not tried leaving them out one by one.

**Is 2736 MHz allowed at all?** It is 5472 Mbit/s, and the TRM gives 4800 Mbit/s as the maximum for LPDDR5 on
this chip. The blob runs these boards at 5472 anyway, and I follow it.

## If you want to try it

You need an RK3576 board with LPDDR5, a way into Maskrom mode, a serial console, `rkdeveloptool` and LLVM:

```
make
rkdeveloptool db build/open-ddr-loader.bin
```

Read the warnings in the [README](https://github.com/cratof/rk3576-open-ddr-trainer#warnings) first. The trainer
sets drive strengths and voltages for one board design, and wrong values can damage hardware. It writes nothing
to storage, so a power cycle brings the board back to what it was. If you run it on a board I have not, I would
like to see the console log, whatever it says.
