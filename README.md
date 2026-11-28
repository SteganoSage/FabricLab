# FabricLab

**How much does a standard data center network slow down AI training, and how much does smarter load balancing win back?**

FabricLab is a 50-day research-engineering project that answers that question twice: on an emulated network built from real Linux routers, and in a C++ simulator that scales the same design to 1,024 hosts. It ends with reproducible figures and tables, not just a demo.

> **Status: work in progress.** Day 1 was 23 November 2026 and Day 50 is 11 January 2027. Nothing under "Results" exists yet; that section is filled in as experiments finish. The name is a working title.

## Why this matters

Data center switches spread traffic over equal-cost paths (ECMP) by hashing each flow's headers. That works when there are millions of small, random flows. AI training sends a few huge, synchronized flows instead, so some uplinks end up overloaded while others sit idle, and every GPU waits for the slowest one. Published work reports exactly this: [Alibaba's HPN paper](https://ennanzhai.github.io/pub/sigcomm24-hpn.pdf) describes hash polarization and uneven load under LLM-training traffic, and [Meta's RoCE paper](https://engineering.fb.com/wp-content/uploads/2024/08/sigcomm24-final246.pdf) treats load imbalance as a core routing problem.

A quick feel for the math: put 8 equal flows on 8 uplinks. Perfect balance (one flow per uplink) happens with probability 8!/8^8, about 0.24%, and on average about 34% of uplinks, (7/8)^8, carry nothing at all.

## Research question

For ring all-reduce and all-to-all traffic on a Clos fabric running eBGP and ECMP, how much slower than ideal is plain ECMP, and how much do these recover, on a healthy fabric and on one with failed links?

1. more flows per connection
2. flowlet switching
3. per-packet spraying
4. congestion-aware path choice

This project replicates the **direction and ordering** of published findings, not their absolute numbers.

## How it works

| Layer | What it is | Scale |
| --- | --- | --- |
| **Emulation** | Real Linux routers: FRRouting with eBGP and ECMP, run in [containerlab](https://containerlab.dev/). Real iperf3 traffic, real per-uplink counters, real failover times. | 2 spines, 4 leaves, 8 hosts, on a laptop |
| **Simulation** | A C++ flow-level simulator of the same design. Flows share links by max-min fairness; there are no individual packets. Runs ring all-reduce and all-to-all under five load-balancing schemes. | 64, 256 and 1,024 hosts |
| **Validation** | The simulator is checked against closed-form math and against the emulation, so the large-scale numbers can be trusted. | Same small topology and flow set |

The five schemes are plain ECMP (seeded hash), more flows per connection, flowlet switching, per-packet spraying and a congestion-aware greedy policy with global knowledge (an upper bound, not a deployable design).

## Experiments

| ID | Layer | Question | Sweep |
| --- | --- | --- | --- |
| A0 | Math | How rarely does ECMP place n flows perfectly over k paths? | n and k up to 64, Monte Carlo vs formula |
| E1a | Emulation | Does per-flow hashing leave uplinks idle? | 1-64 flows, Linux hash policy L3 vs L3+L4, 10 repeats |
| E1b | Emulation | How long does failover take? | Link down mid-transfer, BFD on vs off, 20 runs each |
| E1c | Emulation | Does VXLAN add hash entropy? | Capture outer UDP source ports |
| S1 | Simulation | Which scheme finishes collectives fastest on a healthy fabric? | 3 scales x 5 schemes x 30 seeds |
| S2 | Simulation | How much does more flows per connection help? | 1, 2, 4, 8, 16, 32 flows |
| S3 | Simulation | How badly does a failed link hurt each scheme? | 0, 1, 2 failed uplinks |
| S4 | Simulation | What do oversubscription and workload change? | 1:1, 2:1, 4:1; all-reduce vs all-to-all |
| S5 | Simulation | How sensitive is flowlet switching to its gap timer? | Gap sweep |
| V1 | Validation | Do simulator, math and emulation agree? | Same small topology and flow set |

### Metrics

Collective completion time (CCT) is when the slowest flow of a collective finishes. Slowdown is CCT divided by the ideal CCT. For ring all-reduce on a non-blocking network, with N ranks, S bytes per rank and B bytes/s per rank link:

$$T_{ideal} = \frac{2(N-1)}{N} \cdot \frac{S}{B}$$

Other metrics: Jain's fairness index over uplink loads, max/mean link utilization, p99 flow completion time and failover time. Simulation results use 30 seeds with bootstrap 95% confidence intervals.

### Hypotheses

These are predictions, written before any data. A hypothesis that fails is still a result.

- **H1:** plain ECMP with one flow per connection has slowdown clearly above 1, and it grows with scale.
- **H2:** per-packet spraying is near ideal on a healthy fabric.
- **H3:** flowlet and congestion-aware schemes land between ECMP and spraying.
- **H4:** more flows per connection helps, with diminishing returns.
- **H5:** a failed uplink hurts ECMP more than the adaptive schemes.
- **H6:** in the emulation, fairness across uplinks improves as flow count grows.

## Results

_To be filled in as experiments finish. Figures will live in `results/figures/` and raw data in `results/`._

| Planned output | Experiment | Status |
| --- | --- | --- |
| Fig 1: ECMP balance probability, math vs Monte Carlo | A0 | Not started |
| Fig 2: Jain fairness and throughput vs flows | E1a | Not started |
| Table 1: median and p95 failover time | E1b | Not started |
| Fig 3: slowdown vs ideal with 95% CI | S1 | Not started |
| Fig 4: effect of flows per connection | S2 | Not started |
| Fig 5: effect of failed uplinks | S3 | Not started |
| Fig 6, Table 2: oversubscription and workload | S4 | Not started |
| Fig 7: flowlet gap sensitivity | S5 | Not started |
| Table 3: simulator vs emulation error in per-link load | V1 | Not started |

## Repository layout

```text
fabriclab/
  lab/            topology generator, containerlab and FRR templates
  lab/tests/      pytest: reachability, ECMP next-hops, failover
  sim/            C++ simulator (src, include, tests)
  experiments/    YAML configs and runner scripts
  analysis/       scripts that turn CSVs into figures
  results/        CSVs and figures
  docs/           design notes and the write-up
  Makefile        make lab, make sim, make reproduce
```

## Getting started

_The commands below are the planned interface. Each target is added as its phase lands (the emulated lab first); until then this section describes the goal._

Requirements: Linux (or a Linux VM), Docker, containerlab, an FRRouting container image, Python 3.11+, a C++17 compiler with CMake, and about 16 GB of RAM. The emulated fabric is about 16 small containers with link speeds capped using `tc`, so CPU is never the bottleneck.

```bash
git clone <this-repo-url> fabriclab && cd fabriclab

make lab                 # generate the topology and boot the emulated fabric
pytest -k smoke          # check BGP converges and ECMP next hops exist
make sim                 # build the C++ simulator
make reproduce-small     # a quick end-to-end run on a small configuration
make reproduce           # regenerate every figure and table (long)
```

Every run records its seed and the git hash, so a result row can always be traced back to the exact code that produced it.

## Tech stack

| Area | Tools |
| --- | --- |
| Emulation | Linux, Docker, containerlab, FRRouting (eBGP, ECMP, BFD), iperf3, `tc`, `tcpdump` |
| Automation and tests | Python 3.11+, Jinja2, pytest |
| Simulator | C++17, CMake, GoogleTest |
| Analysis | pandas, matplotlib, bootstrap confidence intervals |
| Hygiene | git, Makefile, seeded runs, results tagged with the git hash |

## Roadmap

- [ ] **Days 1-5:** base skills (containerlab, Linux networking by hand, ECMP hashing) and the first result, the balls-into-bins math (A0)
- [ ] **Days 6-17:** the emulated eBGP/ECMP lab and experiments E1a-E1c; tag `v0.1`
- [ ] **Days 18-37:** the C++ flow-level simulator, five schemes and failure injection; tag `v0.2`
- [ ] **Days 38-50:** experiments S1-S5, validation V1, figures and the write-up

Five checkpoints gate the work (days 7, 17, 28, 37 and 45). If a checkpoint slips by more than two days, scope is cut in a fixed order instead of stretching the timeline: VXLAN module, fat-tree builder, the 1,024-host scale, the flowlet experiment, then the all-to-all workload.

## Limitations

- The simulator is a fluid model with max-min fair sharing, so it ignores queueing, PFC and DCQCN dynamics, and packet reordering.
- The flowlet scheme is an approximation (re-pick a path every T), and the congestion-aware scheme uses global knowledge, so it is an upper bound.
- The emulation runs on one machine with rate-capped links, so it validates behaviour and trends, not absolute throughput.
- Results show how schemes rank and by roughly how much. They are not production numbers for any vendor's hardware.
- Switch ASIC behaviour, RoCE with PFC and DCQCN congestion control, and packet-level queueing are out of scope.

## References

- M. Alizadeh et al., [CONGA: Distributed Congestion-Aware Load Balancing for Datacenters](https://people.csail.mit.edu/alizadeh/papers/conga-sigcomm14.pdf), SIGCOMM 2014
- Alibaba, [HPN: A Data Center Network for LLM Training](https://ennanzhai.github.io/pub/sigcomm24-hpn.pdf), SIGCOMM 2024
- Meta, [RDMA over Ethernet for Distributed AI Training at Meta Scale](https://engineering.fb.com/wp-content/uploads/2024/08/sigcomm24-final246.pdf), SIGCOMM 2024
- [RFC 7938: Use of BGP for Routing in Large-Scale Data Centers](https://www.rfc-editor.org/rfc/rfc7938.html)
- [A survey of AI-cluster networking](https://arxiv.org/pdf/2407.20018) (source for the flows-per-GPU-pair figures)
- M. Al-Fares et al., A Scalable, Commodity Data Center Network Architecture, SIGCOMM 2008
- RFC 2992 (ECMP analysis), RFC 5880 (BFD), RFC 7348 (VXLAN)

## License

_Choose a license before publishing (MIT and Apache-2.0 are common for research code)._
