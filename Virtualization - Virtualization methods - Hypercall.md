# Hypercall

**Term**: Hypercall

**Definition**: Special calls from a [[Virtualization - Virtualization methods - Paravirtualization|paravirtualized]] guest OS to the [[Virtualization - Hypervisor|Hypervisor]], similar to how system calls go from user space to the [[Systems & Plaforms - Kernel|Kernel]].

**Context/Example**: Instead of executing a privileged CPU instruction directly, a paravirtualized guest issues a hypercall so the hypervisor can perform the operation safely.

**Related Concepts**: [[Virtualization - Virtualization methods - Container|Containers]], namespaces, cgroups, microservices, Kubernetes.
