# Hardware-Assisted Virtualization

Last edited time: November 25, 2025 9:53 PM
Created by: Gísli Hrafn Halldórsson
Created time: November 25, 2025 9:04 PM
Last edited by: Gísli Hrafn Halldórsson

**Term**: Hardware-Assisted Virtualization (Intel VT-x, AMD-V)

**Definition**: CPU features that help the [hypervisor](../Hypervisor%202b6aff999a6380ddbf0adea1167bab03.md) run [VMs](../Virtual%20Machine%20(VM)%202b6aff999a6380ada488ec161766e1e6.md) faster and more securely by offloading low-level virtualization tasks to the processor.

**Context/Example**: Enabling “Intel VT-x” or “AMD-V” in BIOS/UEFI makes VMs run close to native speed instead of emulating privileged instructions in software.

**Related Concepts**: [Full virtualization](Full%20Virtualization%202b6aff999a63809cb04aedc851161d91.md), CPU privilege rings, performance overhead.