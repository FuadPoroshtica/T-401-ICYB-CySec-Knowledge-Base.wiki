# Emulation

Last edited time: November 25, 2025 10:12 PM
Created by: Gísli Hrafn Halldórsson
Created time: November 25, 2025 9:07 PM
Last edited by: Gísli Hrafn Halldórsson

**Term**: Emulation

**Definition**: Simulating the *entire* hardware platform, often a different CPU architecture, by translating instructions so foreign binaries can run.

**Context/Example**: Using QEMU to run an ARM Linux [image](../Virtualization%20Hardening%20&%20Operations/Image%202b6aff999a638062a92fe3d941e5cea6.md) on an x86 laptop; every ARM instruction is translated to x86, which is much slower but highly flexible.

**Related Concepts**: [Virtualization](../../Virtualization%202b6aff999a6380b1bc3ad836c8e35574.md) vs emulation, instruction translation, performance overhead.