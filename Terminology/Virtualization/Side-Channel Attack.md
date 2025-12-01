# Side-Channel Attack

Last edited time: November 25, 2025 9:18 PM
Created by: Gísli Hrafn Halldórsson
Created time: November 25, 2025 9:18 PM
Last edited by: Gísli Hrafn Halldórsson

**Term**: Side-Channel Attack (in virtualization)

**Definition**: An attack that recovers secrets not by breaking a cryptographic hash *directly*, but by analyzing indirect signals like timing, cache use, or power consumption of a shared system.

**Context/Example**: On a shared cloud host, a malicious [VM](Virtual%20Machine%20(VM)%202b6aff999a6380ada488ec161766e1e6.md) measures CPU cache timings to infer what another [VM](Virtual%20Machine%20(VM)%202b6aff999a6380ada488ec161766e1e6.md) is doing and extract cryptographic keys.

**Related Concepts**: [Multi-tenancy](Multi-Tenancy%202b6aff999a6380be8eb8d9a8eec12b2c.md)