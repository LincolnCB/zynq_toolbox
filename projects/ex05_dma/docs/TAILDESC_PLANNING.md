# Recycled Descriptor Rings: Test Plan

This is the plan for proving out recycled MCDMA descriptor rings in `ex05_dma` before they go into `rev_d_shim`. Today, every run in both projects builds a full descriptor chain, writes `TAILDESC` once, and lets the engine run to the end. Streaming (see `../../rev_d_shim/docs/DMA_PLAN.md`, Deferred, and `../../rev_d_shim/docs/COMPILED_RUN_FORMAT.md`) needs each channel to run indefinitely on a fixed ring: software refills or drains buffers the engine has finished with and advances `TAILDESC` to hand them back. ex05 has the same MCDMA configuration as rev_d and per-channel pacers that can slow or pause a stream, so it's the right place to pin the engine's behavior down.

Status: plan only. Nothing here is built or run yet.

## What's already known

The research pass (`../../rev_d_shim/docs/MCDMA_RING_ANSWERS.md`, answering `../../rev_d_shim/docs/MCDMA_RING_QUESTIONS.md`, including its verification section against PG288 v1.2 and the driver sources) and the built IP configuration in `tmp/snickerdoodle_black/1.0/ex05_dma/.../system_mcdma_0.xci` give this starting point. Everything below is documented or in driver source unless marked inferred; none of it is confirmed on this hardware yet.

- Writing `TAILDESC` on a running channel is supported and just moves the point where the engine pauses; the tail descriptor itself is processed. A write to an idle channel restarts descriptor fetching. PG288's "Descriptor Management" describes exactly the recycle-completed-descriptors-then-advance-the-tail pattern used here.
- Once a channel's Fetch bit (per-channel control bit 0, `CH.RS`) is set, it shouldn't be cleared and `CURDESC` can't be reprogrammed. So the tail write is the only documented way to resume an idle channel; anything else means a full reset.
- The engine pauses after the descriptor whose address equals the tail. A tail the engine has already passed isn't a stop point, so it would run on around the ring. (inferred)
- Fetching a descriptor whose Complete bit is still set is a stale descriptor: `SGIntErr` latches and the engine halts, in both directions. With `C_ENABLE_MULTI_CH_RESET` 0 (this build), that halts every channel and the MCDMA has to be reset and reprogrammed, and an error on any channel asserts every channel's interrupt.
- On an MM2S descriptor, 0x18 is the control sideband word (TID and TUSER) and the status word with Complete is at 0x1C. On S2MM, status is at 0x18. PG288, the `embeddedsw` driver and the mainline driver all agree. Every ex05 and rev_d tool reads 0x18 in both directions: rev_d's `poll_complete` falls back to the engine-idle bit after 10 ms, and the ex05 tools only check S2MM.
- S2MM drops whole packets for a channel with no descriptor available, unless "Disable Packet Drop" is on. PG288 lists that option as `C_ETHERNET_DMA` (hidden in the GUI), 0 in both builds. With it on, an enabled channel waits for a descriptor instead. Drops are counted per channel in `S2MM_CHxPKTDROP_STAT` (channel base + 0x18, cleared on read) and across channels at 0x514.
- There's no cyclic mode in the channel control register. The IP carries an undocumented `C_SUPPORT_CYCLIC_BD` parameter (0), which isn't used here.
- The build's MM2S scheduler is WRR with every weight at 1, which switches channels at each end-of-packet descriptor -- per descriptor here, since each MM2S descriptor is its own SOF|EOF packet.
- The completion interrupt threshold counts end-of-packet descriptors, so that's also one per descriptor.

## Questions the tests settle

1. Where MM2S records Complete. The documentation says 0x1C; this is a one-time check before the existing tools are changed.
2. Whether extending the tail on a channel that's actively moving data keeps it running with no gap, in both directions.
3. Whether a channel that has gone idle at its tail resumes on a tail-only write, starting at the descriptor after the old tail, and what `CURDESC` and the per-channel status read while it's idle.
4. What a stale descriptor (Complete still set) does: which error bits latch, whether every channel halts, whether the interrupt fires, and whether the existing halt/reset sequence recovers.
5. What S2MM does when a channel runs out of descriptors -- drops with this build, and stalls with `C_ETHERNET_DMA` 1 -- and whether a stalled S2MM channel blocks the others on the shared stream.
6. Whether a recycled ring in both directions on every channel runs byte-exact for minutes at mixed rates, and how close software comes to the engine when it polls at a realistic interval.

One optional probe covers what the documentation leaves open:

7. How many descriptors past the current one the engine prefetches.

The ring discipline below doesn't depend on the answer -- it never touches queued descriptors -- so it's a cheap extra rather than a blocker.

One stalled channel probably stalls MM2S for every channel, since the engine switches channels only at packet boundaries on a single output stream. That's accepted as-is rather than tested: channels run close to symmetrically in normal use, and a DAC that runs dry trips the SPI-side underflow check and shuts everything down regardless of which channel caused it.

## The ring discipline under test

This is the model rev_d would adopt, so the tests exercise exactly it.

- Each channel and direction owns a ring of N descriptors linked in a circle, each pointing at a fixed buffer. The buffers are one packet each (256 words, matching rev_d).
- Software tracks a done index (the next descriptor to check for Complete) and a tail index (the last descriptor handed to the engine). Between the tail and the done index -- the descriptors the engine has finished -- software owns everything. From the done index through the tail, the engine owns everything, and software never reads or writes those descriptors beyond checking the done index's Complete bit.
- To recycle a descriptor, software takes it once Complete is set, reads or refills its buffer, clears the status word (and, on S2MM, the received-length and SOF/EOF bits that live there), rewrites the control word, issues a memory barrier, and then writes `TAILDESC` with that descriptor's address. Recycling always moves forward around the ring, so the new tail is always ahead of the engine and can never be a descriptor it has already passed.
- `CURDESC` is written only at the first start and after a reset.
- Memory is mapped non-cached through `O_SYNC`, as in rev_d, so there are no cache syncs and a barrier is enough before the tail write. With 32-bit addressing there's no tail MSB register. The existing tools write 0x14 anyway; the ring code drops that write unless test 1 shows it's needed.
- Completions are polled on a timer, not taken as interrupts. At 256-word packets, an interrupt per descriptor would be thousands per second per channel. The interrupt stays the fault path, as in rev_d.

## Test tool

One new program, `software/dma-ring/dma-ring.c`, with a subcommand per test. It takes its register model, `u-dma-buf` mapping and `pl-reg` access from the existing tools, switches the region to a non-cached `O_SYNC` mapping, and uses `/dev/rate_cfg` / `/dev/rate_sts` to pace channels and `/dev/buf_reset` plus the soft reset for teardown. The 4 MiB `udmabuf0` region is enough: 8 channels x 2 directions x 64 descriptors x 1 KiB is 1 MiB of buffers, plus 64 KiB of descriptors.

Payloads use a self-checking pattern: word = `(channel << 24) | (sequence & 0xFFFFFF)`, with the sequence continuing across buffers and laps. A checker on the S2MM side can confirm order and continuity one buffer at a time, so a soak never has to keep the whole stream. Any gap, repeat or channel mix-up shows up as a sequence break, and every run ends by printing the full register state on failure: common and per-channel status, `CURDESC`, `TAILDESC`, the error registers, and the drop counter.

Subcommands, in the order to run them:

- `probe` (question 1). Send one 256-word MM2S packet looped to S2MM on one channel. Then dump all 16 words of both descriptors and the per-channel status registers. Expected: MM2S Complete at 0x1C with the transferred length, S2MM at 0x18. This also confirms the per-channel idle bit, which test 3 relies on.
- `extend` (question 2). Pace one channel to roughly 2k beats/s with `rate_cfg`, queue only the first half of a 64-descriptor ring in each direction, and start. While the engine is partway through, write the tail out to the full ring, and repeat that a few times in steps. Expected: the sequence check passes and `rate_sts` beat counts keep rising with no stall, and the per-channel idle bit is never seen set while descriptors are still queued. Run it once on MM2S alone (S2MM fully queued) and once on S2MM alone, so a failure points at one direction.
- `resume` (question 3). Queue 8 descriptors, let them complete so the channel goes idle, record `CURDESC` and status, then recycle 8 more and write only the tail. Expected: the transfer picks up at descriptor 8 with the sequence intact. PG288 rules out rewriting `CURDESC` or clearing the per-channel Run/Stop on a started channel, so if the tail write alone doesn't resume it, the result is that an idle channel needs a full reset -- which would make running dry a fault in rev_d rather than a recoverable pause.
- `stale` (question 4). Run a ring, then on purpose move the tail onto a descriptor whose Complete bit wasn't cleared. Record the error and status bits on that channel, on a second channel running alongside, and whether `/dev/mcdma_irq` fired. Then run the `halt-reset` sequence and confirm a clean ring run afterward. Do this once per direction. Writing a tail the engine has already passed is a variant of the same case and can run as a second pass.
- `starve` (question 5). Run S2MM with fewer descriptors than MM2S sends on one channel, while a second channel runs a normal ring. With the current build, expect the starved channel's drop counter (`S2MM_CHxPKTDROP_STAT`) to climb, the starved channel to lose whole packets, and the other channel to stay clean. Then rebuild with `C_ETHERNET_DMA` 1 (below) and rerun: expect the starved channel to stall rather than drop, and observe whether the other channel stalls too. Recycling the missing descriptors should release the stall with no data lost.
- `soak` (question 6). Rings in both directions on every channel, each channel paced at a different rate (including one near full rate and one that pauses on and off), with software polling every `--period` ms (default 10, which is rev_d's planned wake interval) for `--seconds` (default 300). Report the per-channel sequence check, how many descriptors were still queued ahead of the engine at the worst moment, the longest time from a descriptor completing to software recycling it, and any idle-at-tail events. The low-water mark of queued descriptors is the number that sizes rev_d's ring: it has to stay above zero with margin at the slowest wake interval you'll tolerate.
- `prefetch` (question 7, optional). Queue a ring, pause the channel with `rate_cfg` so the engine stops partway, then change the buffer address on the descriptors just ahead of the current one. Unpause and see which changes took effect. The first descriptor whose change is honored marks the prefetch depth.

## Build variants

The plan needs two bitstreams. The current build (`C_ETHERNET_DMA` 0) runs every subcommand. A second build with `C_ETHERNET_DMA` 1 reruns `starve` and `soak`. To make that a one-line switch, `block_design.tcl` gets a Tcl knob, `s2mm_disable_drop` (default 0 until the second build is checked), passed through as `C_ETHERNET_DMA`. PG288 documents the parameter, but it's hidden in the IP's GUI, so check that the generated `.xci` shows the new value.

## What carries back to rev_d

Depending on the results, these are the changes rev_d would need:

- The MM2S Complete offset, fixed in `dma_ctrl.c`'s descriptor struct and `poll_complete` (and in the ex05 tools for consistency). If it's 0x1C, rev_d's MM2S sends stop waiting out the 10 ms idle fallback, which should speed up DMA calibration.
- `C_ETHERNET_DMA` 1 in rev_d's `block_design.tcl`, if `starve` shows the stall behavior. That makes running out of S2MM descriptors stall the stream and then fault on ADC overflow, as `DMA_CAPTURE_PACKING.md` assumes, instead of silently dropping packets. If the setting doesn't work, the fallback is to treat a nonzero drop counter as a fault in the run loop.
- The ring discipline and resume procedure as shown by `extend` and `resume`, implemented in a ring layer in `dma_ctrl.c` that serves both the MM2S refill and the S2MM capture.
- A ring size and poll interval from `soak`'s low-water mark.
- The stale-descriptor and starvation outcomes, written into rev_d's fault handling so each is either impossible under the discipline or caught by the existing halt path.

## Results

To be filled in as the subcommands run on hardware.
