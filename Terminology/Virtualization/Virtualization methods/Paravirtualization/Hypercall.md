# Hypercall

Last edited time: November 25, 2025 10:07 PM
Created by: Gísli Hrafn Halldórsson
Created time: November 25, 2025 9:04 PM
Last edited by: Gísli Hrafn Halldórsson

**Term**: Hypercall

**Definition**: Special calls from a [paravirtualized](../Paravirtualization%202b6aff999a6380d0b76cf35810ea6018.md) guest OS to the [hypervisor](../../Hypervisor%202b6aff999a6380ddbf0adea1167bab03.md), similar to how system calls go from user space to the kernel.

**Context/Example**: Instead of executing a privileged CPU instruction directly, a paravirtualized guest issues a hypercall so the hypervisor can perform the operation safely.

**Related Concepts**: [Containers](../Container%202b6aff999a6380f69649ef04a1f00fec.md), namespaces, cgroups, microservices, Kubernetes.