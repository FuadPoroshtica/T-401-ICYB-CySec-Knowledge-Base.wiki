# Virtualization

[[Host Machine (Host OS|Host Machine (Host OS)]].md)

[[Virtual Machine (VM|Virtual Machine (VM)]].md)

[[Virtualization - Hypervisor|Hypervisor]]

[[Virtualization - Virtualization methods - Virtualization methods|Virtualization methods]]

[[Virtualization - Virtualization Hardening & Operations - Virtualization Hardening & Operations|Virtualization Hardening & Operations]]

---

**Term**: Virtualization

**Definition**: A set of technologies that make one physical computer behave like many separate “virtual” computers by abstracting hardware into software.

**Context/Example**: One powerful server can be split into several [[Virtual Machine (VM|Virtual Machines (VMs)]].md), each running its own [[Systems & Plaforms - Operating System|OS]] (e.g., one Linux server, one Windows server) on the same physical box.

**Related Concepts**: [[Virtual Machine (VM|Virtual machine]].md), [[Virtualization - Hypervisor|hypervisor]], [[Virtualization - Virtualization methods - Container|containers]], cloud computing

## Security Challenges

[[Virtualization - VM Escape|VM Escape]]

[[Virtualization - Multi-Tenancy|Multi-Tenancy]]

[[Virtualization - Side-Channel Attack|Side-Channel Attack]]

## Mitigating Security Risks

Patch Management

Principle of Least Privilege → give users/programs only the minimum permission they need to do their job.

Disable unused [[Systems & Plaforms - Port|ports]]
