# Emulation
**Term**: Emulation

**Definition**: Simulating the *entire* hardware platform, often a different CPU architecture, by translating instructions so foreign binaries can run.

**Context/Example**: Using [[Tools - Setup & Config - Qemu|QEMU]] to run an ARM Linux [[Virtualization - Virtualization Hardening & Operations - Image|image]] on an x86 laptop; every ARM instruction is translated to x86, which is much slower but highly flexible.

**Related Concepts**: [[Virtualization - Virtualization|Virtualization]] vs emulation, instruction translation, performance overhead.
