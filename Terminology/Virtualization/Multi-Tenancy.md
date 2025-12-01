# Multi-Tenancy

Last edited time: November 25, 2025 10:11 PM
Created by: Gísli Hrafn Halldórsson
Created time: November 25, 2025 9:15 PM
Last edited by: Gísli Hrafn Halldórsson

**Term**: **Multi-Tenancy**

**Definition**: A model where many independent users (tenants) share the same physical infrastructure, but their workloads should remain isolated.

**Context/Example**: In public clouds, different customers’ [VMs](Virtual%20Machine%20(VM)%202b6aff999a6380ada488ec161766e1e6.md) run on the same [hypervisors](Hypervisor%202b6aff999a6380ddbf0adea1167bab03.md); strong isolation is critical so one customer can’t access another’s data.

**Related Concepts**: [Hypervisor](Hypervisor%202b6aff999a6380ddbf0adea1167bab03.md) isolation, [VM escape](VM%20Escape%202b6aff999a63809c9aa4dab1fe1c349a.md), cloud security, [side-channel attacks](Side-Channel%20Attack%202b6aff999a63800c8196e8b982417e59.md).