# Paravirtualization

**Term**: Paravirtualization

**Definition**: A method where the guest OS is modified to be aware that it is virtualized and uses special “[[Virtualization - Virtualization methods - Hypercall|Hypercalls]]” to talk directly to the [[Virtualization - Hypervisor|Hypervisor]].

**Context/Example**: A Linux [[Systems & Plaforms - Kernel|Kernel]] compiled with paravirtualization support can ask the [[Virtualization - Hypervisor|Hypervisor]] for services instead of pretending it’s on bare metal, reducing overhead.

**Related Concepts**: [[Virtualization - Virtualization methods - Hypercall|Hypercall]], [[Virtualization - Virtualization methods - Full Virtualization|full virtualization]], drivers

