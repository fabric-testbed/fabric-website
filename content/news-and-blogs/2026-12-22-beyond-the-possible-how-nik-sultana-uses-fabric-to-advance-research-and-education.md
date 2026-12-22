---
title: "Beyond the Possible: How Nik Sultana Uses FABRIC to Advance Research and
  Education"
date: 2026-12-22
type: blog
category: announcements
excerpt: This announcement highlights FABRIC user and Ambassador Nik Sultana’s
  SC26 presentation, “Making Flexible Network Measurements Safe to Share for
  Research,” and how he has used FABRIC for more than four years to advance
  research, develop shared tools, and support education. Through projects
  involving network monitoring, specialized hardware, reproducible experiments,
  AI-assisted measurement sharing, and next-generation data acquisition
  networks, Sultana demonstrated how FABRIC enables research that would
  otherwise be difficult or impossible. The blog also explores how he
  incorporates FABRIC into university courses, giving students hands-on access
  to advanced computing resources, and how the platform's collaborative
  community helps turn research outcomes into tools and capabilities that
  benefit the broader research community.
tags:
  - announcement
---
At SC26, FABRIC user and Ambassador Nik Sultana shared a presentation titled “Making Flexible Network Measurements Safe to Share for Research.” The examples behind his work illustrated a broader story, which he summed up as “What FABRIC enabled that wouldn't have been possible to do otherwise.”

Sultana has been using FABRIC for more than four years. In that time, his work has evolved from using the platform primarily as a collection of research resources to taking advantage of its unique hardware, extensibility, and collaborative community.

## Building and Sharing Tools Through FABRIC

One example is [Patchwork](https://packetfilters.cs.iit.edu/patchwork/), a network monitoring tool designed specifically for FABRIC. Unlike traditional networks with relatively predictable characteristics, FABRIC's network changes as users launch and modify experiments. Patchwork monitors that evolving environment, using FPGA resources to accelerate processing and support high-rate measurements.

The project also demonstrates FABRIC's extensibility. Sultana and his collaborators were able to offer Patchwork to other FABRIC users, with access appropriately scoped, without having to serve as infrastructure operators.

FABRIC also helps address a longstanding challenge in research: reproducibility. Sharing code and data is important, but reproducing an experiment often requires the same hardware and software environment. As Sultana noted, “FABRIC provides the ability to reproduce these experiments on a large scale to the whole community.”

Other projects have taken advantage of FABRIC's specialized hardware. Programmable switches and Alveo FPGA cards played a key role in a [2024 HotNets paper](https://lss.fnal.gov/archive/2024/pub/fermilab-pub-24-0743-csaid.pdf) developed with Fermilab and ESnet on a new approach to transport protocol design. BlueField-3 cards are supporting ongoing work with Fermilab on stream processing for detector workloads, building on [earlier work that used FABRIC’s Tofino switches](https://doi.org/10.1145/3731599.3767451).

## Bringing Research Infrastructure Into the Classroom

Sultana has increasingly [brought FABRIC into his teaching](https://doi.org/10.1145/3641554.3701923), giving students access to GPUs and other resources that may exceed what their personal computers or typical university clusters offer. As he explained, “FABRIC allows us to avoid being bottlenecked by equipment.”

 In courses covering [parallel and distributed programming](https://crease.cs.iit.edu/nik/teaching/S26CS451/), students ran a large language model on GPUs and CPUs, observing first-hand how changes in parallelism affect execution time. Because they have access to the same infrastructure as their instructor, they can also rerun classroom demonstrations and explore the results independently. Sultana also incorporated FABRIC in courses including [Data Communications](https://crease.cs.iit.edu/nik/teaching/F25CS455/) and [Advanced Computer Security](https://crease.cs.iit.edu/nik/teaching/F26CS558/).

## Research That Benefits the Community

FABRIC's community of users has also made it possible to conduct research in new ways. In the CREASE project, FABRIC users took part in a [first-of-its-kind research experiment](https://doi.org/10.1109/ACSACW69556.2025.00059) asynchronously across different time zones. Without a shared environment and willing participants, coordinating it would have been considerably more difficult.

Since the team's [earlier discussion in April 2026](https://www.whatisfabric.net/news-and-blogs/2026-04-20-fabric-tips-tricks-debugging-smarter-with-crease), the CREASE research has been published, and its code has been integrated into FABRIC. For Sultana, that integration is an important part of the platform's collaborative model: research outputs can become tools that benefit other users, rather than remaining solely in publications. As Sultana put it, “The fruits of FABRIC research don't only end up as PDFs of scientific papers.”

Read the [CREASE publication](https://doi.org/10.1145/3828161.3857892), which was presented at the 2026 Symposium on Cloud Computing.

## What's Next

Sultana's current research builds on the capabilities developed through Patchwork. One area of focus is AI-assisted, provably safe sharing of network measurements. The work combines rigorous mathematical approaches with practical systems implementation, using FABRIC to validate the techniques at scale before applying them to other networks.

He also described DiDAQt, an ongoing collaboration with Fermilab focused on next-generation, large-scale data acquisition networks for particle physics detectors. As data rates increase, these systems must detect failures and recover more quickly. The team uses FABRIC to simulate and evaluate how future networks can meet those demands. Other ongoing work builds on the [Choir system](https://doi.org/10.1145/3731599.376744) to measure network consistency for performance-sensitive applications.

For Sultana, FABRIC is more than a place to run experiments. It is an environment and community where researchers can test new ideas, contribute tools back to shared infrastructure, and give students opportunities they might not otherwise have.
