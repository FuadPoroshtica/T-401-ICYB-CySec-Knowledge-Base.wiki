# Virtualization

Last edited time: November 26, 2025 6:17 PM
Created by: Gísli Hrafn Halldórsson
Created time: November 25, 2025 6:00 PM
Last edited by: Gísli Hrafn Halldórsson

[Host Machine / Host OS](Virtualization/Host%20Machine%20Host%20OS%202b6aff999a6380d38926f89bf593db7c.md)

[Virtual Machine (VM)](Virtualization/Virtual%20Machine%20(VM)%202b6aff999a6380ada488ec161766e1e6.md)

[Hypervisor](Virtualization/Hypervisor%202b6aff999a6380ddbf0adea1167bab03.md)

[Virtualization methods](Virtualization/Virtualization%20methods%202b6aff999a6380b49245e3574540dd20.md)

[Virtualization Hardening & Operations](Virtualization/Virtualization%20Hardening%20&%20Operations%202b6aff999a638000bd92f8c1139e907d.md)

---

**Term**: Virtualization

**Definition**: A set of technologies that make one physical computer behave like many separate “virtual” computers by abstracting hardware into software.

**Context/Example**: One powerful server can be split into several virtual machines (VMs), each running its own OS (e.g., one Linux server, one Windows server) on the same physical box.

**Related Concepts**: [Virtual machine](Virtualization/Virtual%20Machine%20(VM)%202b6aff999a6380ada488ec161766e1e6.md), [hypervisor](Virtualization/Hypervisor%202b6aff999a6380ddbf0adea1167bab03.md), [containers](Virtualization/Virtualization%20methods/Container%202b6aff999a6380f69649ef04a1f00fec.md), cloud computing

## Security Challenges

[VM Escape](Virtualization/VM%20Escape%202b6aff999a63809c9aa4dab1fe1c349a.md)

[Multi-Tenancy](Virtualization/Multi-Tenancy%202b6aff999a6380be8eb8d9a8eec12b2c.md)

[Side-Channel Attack](Virtualization/Side-Channel%20Attack%202b6aff999a63800c8196e8b982417e59.md)

## Mitigating Security Risks

Patch Management
Principle of Least Privilege → give users/programs only the minimum permission they need to do their job.
Disable unused [ports](Port%202b6aff999a6380b990d7d8c3233de202.md)