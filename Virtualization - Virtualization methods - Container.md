# Container

**Term**: Container

**Definition**: An isolated environment that bundles an application and its dependencies, running on a shared [[Systems & Plaforms - Operating System|OS]] [[Systems & Plaforms - Kernel|Kernel]] but separated from other containers.

**Context/Example**: A web app packaged as a Docker container that you can run on any Linux machine with Docker installed, without worrying about library versions.

**Related Concepts**: [[Systems & Plaforms - Operating System|OS]]-level virtualization, [[Virtualization - Virtualization Hardening & Operations - Image|image]], [[Virtualization - Virtualization Hardening & Operations - Orchestration|orchestration]]

---

## User Space vs Kernel Space

**Term**: User Space vs Kernel Space (in a container context)

**Definition**: Kernel space is where the core [[Systems & Plaforms - Operating System|OS]] code runs with high privileges; user space is where normal applications run with restricted privileges.

**Context/Example**: Containers isolate user space (processes, files) but share the same kernel; a kernel bug can break isolation across all containers.

**Related Concepts**: System calls, privilege separation, [[Virtualization - Virtualization methods - Container|containers]], kernel exploit.
