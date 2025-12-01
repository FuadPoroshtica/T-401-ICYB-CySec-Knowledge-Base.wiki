# Hypervisor

Last edited time: November 25, 2025 10:06 PM
Created by: Gísli Hrafn Halldórsson
Created time: November 25, 2025 8:57 PM
Last edited by: Gísli Hrafn Halldórsson

**Term**: Hypervisor (Virtual Machine Monitor, VMM)

**Definition**: The software layer that creates, runs, and manages [virtual machines](Virtual%20Machine%20(VM)%202b6aff999a6380ada488ec161766e1e6.md) while coordinating their access to the physical hardware.

**Context/Example**: VirtualBox, VMware ESXi, and KVM are hypervisors; they decide how much CPU, RAM, and disk each VM gets and enforce isolation.

**Related Concepts**: Type 1 / Type 2 hypervisor, [VM](Virtual%20Machine%20(VM)%202b6aff999a6380ada488ec161766e1e6.md), resource allocation, isolation.

---

## Types of Hypervisors

**Term**: Type 1 Hypervisor (Bare-Metal Hypervisor)

**Definition**: A hypervisor that runs *directly* on the physical hardware, with no “normal” host OS underneath.

**Context/Example**: VMware ESXi or Microsoft Hyper-V Server installed directly on a server; all [VMs](Virtual%20Machine%20(VM)%202b6aff999a6380ada488ec161766e1e6.md) run on top of this thin hypervisor layer.

**Related Concepts**: Type 2 hypervisor, [full virtualization](Virtualization%20methods/Full%20Virtualization%202b6aff999a63809cb04aedc851161d91.md), [multi-tenancy](Multi-Tenancy%202b6aff999a6380be8eb8d9a8eec12b2c.md), cloud providers.

**Term**: Type 2 Hypervisor (Hosted Hypervisor)

**Definition**: A hypervisor that runs as a normal application on a host OS like Windows, macOS, or Linux.

**Context/Example**: VirtualBox or VMware Workstation installed in your desktop OS; the hypervisor is “just another program” the OS is running.

**Related Concepts**: Type 1 hypervisor, host OS, desktop virtualization.

---

## Hypervisor Vulnerability

**Term**: Hypervisor Vulnerability

**Definition**: A security flaw in the hypervisor that an attacker can exploit to impact multiple VMs or the host.

**Context/Example**: A bug in ESXi or KVM that lets a guest VM send specially crafted instructions and gain control over the hypervisor process.

**Related Concepts**: [VM escape](VM%20Escape%202b6aff999a63809c9aa4dab1fe1c349a.md), patch management, [CVE](Hypervisor%202b6aff999a6380ddbf0adea1167bab03.md), [attack surface](Hypervisor%202b6aff999a6380ddbf0adea1167bab03.md).