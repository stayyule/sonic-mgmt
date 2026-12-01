# SONiC AI Workload Benchmark Test Plan

### Authors: Kamal Sahu (Keysight Technologies), Eric Yu (Keysight Technologies) and Vineet Mittal (Microsoft)

This document describes the AI workload (collective) benchmark test cases for SONiC, which use the 2x2 Clos topology below. It complements the [SONiC RoCEv2 Test Plan](RoCEv2_test_plan.md).

## Test Topology – Collective benchmark with 2x2 Clos fabric

- Two leaf switches and two spine switches forming a two-tier 2x2 Clos fabric. Every leaf connects to every spine.
- Each leaf has *U* uplinks (*U*/2 links to each spine), where *U* is an input parameter. For a non-blocking fabric, *U* equals the number of tester-facing ports of the leaf (1:1). There are 2*U* leaf–spine links in total.
- All leaf–spine links use the same link speed as the tester-facing ports.
- The tester emulates two hosts with *R* ranks each (2*R* tester ports in total), where *R* is an input parameter. Host 1 (Rank 0 to *R*−1) connects to Leaf 1 and Host 2 (Rank *R* to 2*R*−1) connects to Leaf 2.
- The reference setup uses *R* = *U* = 8: 16 tester ports, 8 uplinks per leaf (4 links to each spine) and 16 leaf–spine links.
- Used for the collective benchmark test cases that need multiple equal-cost paths, such as load balancing and link failover.

```mermaid
graph TD
    S1[Spine 1]
    S2[Spine 2]
    L1[Leaf 1]
    L2[Leaf 2]
    H1[Host 1: Rank 0 to R-1]
    H2[Host 2: Rank R to 2R-1]
    S1 ---|U/2 links| L1
    S1 ---|U/2 links| L2
    S2 ---|U/2 links| L1
    S2 ---|U/2 links| L2
    L1 --- H1
    L2 --- H2
```
## Test Case 1 – Collective Load Balancing Benchmark

### Objective

- Benchmark how evenly the inter-host traffic of a collective benchmark is distributed across the leaf–spine links of the Clos fabric, under different collectives, algorithms, QP counts and load-balancing modes, for the selected transport (RoCEv2 in this version). This test case is a benchmark and has no pass/fail criteria.
- Compare ECMP, packet spray and, where the DUT supports it, the ASIC-specific dynamic load balancing in terms of link-utilization fairness (Jain's Fairness Index, JFI), DUT buffer occupancy (queue and shared-buffer watermark) and the tail message latency measured by the tester (P90, P99 and P99.9).

### Topology

- Uses the Test Topology (2x2 Clos, 2 hosts with *R* ranks each, *U* uplinks per leaf).

### Transport

- The transport protocol is an input parameter of this test case. This version of the test plan covers **RoCEv2**. Another transport can be added later by defining its entries in the table below. The test steps, the definition of JFI and the recorded metrics do not change.
- The transport-specific items are listed below with their RoCEv2 values. The terms QP, PFC, ECN, OoO, NAK and sequence error used in this test case are the RoCEv2 terms. For another transport, use the equivalent item of that transport.

| Item | RoCEv2 |
| --- | --- |
| Connection per rank pair | Queue Pair (QP) |
| Lossless transport and congestion signaling | PFC and ECN/CNP on Queue 3 |
| Out-of-order delivery (packet spray, dynamic load balancing) | OoO support on the tester |
| Error indications | NAK packets, sequence errors |
| Payload size (IB MTU) | 2 KB, 4 KB or 8 KB (swept) |
| Traffic class | DSCP 3 (Queue 3) |

### Test Parameters

The parameters of the benchmark are listed below. **Swept** parameters take every value of their list, so that the results of the combinations can be compared. The other parameters are fixed for a run and shall be recorded with the result.

| Parameter | Type | Values |
| --- | --- | --- |
| Transport | Fixed | RoCEv2 |
| Load-balancing mode | Swept | ECMP, packet spray, dynamic load balancing (ASIC-specific, one or more modes) |
| Collective | Swept | All-to-All, All-Reduce, Gather with root Rank 0, Gather with root Rank *R* |
| Collective algorithm | Fixed per collective | Input parameter (All-Reduce ring and tree use the NCCL default channels) |
| QPs per rank pair | Swept | Input list, for example 1, 8 and 16 |
| Ranks per host (*R*) | Fixed | Input parameter, reference value 8 |
| Uplinks per leaf (*U*) | Fixed | Input parameter, reference value 8 |
| Data size (X) | Fixed | Input parameter, GB per collective |
| Iterations (N) | Fixed | Input parameter |
| Iteration gap | Fixed | Input parameter, idle time between two iterations of the collective |
| Payload size (IB MTU) | Swept | 2 KB, 4 KB and 8 KB |
| Intra-host interconnect bandwidth | Fixed | Input parameter |
| Dynamic load-balancing parameters | Fixed per mode | ASIC-specific, for example the flowlet inactivity timer |

### Prerequisites

1. Configure the DUT with the following queue assignments:
   - **Queue 3:** Lossless queue.
   - Enable **PFC** and **ECN marking** on the lossless queue.
2. Use **DSCP 3** for the data traffic, which maps to **Queue 3** in the SONiC default `DSCP_TO_TC_MAP`.
3. Configure the number of equal-cost paths on the DUT:
   - Each leaf shall install **all *U* uplinks** as members of the ECMP group (for example, the BGP maximum-paths / ECMP width shall be at least *U*). The configured width shall be recorded in the test report.
   - For packet spray, all *U* uplinks of each leaf shall be members of the spray group.
   - The number of QPs is configured **per rank pair**, and the collective itself has many communicating rank pairs, so the total number of flows seen by the DUT is the number of inter-host rank pairs of the collective multiplied by the QPs per rank pair. The QPs per rank pair is swept in the test scenarios (see below), for example 1, 8 and 16 (input list). The QPs per rank pair and the resulting total number of inter-host flows shall be recorded with every result.
4. Configure the collective benchmark with the following parameters:
   - **Collective and algorithm:** All-to-All, All-Reduce and Gather, each with its algorithm (input parameter). Every scenario shall be run for all three collectives, because their inter-host traffic patterns are very different: All-to-All has many inter-host rank pairs, All-Reduce has far fewer, and Gather is an incast. The collective, the algorithm and the rank order used shall be recorded. For the All-Reduce **ring** and **tree** algorithms, the number of channels is the **NCCL default** and is not tuned.
   - **Gather (incast):** all ranks send their data to one root rank. Gather is run twice, with a different root each time:
     - **Root = Rank 0 (Host 1):** the *R* ranks of Host 2 (Rank *R* to 2*R*−1) send to Rank 0 through the DUT (*R*:1 incast). The inter-host data flows from Leaf 2 through the spines to Leaf 1.
     - **Root = Rank *R*, the first rank of Host 2:** the *R* ranks of Host 1 (Rank 0 to *R*−1) send to Rank *R* through the DUT (*R*:1 incast). The inter-host data flows from Leaf 1 through the spines to Leaf 2.

     In both runs the data of the other ranks of the root's own host stays inside that host and is not sent to the DUT, all the inter-host data flows in one direction, and it converges on the single port of the root rank.
   - **Data size:** X GB per collective (input parameter).
   - **Iterations:** N iterations per scenario (input parameter).
   - **Payload size (IB MTU):** swept over **2 KB**, **4 KB** and **8 KB**. The MTU of the DUT ports shall be large enough for the payload plus the headers. The payload size shall be recorded with every result.
   - Data traffic shall use **DSCP 3** (Queue 3).
   - **Intra-host traffic:** the collective traffic between the ranks of the same host (which goes over the host-internal interconnect, for example NVLink, in a real server) is emulated inside the tester, and the interconnect bandwidth is an input parameter. This traffic is not sent to the DUT. Only the traffic between ranks of different hosts (Rank 0 to *R*−1 ↔ Rank *R* to 2*R*−1) is sent as traffic of the selected transport through the DUT, so the JFI and buffer measurements refer to this part only.
5. Collect the transmit byte counters of every leaf–spine interface in both directions (leaf-to-spine and spine-to-leaf) from the DUT, because the leaf–spine links are not visible to the tester:
   - Use gNMI streaming telemetry on `COUNTERS_DB` (**STREAM** subscription, **SAMPLE** mode) with a sample interval of **1 second**, which is the minimum interval supported by SONiC.
   - The `PORT_STAT` flex counter polling interval (default 1 s) determines how often the counters are updated. Set it to 500 ms or lower so that every 1-second sample contains fresh counters, and verify it with `counterpoll show`.
   - Calculate the byte rates from the counter deltas and the timestamps of the notifications, not from the nominal sample interval.
6. Enable the collection of buffer statistics on the DUT: the **Queue 3 watermark** (queue occupancy peak) and the **shared buffer pool / headroom watermark** on every leaf and spine.
   - The default polling interval of the watermark flex counters is 60 s, which is longer than an iteration. Set it to 1 s (for example `counterpoll watermark interval 1000`) and verify it with `counterpoll show`.
   - Use the **user watermark**, which is cleared only manually. Clear it (for example `sonic-clear queue watermark unicast` and `sonic-clear priority-group watermark headroom`) before the start of each scenario, and wait at least one polling interval after clearing.
7. Enable the **message latency** measurement on the tester for the inter-host traffic, so that the **P90**, **P99** and **P99.9** message latency can be reported for every run.

### Definition of JFI

For *n* leaf–spine links of one direction, with the bytes *x<sub>i</sub>* transmitted on link *i* during the measurement window:

JFI = (Σ x<sub>i</sub>)² / (n × Σ x<sub>i</sub>²)

- JFI is calculated separately for the leaf-to-spine direction (*n* = 2*U*, *U* per leaf) and for the spine-to-leaf direction (*n* = 2*U*).
- For a collective whose inter-host data flows in one direction only, such as **Gather**, only the links that carry the data are included: the *U* uplinks of the sending leaf (leaf-to-spine, *n* = *U*) and the *U* downlinks to the receiving leaf (spine-to-leaf, *n* = *U*). The sending leaf is Leaf 2 when the root is Rank 0, and Leaf 1 when the root is Rank *R*. The opposite direction carries only ACK traffic and is excluded.
- JFI is 1 for a perfectly even distribution and 1/*n* when all traffic is on a single link.
- **Overall JFI:** calculated on the bytes transmitted during the whole measurement window, which covers all iterations of the collective. The gaps between iterations carry no traffic and do not change it.
- **Per-interval JFI:** the same formula applied to the bytes transmitted in each sampling interval. Intervals in which no traffic is sent (the gaps between iterations) are excluded, because the JFI is undefined for them. The overall JFI can hide a transient imbalance inside an iteration (for example traffic concentrated on a few links first and the remaining links used later), and the **minimum per-interval JFI** exposes it.
- **Per-link rates:** JFI is a single summary value and can hide a few overloaded links. Record the average rate of **every** leaf–spine link over the measurement window (2*U* links per direction, or *U* per data-carrying direction for Gather), as a percentage of the link speed, together with the maximum, the minimum and the mean of the rates of each direction. A large gap between the maximum and the mean indicates hot links that can congest first.

### Test Scenario 1 – ECMP

1. Configure the DUT with **ECMP** (flow-based hashing) across the leaf–spine links.
2. Clear the DUT watermarks, start the collective benchmark and run N iterations.
3. Collect the byte counters of all leaf–spine links and calculate the overall JFI and the minimum per-interval JFI of both directions, and the per-link rates.
4. Collect the DUT queue and shared-buffer watermarks.
5. Repeat steps 2–4 for every collective (All-to-All, All-Reduce, Gather with root Rank 0 and Gather with root Rank *R*), every value of QPs per rank pair in the list and every payload size (2 KB, 4 KB and 8 KB).

### Test Scenario 2 – Packet Spray

1. Configure the DUT with **packet spray** across the leaf–spine links and enable **Out-of-Order (OoO)** support on the tester.
2. Repeat steps 2–5 of Test Scenario 1.

### Test Scenario 3 – Dynamic Load Balancing (ASIC-specific)

This scenario applies only if the DUT ASIC supports a dynamic load-balancing mode, for example flowlet-based load balancing or adaptive routing, which assigns paths according to the flowlet gaps or to the link load or quality. The name, the configuration and the parameters of these modes are vendor-specific.

1. Configure the dynamic load-balancing mode on all leaves and spines. Record the ASIC, the mode and its parameters, for example the flowlet inactivity timer, the link-quality metric and the path reassignment interval.
2. Enable **Out-of-Order (OoO)** support on the tester if the mode can reorder the packets of a flow.
3. Repeat steps 2–5 of Test Scenario 1.
4. If the ASIC supports more than one dynamic mode, repeat steps 1–3 for each mode.

### Expected Results

This test case is a benchmark. It has no pass/fail criteria and no thresholds. For each scenario, collective, algorithm and QP count, record the following and compare the scenarios:

- Whether all iterations completed, and the NAK packets and sequence errors seen on the tester (OoO packets in Scenario 2, and in Scenario 3 if the mode can reorder packets, are expected and are handled by the tester).
- The **overall JFI** over the leaf–spine links defined in the Definition of JFI (2*U* links per direction, or *U* per data-carrying direction for Gather), the minimum per-interval JFI of both directions, and the per-link rates of all leaf–spine links.
- The P90, P99 and P99.9 message latency measured by the tester.
- The Queue 3 and shared-buffer watermarks of every leaf and spine.
- The comparison of ECMP, packet spray and the dynamic load-balancing mode(s). A better load-balancing result is expected to show a higher JFI and a lower buffer watermark.

### Notes

1. **Collective workload versus continuous RoCEv2 traffic.** Between the iterations of a collective there is a gap with no traffic, during which the DUT buffers drain. The watermark therefore reflects the burst of a single iteration instead of a standing queue as in continuous RoCEv2 traffic, and each iteration starts from an empty buffer. For this reason the buffer comparison is based on the **peak watermark** over the run (and on the per-iteration peak when the user watermark is cleared between iterations, waiting at least one polling interval before reading and after clearing), not on the average occupancy.
2. The number of distinct inter-host flows depends on the collective algorithm and on the QPs per rank pair, and it can be small (for example All-Reduce with 1 QP per rank pair), so ECMP hashing may be uneven. The sweep of QPs per rank pair shows how much the ECMP distribution improves with more flows.
3. The result depends on the hashing algorithm and the load-balancing implementation of the switch chip.
4. **Gather is an incast.** The bottleneck is the single port of the root rank, not the leaf–spine links, so the leaf–spine links are not saturated, and PFC frames and ECN-CE marking on Queue 3 are expected because of the *R*:1 incast. The Queue 3 and shared-buffer watermarks of the root's leaf, and the tail message latency, are dominated by the incast at the root port and do not reflect the load balancing alone. For the comparison of the load-balancing modes, record the watermark of the leaf–spine facing queues of the leaves and spines separately from the watermark of the root-facing port.
5. **Flowlet-based dynamic load balancing depends on the traffic gaps.** A flowlet-based mode can only move a flow to another path when the flow pauses for longer than the flowlet inactivity timer. The gaps between the messages and between the iterations of a collective are such pauses, so the result depends on the message size, the collective and the timer value, and the timer shall be recorded with the result.

## Test Case 2 – Collective Failover on Leaf–Spine Link Failure

### Objective

- Benchmark the behavior of a collective benchmark, for the selected transport (RoCEv2 in this version), under leaf–spine link failures, single or multiple, injected while the collective is running, for different failure scenarios. This test case is a benchmark and has no pass/fail criteria.
- Measure the impact of the failure as the difference of the collective completion time (CCT) between a normal iteration and the iteration that experiences the failure, and record the CCT of the iterations after the failure, which reflects the reduced fabric capacity.
- Measure how the impact grows with the number and the location of the failed links.

### Topology

- Uses the Test Topology (2x2 Clos, 2 hosts with *R* ranks each, *U* uplinks per leaf).

### Transport

- The transport protocol is an input parameter of this test case. This version of the test plan covers **RoCEv2**. Another transport can be added later by defining its entries in the table of Test Case 1 and in the table below. The test steps and the recorded metrics do not change.
- The transport-specific items are the ones defined in Test Case 1, plus the following ones, which are listed with their RoCEv2 values. The terms QP, ACK timeout and retry count used in this test case are the RoCEv2 terms. For another transport, use the equivalent item of that transport.

| Item | RoCEv2 |
| --- | --- |
| Loss recovery parameters (lossy retransmission) | ACK timeout, retry count |
| Connection failure state | QP error state (retry count exhausted) |

### Test Parameters

The parameters of the benchmark are listed below. **Swept** parameters take every value of their list. The other parameters are fixed for a run and shall be recorded with the result.

| Parameter | Type | Values |
| --- | --- | --- |
| Transport | Fixed | RoCEv2 |
| Failure scenario | Swept | Test Scenarios 1 to 4 |
| Collective and algorithm | Fixed | Input parameter, for example All-to-All or All-Reduce |
| Ranks per host (*R*) | Fixed | Input parameter, reference value 8 |
| Uplinks per leaf (*U*) | Fixed | Input parameter, reference value 8 |
| Data size (X) | Fixed | Input parameter, GB per collective |
| Iterations (N) | Fixed | Input parameter, large enough to leave several iterations after the failure |
| Iteration gap | Fixed | Input parameter, idle time between two iterations of the collective |
| Repetitions (M) | Fixed | Input parameter, for example 5 |
| Failure delay (T) | Fixed | Input parameter, seconds after the start of an iteration |
| Number of failed links (K) | Swept (Scenarios 2 and 3) | Input parameter, for example 2 and 4 |
| Interval between failures (T<sub>s</sub>) | Fixed (Scenario 3) | Input parameter, for example 10 seconds |
| Failure method | Fixed | Administrative shutdown or physical disconnection |
| ACK timeout | Fixed | Input parameter (RoCEv2) |
| Retry count | Fixed | Input parameter (RoCEv2) |
| Payload size (IB MTU) | Swept | 2 KB, 4 KB and 8 KB |
| Intra-host interconnect bandwidth | Fixed | Input parameter |

### Prerequisites

1. Configure the DUT with the following queue assignments:
   - **Queue 3:** Lossless queue.
   - Enable **PFC** and **ECN marking** on the lossless queue.
2. Use **DSCP 3** for the data traffic, which maps to **Queue 3** in the SONiC default `DSCP_TO_TC_MAP`.
3. Configure the collective benchmark with the following parameters:
   - **Collective and algorithm:** for example All-to-All or All-Reduce, with its algorithm (input parameter). For the All-Reduce **ring** and **tree** algorithms, the number of channels is the **NCCL default**.
   - **Data size:** X GB per collective (input parameter).
   - **Payload size (IB MTU):** swept over **2 KB**, **4 KB** and **8 KB**. The MTU of the DUT ports shall be large enough for the payload plus the headers. The payload size shall be recorded with every result.
   - Data traffic shall use **DSCP 3** (Queue 3).
   - **Intra-host traffic:** the collective traffic between the ranks of the same host (which goes over the host-internal interconnect, for example NVLink, in a real server) is emulated inside the tester, and the interconnect bandwidth is an input parameter. This traffic is not sent to the DUT. Only the traffic between ranks of different hosts (Rank 0 to *R*−1 ↔ Rank *R* to 2*R*−1) is sent as traffic of the selected transport through the DUT, so the link failures affect this part only.
4. Configure the lossy retransmission parameters on the tester. They decide whether the collective can complete after the link failure, because the QPs must survive the window of packet loss until the traffic is rerouted:
   - **ACK timeout:** input parameter.
   - **Retry count:** input parameter. The product of the ACK timeout and the retry count shall be longer than the longest expected fabric reconvergence time among the test scenarios. Test Scenario 4 is expected to need the longest reroute time.
5. Collect the transmit rate of every leaf–spine interface from the DUT at a fixed interval of 1 second, using gNMI streaming telemetry on `COUNTERS_DB` (**STREAM** subscription, **SAMPLE** mode) as described in Test Case 1. The leaf–spine links are not visible to the tester.
6. Choose the delay T (in seconds) between the start of an iteration and the failure.
7. Define how the links are brought down, using one of the following methods:
   - **Administrative shutdown:** shut down the port at both ends of the link on the DUT (for example `sudo config interface shutdown <port>` on SONiC), or verify that the peer port also detects link down. On some platforms a shutdown does not turn off the transmitter, so the peer may not detect the failure and traffic is black-holed until a protocol timeout expires.
   - **Physical disconnection:** pull the fiber or the transceiver of the link, or use a remotely controlled optical switch or patch panel. The peer sees a real loss of signal, which is the closest to a field failure. With a manual pull the failure time is not exact.

   The method used, whether the peer detected link down, and the actual time of the failure shall be recorded, because the failure detection and reroute time depend on them.
8. Choose the number of repetitions M (input parameter, for example 5) and the number of iterations N of the collective in every run. N shall be large enough to leave several iterations after the failure iteration.
9. For Test Scenarios 2 and 3, choose the number of failed links K (input parameter, for example 2 and 4). For Test Scenario 3, also choose the interval T<sub>s</sub> between two failures (input parameter, for example 10 seconds).

### Test Steps

The following steps are common to all test scenarios. Each test scenario defines the failure injected in Step 3.

1. Run N iterations of the collective benchmark without any failure and record the CCT of every iteration. The average is the baseline CCT.
2. Start the collective benchmark again and use the telemetry to confirm that the links to be failed carry traffic.
3. After T seconds, inject the failure of the test scenario while the collective is running.
4. Let the collective run until all N iterations complete and record the CCT of every iteration.
5. Identify the iteration in which the failure was injected and calculate: ΔCCT = CCT(failure iteration) − baseline CCT. Calculate the **degraded CCT**: the average CCT of the iterations that start after the traffic has been rerouted (the iterations after the failure iteration, with the telemetry showing no traffic on the failed links). Calculate the JFI over the remaining leaf–spine links in these iterations, using the definition in Test Case 1.
6. Bring the links back up, wait until the fabric is stable, and repeat steps 2–5 for M repetitions.

### Test Scenario 1 – Single link failure

- In Step 3, bring down one leaf–spine link, for example one of the **Leaf 1 – Spine 1** links.

### Test Scenario 2 – Simultaneous failure of K links on one leaf

- In Step 3, bring down K uplinks of **Leaf 1** at the same time, spread evenly over **Spine 1** and **Spine 2** (for example K = 4: two links to each spine).

### Test Scenario 3 – Progressive failure of links

- In Step 3, bring down one leaf–spine link. Then, every T<sub>s</sub> seconds, bring down one more link, until K links are down. Alternate the failed links between Leaf 1 and Leaf 2 and between Spine 1 and Spine 2.
- In Step 4, record the time of every failure and the number of failed links at the start of every iteration.
- In Step 5, calculate the CCT of the iterations as a function of the number of failed links.

### Test Scenario 4 – Loss of all links between one leaf and one spine

- In Step 3, bring down all *U*/2 links between **Leaf 1** and **Spine 1** at the same time. Leaf 1 can then only reach the other leaf through Spine 2.

### Expected Results

This test case is a benchmark. It has no pass/fail criteria and no thresholds. For each scenario, record the following:

- Whether all iterations completed, including the iterations in which the failure was injected, and whether any QP went to the error state because of retry-count exhaustion.
- From the telemetry, whether and when the traffic on the failed links stopped and the traffic was redistributed across the remaining links.
- In every repetition, the baseline CCT, the CCT of the failure iterations, ΔCCT, the degraded CCT and the JFI over the remaining links. Report the minimum, median and maximum of ΔCCT over the M repetitions.
- In Test Scenario 3, report the CCT against the number of failed links.
- Record the retransmission counters on the tester.

### Notes

1. The ACK timeout and retry count determine whether the collective can complete at all, not the size of ΔCCT. If the retransmission window (ACK timeout × retry count) is shorter than the time the fabric needs to reroute, the QP exhausts its retries and goes to the error state, and the collective fails. The values used shall be recorded together with the result.
2. The failure is injected while the collective is running and traffic is confirmed on the links, so that the result reflects real in-flight data loss and retransmission rather than a pre-failed fabric.
3. With K failed links the remaining capacity of the fabric is reduced by the same fraction on the affected leaf. The degraded CCT is therefore expected to increase with K, and the JFI over the remaining links shows whether the load is spread evenly over them.
4. In Test Scenario 4, the failure is not local to one ECMP group: traffic from the other leaf towards Leaf 1 through Spine 1 is lost until the routing protocol withdraws the route, because the remote leaf has to learn that Spine 1 can no longer reach Leaf 1. The reroute time is therefore longer than for a single link, and the retransmission window shall cover it.
