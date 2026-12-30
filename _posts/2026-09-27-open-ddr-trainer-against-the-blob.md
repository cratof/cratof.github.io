---
layout: post
title: "The open RK3576 DDR trainer against the blob: speed and stability"
date: 2026-09-27 17:40:00 +0000
---

The [last post]({% post_url 2026-09-19-first-rk3576-open-ddr-trainer %}) ended with a trainer that works and a
test list that stopped at 30 minutes of `stress-ng`. That says my code brings the memory up. It does not say
whether the memory is as fast and as stable as behind Rockchip's blob. So I ran both trainers through the same
tests on the same boards and compared.

The short version: I found no difference in stability and almost none in speed. The one clear difference, a
random read that is 4 % faster behind my trainer, is not a win. It took me two tries to find out why.

All logs and the exact method are in the repository:
[results/comparison](https://github.com/cratof/rk3576-open-ddr-trainer/blob/main/results/comparison/README.md).

## What was compared

Two boards are on my bench: the Radxa ROCK 4D with 4 GB and a board with 8 GB, the third unit from the last
post. On each I ran the blob (`ddr-v1.15`) and my trainer in turns, both at 2736 MHz. Everything is loaded over
USB into RAM, so the only thing that changes between two runs is the first loader stage.

Four questions:

1. Does it start every time?
2. How long does the trainer take?
3. How fast is the memory in Linux?
4. Does a memory stress test find errors in an hour?

## 100 cold starts each

A cold start is the whole way from Maskrom: upload, training, return to the boot ROM. To make a start count for
more than "it returned 0", I put a small second stage behind the trainer that writes a pattern to 256 MB and
verifies it twice. I made 100 pairs per board: blob, mine, blob, mine.

| Board | Trainer | Passed | Time, median |
|---|---|---|---|
| ROCK 4D | blob | 100 of 100 | 0.92 s |
| ROCK 4D | mine | 100 of 100 | 0.62 s |
| 8 GB board | blob | 100 of 100 | 1.06 s |
| 8 GB board | mine | 100 of 100 | 0.75 s |

400 starts, no failure, no wrong word. The time is measured from the start of the upload to the return, so it
includes sending the payload. Mine is 0.3 s faster, and that is not skill: it trains one frequency and the blob
trains four.

One thing confused me here. The check stage took 37 s behind the blob and 16 s behind my trainer, for the same
256 MB. For a moment that looked like slow memory. It is the instruction cache: my trainer returns with it on,
the blob with it off, and the check stage runs its code from DRAM. I read the control register behind both to
be sure. It has nothing to do with the memory, so it is not in the table.

## Speed in Linux

Both trainers then booted the same kernel and initrd. I used two programs:
[tinymembench](https://github.com/ssvb/tinymembench) on one A72 core for copy, fill and the time of a random
read, and [STREAM](https://www.cs.virginia.edu/stream/) with 8, 4 and 1 threads. The CPU frequency was fixed at
the maximum. Five boots per trainer and board, alternating, because one boot tells you nothing about the spread.

Medians on the ROCK 4D; the 8 GB board looks the same:

| Measurement | Blob | Mine | Difference |
|---|---|---|---|
| `memcpy` | 5025 MB/s | 5040 MB/s | +0.3 % |
| `memset` | 15888 MB/s | 15892 MB/s | 0.0 % |
| STREAM Copy, 8 threads | 12527 MB/s | 12507 MB/s | −0.2 % |
| STREAM Triad, 8 threads | 11419 MB/s | 11432 MB/s | +0.1 % |
| Random read in a 64 MB block | 162.7 ns | 156.2 ns | −4.0 % |

Throughput is the same. STREAM and the fills differ by less than their own spread from boot to boot. The copies
of tinymembench are 0.3 % to 0.4 % faster behind my trainer on both boards, and one variant that copies through
a buffer 1.2 % to 1.6 %. That is real but too small to care about.

The random read is different. About 6 ns less behind my trainer, on both boards, in every boot, with ranges
that do not overlap. That needed an explanation, because I could not think of anything I do better than the
blob.

## Where the 6 ns come from

**First guess: power-down.** I knew of one difference in the end state. The blob switches on automatic
power-down of idle memory and I don't. Waking the memory costs a few nanoseconds, so this looked like the
answer.

To check it, I wanted to switch power-down off behind the blob in the running Linux and measure again. That did
not work: the board stopped answering at the first read of the controller register. I assume these registers
are closed to the normal world, and did not look further.

So I wrote another small second stage, which runs right after the trainer at the same privilege level. It times
single reads at random addresses with the data cache off, after a pause of chosen length, and then repeats the
measurement with settings switched off. With power-down off, a read behind the blob got faster, but it was
still 9 to 11 ns slower than behind my trainer. Power-down was only part of it.

**Second guess: something in the training result.** I dumped all DDR registers after each trainer and compared
them. The trained delays differ by a few steps of about 2 ps, which cannot make 9 ns. But the list also showed a
group
of bits in the DDR_GRF block that the blob sets and I leave at zero. The TRM calls five of them
`ddrctl_axi_cg_en`: automatic gating of the clocks of the controller's AXI ports.

I added them to the test, one step at a time. Time of one read on the ROCK 4D, in nanoseconds:

| Trainer | Setting | Reads back to back | Read after 1.6 µs idle |
|---|---|---|---|
| blob | as it left the system | 213.4 | 229.0 |
| blob | power-down off | 210.8 | 208.4 |
| blob | and AXI clock gating off | 202.4 | 199.1 |
| mine | as it left the system | 200.1 | 199.8 |

With both switched off, a read behind the blob takes the same time as behind my trainer, within a nanosecond.
These numbers come from a bare loop without caches, so they are larger than the ones in Linux; the differences
are what matters:

- The AXI clock gating costs 8 to 9 ns on every read.
- Power-down costs about 21 ns on a read that comes after the memory was idle, and 2 to 3 ns when reads follow
  each other closely.

So the blob trades a little latency for power, on purpose, and my trainer is faster only because it saves
nothing. On a battery device the blob's choice is probably the right one. I have not measured how much power it
saves.

## One hour of stress, twice

Last question. Per trainer and board, two fresh boots:

- [stressapptest](https://github.com/stressapptest/stressapptest) for one hour over 80 % of the memory with 8
  threads,
- four [memtester](https://pyropus.ca./software/memtester/) processes for one hour, one on each A72 core,
  together over 80 % of the memory.

| Board | Trainer | stressapptest | memtester |
|---|---|---|---|
| ROCK 4D | blob | pass, 35.0 TB copied, 0 errors | 0 failures |
| ROCK 4D | mine | pass, 34.9 TB copied, 0 errors | 0 failures |
| 8 GB board | blob | pass, 38.6 TB copied, 0 errors | 0 failures |
| 8 GB board | mine | pass, 38.5 TB copied, 0 errors | 0 failures |

Eight hours in total, no error, and no error line in the kernel log. The SoC of the ROCK 4D reached 87 °C in
these runs, so the memory next to it was at least warm.

## What this does not show

- One unit of each board, at room temperature. No heat chamber, no cold, no second sample.
- Hours, not days.
- One frequency. A kernel that changes the memory frequency at run time needs the blob's other three set
  points, and the kernel I use does not do that anyway.
- Nothing about power. This is now the most visible gap: the blob's end state saves power and mine does not.

## What I take from it

For a board that is plugged into the wall, I can now say that my trainer gives the same memory as the blob:
same throughput, no errors in the tests I ran, and it starts as reliably. I could not say that a week ago.

The comparison also gave me the next task. The two settings that cost the blob its 6 ns are a few register
writes, and I now know which. The plan is to add the low-power end state as an option, and then to measure what
it saves on an idle board, so that the choice between latency and power is made with numbers on both sides.
