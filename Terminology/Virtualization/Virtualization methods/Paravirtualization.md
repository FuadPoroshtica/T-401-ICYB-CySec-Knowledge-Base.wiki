# Paravirtualization

Last edited time: November 25, 2025 10:07 PM
Created by: Gísli Hrafn Halldórsson
Created time: November 25, 2025 9:04 PM
Last edited by: Gísli Hrafn Halldórsson

**Term**: Paravirtualization

**Definition**: A method where the guest OS is modified to be aware that it is virtualized and uses special “[hypercalls](Paravirtualization/Hypercall%202b6aff999a6380d5a8c8d0e7baf4fc66.md)” to talk directly to the [hypervisor](../Hypervisor%202b6aff999a6380ddbf0adea1167bab03.md).

**Context/Example**: A Linux kernel compiled with paravirtualization support can ask the [hypervisor](../Hypervisor%202b6aff999a6380ddbf0adea1167bab03.md) for services instead of pretending it’s on bare metal, reducing overhead.

**Related Concepts**: [Hypercall](Paravirtualization/Hypercall%202b6aff999a6380d5a8c8d0e7baf4fc66.md), [full virtualization](Full%20Virtualization%202b6aff999a63809cb04aedc851161d91.md), drivers

[Hypercall](Paravirtualization/Hypercall%202b6aff999a6380d5a8c8d0e7baf4fc66.md)