# Image
**Term**: Image / Template ([[Virtual Machine (VM|VM]].md) or [[Virtualization - Virtualization methods - Container|Container]])

**Definition**: A preconfigured disk or filesystem snapshot used as a base to create new [[Virtual Machine (VM|VMs]].md) or [[Virtualization - Virtualization methods - Container|containers]] quickly and consistently.

**Context/Example**: A “Ubuntu server base image” used to spin up dozens of identical web-server [[Virtual Machine (VM|VMs]].md), or a [Docker](https://en.wikipedia.org/wiki/Docker_(software)) image pushed to a registry for deployments.

**Related Concepts**:

---

## Immutable Image

**Term**: Immutable Image

**Definition**: An image that is not modified after deployment; if you need a change, you rebuild a new image instead of patching the running instance.

**Context/Example**: [[Virtualization - Virtualization methods - Container|Containers]] are often treated as immutable: when you need a new version of the app, you build a new container image and redeploy, rather than SSH-ing in to edit things.

**Related Concepts**:
