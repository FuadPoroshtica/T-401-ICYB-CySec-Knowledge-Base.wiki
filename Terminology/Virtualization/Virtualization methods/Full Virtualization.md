# Full Virtualization

Last edited time: November 25, 2025 9:12 PM
Created by: Gísli Hrafn Halldórsson
Created time: November 25, 2025 9:04 PM
Last edited by: Gísli Hrafn Halldórsson

**Term**: Full Virtualization

**Definition**: A virtualization method where the [hypervisor](../Hypervisor%202b6aff999a6380ddbf0adea1167bab03.md) fully simulates the hardware so the guest OS doesn’t need to know it’s virtualized.

**Context/Example**: Running an unmodified Windows ISO in VirtualBox; Windows thinks it owns real hardware, but it’s actually talking to virtual devices.

**Related Concepts**: [Hardware-assisted virtualization](Hardware-Assisted%20Virtualization%202b6aff999a6380c0adefd6c8f21e76d2.md), [paravirtualization](Paravirtualization%202b6aff999a6380d0b76cf35810ea6018.md), Type 1/Type 2 [hypervisors](../Hypervisor%202b6aff999a6380ddbf0adea1167bab03.md).