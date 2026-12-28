---
title: "Bio-Inspired Swarms, Distributed AI, and Akvan"
layout: single
category: human
author_profile: true
classes: wide
---

I recently came across a very interesting (and potentially scary) paper at the intersection of cybersecurity, multi-agent systems, AI, and bio-inspired thinking. I would like to share it as a final read of the year.

At the start of my PhD, I believed we could learn a lot from biological swarms in nature. I got some pushback since genetic algorithms and similar methods struggled to compete with other AI branches, largely due to computational limits. Still, I trusted what nature has optimized over millions of years and kept following that thread.

Along those lines, the [Prorok Lab](https://www.proroklab.org/) at the University of Cambridge built modern multi-agent tools rooted in collective robotics, including [System Neural Diversity (SND)](https://www.proroklab.org/) for measuring behavioral diversity, the [Vectorized Multi-Agent Simulator (VMAS)](https://github.com/proroklab/VectorizedMultiAgentSimulator) with over a dozen multi-robot scenarios, and [Heterogeneous Graph PPO (HetGPPO)](https://github.com/proroklab/HetGPPO) for training decentralized, communicative agents without parameter sharing.

Earlier, [Artificial Immune Systems (AIS)](https://en.wikipedia.org/wiki/Artificial_immune_system) looked promising for cybersecurity in the 1990s and early 2000s, before fading in the 2010s over scalability limits and the rare overlap of CS and immunology. Then in mid-December 2026, 12 researchers from Europe and the Vector Institute released a concerning PoC modeled on a biological virus. ["Akvan"](https://arxiv.org/abs/2612.24445) (apparently named after a shapeshifting demon from [Persian mythology](https://en.wikipedia.org/wiki/Akvan_Div)) is an LLM-based worm designed to be distributed, fault-tolerant, adaptive, and scalable. Once it spreads, it becomes very hard to stop because it has no single point of failure (SPoF).

Akvan splits an open-weight LLM across compromised IoT devices, from smart TVs to coffee makers. Each node acts as either a coordinator running the agent loop or a worker holding a small slice of layers. Redundancy keeps it running even when nodes are neutralized. Distributed inference itself is slow (seconds per token over the network), so Akvan uses the model just once per device type to write a reusable exploit script. Infected gadgets then spread that script without calling the model again. If a vendor patches that flaw, surviving devices collaborate to generate a replacement script.

One fair caveat still: the prototype ran strictly offline with code withheld, and its adaptation tests used a separate reference backend rather than live inference across the IoT fleet.

Honestly, this paper left me feeling conflicted. On one hand, it is encouraging because it validates the intuition I held onto at the start of my PhD: nature-inspired, decentralized designs still matter. On the other hand, it is genuinely concerning. Given how many weakly secured embedded devices exist, this threat model demands fast action before it moves beyond isolated lab prototypes. Stopping a swarm that is distributed, fault-tolerant, adaptive, and scalable likely calls for a defense built on the same principles.

Happy holidays!

---

### References

* **Akvan:** [arXiv:2612.24445](https://arxiv.org/abs/2612.24445) &bull; [Project page (akvan.eu)](https://www.akvan.eu)
* **SND / Prorok Lab:** [proroklab.org](https://www.proroklab.org/)
* **VMAS:** [github.com/proroklab/VectorizedMultiAgentSimulator](https://github.com/proroklab/VectorizedMultiAgentSimulator)
* **HetGPPO:** [github.com/proroklab/HetGPPO](https://github.com/proroklab/HetGPPO)
* **Artificial Immune Systems (AIS):** [Wikipedia](https://en.wikipedia.org/wiki/Artificial_immune_system)
* **Akvan Div:** [Wikipedia](https://en.wikipedia.org/wiki/Akvan_Div)

*Originally published on LinkedIn on December 27, 2026.*
