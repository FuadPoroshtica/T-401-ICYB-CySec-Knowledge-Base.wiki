# Image

Last edited time: November 25, 2025 9:51 PM
Created by: Gísli Hrafn Halldórsson
Created time: November 25, 2025 9:43 PM
Last edited by: Gísli Hrafn Halldórsson

**Term**: Image / Template ([VM](../Virtual%20Machine%20(VM)%202b6aff999a6380ada488ec161766e1e6.md) or [Container](../Virtualization%20methods/Container%202b6aff999a6380f69649ef04a1f00fec.md))

**Definition**: A preconfigured disk or filesystem snapshot used as a base to create new [VMs](../Virtual%20Machine%20(VM)%202b6aff999a6380ada488ec161766e1e6.md) or [containers](../Virtualization%20methods/Container%202b6aff999a6380f69649ef04a1f00fec.md) quickly and consistently.

**Context/Example**: A “Ubuntu server base image” used to spin up dozens of identical web-server [VMs](../Virtual%20Machine%20(VM)%202b6aff999a6380ada488ec161766e1e6.md), or a [Docker](https://en.wikipedia.org/wiki/Docker_(software)) image pushed to a registry for deployments.

**Related Concepts**: 

---

## Immutable Image

**Term**: Immutable Image

**Definition**: An image that is not modified after deployment; if you need a change, you rebuild a new image instead of patching the running instance.

**Context/Example**: [Containers](../Virtualization%20methods/Container%202b6aff999a6380f69649ef04a1f00fec.md) are often treated as immutable: when you need a new version of the app, you build a new container image and redeploy, rather than SSH-ing in to edit things.

**Related Concepts**: