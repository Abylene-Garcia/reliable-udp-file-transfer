# Reliable File Transfer over UDP

A Java sender that delivers a file correctly over UDP, which can drop, delay, duplicate, and reorder packets. It implements a **Go-Back-N sliding window** with cumulative ACKs, **fast retransmit** on three duplicate ACKs, **Jacobson/Karels** adaptive retransmission timeouts, **Karn's algorithm** for RTT sampling, and **AIMD congestion control** (slow start, then additive increase with multiplicative decrease on loss).

Built for CSC 138 (Computer Networks) at Sacramento State, Fall 2026. The graded submission passed all 14 autograder tests, including timeout recovery, fast retransmit, Karn, reordering, high delay, limited bandwidth, and a combined stress test.

## What I built vs. what was provided

**I implemented** the protocol logic in `sender.java`:

| Method | Responsibility |
|---|---|
| `sendStep()` | One tick of the send loop: check the single retransmission timer, fill the window, and choose how long to sleep (1–10 ms) before the next check |
| `fillWindow()` | Send new segments while `nextSeqNum < base + min(cwnd, maxWindow)`; start the timer only when the in-flight set goes from empty to non-empty |
| `handleAck()` | Classify each ACK as advancing, a qualifying duplicate (`base - 1` while data is outstanding), or stale, and ignore stale ones |
| `handleAdvancingAck()` | Slide `base`, take an RTT sample only if Karn allows it, apply congestion-window credit, and restart or stop the timer |
| `handleDuplicateAck()` | Count duplicates; on exactly the third, halve the window and fast-retransmit `base` once |
| `handleTimeout()` | Double the RTO (capped at 60 s), collapse `cwnd` to 1, and resend every outstanding segment in order |
| `applyAckCredits()` | Slow start below `ssthresh`, then +1 segment per full window of ACKs (additive increase) |
| `updateRtt()` | Jacobson/Karels EWMA: `RTO = estimatedRTT + 4 × deviation`, clamped to [100 ms, 60 s] |

**Provided by the course** (included so the repo runs out of the box): the rest of `sender.java` (argument parsing, segmenting and Base64 framing, socket I/O, the ACK-reader thread, and log formats), plus `receiver.java`, the impairment `proxy.java`, and `test-transfer.sh`.

## Architecture

```text
 sender.java ──DATA──> proxy.java ──DATA──> receiver.java
     ^                (drop / delay /           │
     │                 reorder / throttle)       │
     └──────────ACK────────<─────────ACK─────────┘
```

The wire protocol is plain text over UDP: `BEGIN <id> <name> <segments> <md5>`, then `DATA <id> <seq> <base64>` (1,000-byte segments), then `END <id>`. The receiver replies `ACK <id> <n>`, meaning "I have every segment through `n`." It accepts only the next in-order segment and discards anything ahead of a gap. The receiver checks the MD5 of the reassembled file before writing it.

Two threads share sender state under one lock: the **main thread** sends and checks the timer, and an **ACK-reader thread** processes incoming ACKs.

## Design decisions

- **One timer, not one per segment.** Go-Back-N needs a timer only for the oldest unacknowledged segment. It starts when the window goes from empty to non-empty, restarts whenever `base` advances, and stops when everything is acknowledged.
- **Karn's algorithm.** Once a segment has been retransmitted, an ACK for it can't say which copy arrived, so the RTT would be ambiguous. My code takes an RTT sample only when the acknowledged segment was never retransmitted. The flag is sticky, so a single retransmission permanently disqualifies that segment.
- **Exponential backoff that a clean sample resets.** Each timeout doubles the RTO. The next valid RTT sample recomputes it from the Jacobson/Karels estimate, so one bad stretch doesn't leave the sender slow for the rest of the transfer.
- **Fast retransmit fires once per `base`.** I track `fastRetransmittedBase` so that a fourth or fifth duplicate ACK for the same hole doesn't trigger another resend or cut the window again.
- **Credit-based additive increase.** In congestion avoidance, `cwnd` grows by one only after a full window's worth of ACKs (`caAckCredits >= cwnd`), which keeps growth linear per round trip even when one cumulative ACK covers several segments.

## Build and run

Requires **Java 21+**. Every file runs in Java's single-source mode, so there is no build step.

**Quick test** (starts a receiver and proxy, sends the file, and checks the bytes match):

```bash
head -c 50000 /dev/urandom > sample.bin
MAX_WINDOW=8 bash test-transfer.sh sample.bin --delay-ms 15 --drop-data-once 5
```

The script uses `timeout`. On macOS, install it with `brew install coreutils`.

**Manually, in three terminals:**

```bash
mkdir -p out
java receiver.java 9000 out
java proxy.java --listen-port 9001 --receiver-host 127.0.0.1 --receiver-port 9000 --delay-ms 15 --data-loss 10
java sender.java 127.0.0.1 9001 sample.bin --max-window 8
```

## What the logs show

**Clean link** (15 ms delay, 50 segments): slow start grows `cwnd` from 1 to the window cap of 8 with no loss.

```text
STATS segments_sent=50 retransmissions=0 dup_acks=0 timeouts=0 final_cwnd=8 avg_rtt=35.089 total_time=412.608
```

**One dropped segment** (`--drop-data-once 5`). This trace shows fast retransmit, Karn, and Go-Back-N recovery together:

```text
SEND seq=10 size=1000
DUP_ACK ack=4 count=1
DUP_ACK ack=4 count=2
DUP_ACK ack=4 count=3
FAST_RETRANSMIT seq=5
CWND cwnd=3 ssthresh=3 phase=congestion_avoidance
RESEND seq=5 reason=fast_retransmit
DUP_ACK ack=4 count=4
DUP_ACK ack=4 count=5
ACK ack=5
TIMEOUT base=6 resending=5 rto_before=123.805 rto_after=247.611
CWND cwnd=1 ssthresh=2 phase=slow_start
RESEND seq=6 reason=timeout
...
RESEND seq=10 reason=timeout
ACK ack=6
```

What is happening:

1. Segment 5 is dropped, so segments 6–10 each produce a duplicate `ACK 4`. On the **third** duplicate, the sender halves the window and resends only segment 5. The 4th and 5th duplicates are counted but don't trigger another resend.
2. `ACK ack=5` has **no `rtt=` field**. Segment 5 was retransmitted, so Karn's rule correctly suppresses the sample.
3. The ACK only reaches 5, not 10, and a timeout follows. This is Go-Back-N's main weakness: the receiver had **discarded** segments 6–10 because they arrived after a gap, so the sender must resend all five. A selective-repeat receiver that buffered them would have recovered with the single fast retransmit.

**10% random loss plus reordering:** the file still arrives byte-for-byte identical (MD5 verified), after 35 retransmissions. The trace shows the RTO doubling on back-to-back timeouts (158 → 317 → 635 ms), then falling back to the 100 ms floor once clean samples resume.

## Limitations and what I'd improve next

- **Go-Back-N wastes bandwidth on loss.** As the trace shows, one lost segment can cost a whole window of resends. Selective acknowledgments (SACK) with a buffering receiver would fix this.
- **A 1–10 ms polling loop instead of an event-driven timer.** It is simple and correct, but a `ScheduledExecutorService` or a blocking wait with a timeout would avoid waking up when there is nothing to do.
- **The window is capped at 32 segments by the assignment.** On a high-bandwidth, high-latency path, that cap, not congestion control, would limit throughput.
