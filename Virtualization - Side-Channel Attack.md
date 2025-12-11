# Side-Channel Attack

**Term**: Side-Channel Attack (in [[Virtualization - Virtualization|virtualization]])

**Definition**: An attack that recovers secrets not by breaking a cryptographic hash *directly*, but by analyzing indirect signals like timing, cache use, or power consumption of a shared system. In [[Virtualization - Virtualization|virtualization]], side-channel attacks often target shared resources between [[Virtual Machine (VM|VMs]].md) on the same host to extract sensitive data.

**Context/Example**: On a shared cloud host, a malicious [[Virtual Machine (VM|VM]].md) measures CPU cache timings to infer what another [[Virtual Machine (VM|VM]].md) is doing and extract cryptographic keys.

**Related Concepts**: [[Virtualization - Multi-Tenancy|Multi-Tenancy]]
