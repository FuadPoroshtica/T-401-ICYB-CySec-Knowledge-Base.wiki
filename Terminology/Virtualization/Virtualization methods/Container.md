# Container

Last edited time: November 25, 2025 10:16 PM
Created by: Gísli Hrafn Halldórsson
Created time: November 25, 2025 9:06 PM
Last edited by: Gísli Hrafn Halldórsson

**Term**: Container

**Definition**: An isolated environment that bundles an application and its dependencies, running on a shared OS kernel but separated from other containers.

**Context/Example**: A web app packaged as a Docker container that you can run on any Linux machine with Docker installed, without worrying about library versions.

**Related Concepts**: OS-level virtualization, [image](../Virtualization%20Hardening%20&%20Operations/Image%202b6aff999a638062a92fe3d941e5cea6.md), [orchestration](../Virtualization%20Hardening%20&%20Operations/Orchestration%202b6aff999a638027830dc6a25c98bd92.md)

---

## User Space vs Kernel Space

**Term**: User Space vs Kernel Space (in a container context)

**Definition**: Kernel space is where the core OS code runs with high privileges; user space is where normal applications run with restricted privileges.

**Context/Example**: Containers isolate user space (processes, files) but share the same kernel; a kernel bug can break isolation across all containers.

**Related Concepts**: System calls, privilege separation, [containers](Container%202b6aff999a6380f69649ef04a1f00fec.md), kernel exploit.