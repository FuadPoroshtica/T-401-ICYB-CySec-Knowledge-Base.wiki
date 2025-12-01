# Orchestration

Last edited time: November 25, 2025 10:09 PM
Created by: Gísli Hrafn Halldórsson
Created time: November 25, 2025 9:47 PM
Last edited by: Gísli Hrafn Halldórsson

**Term**: Orchestration (*for [containers](../Virtualization%20methods/Container%202b6aff999a6380f69649ef04a1f00fec.md))*

**Definition**: Automated management of many [containers](../Virtualization%20methods/Container%202b6aff999a6380f69649ef04a1f00fec.md) across multiple machines; handling scheduling, scaling, health checks, and networking.

**Context/Example**: Kubernetes automatically places [containers](../Virtualization%20methods/Container%202b6aff999a6380f69649ef04a1f00fec.md) on nodes, restarts them if they die, and handles internal service discovery. Misconfigurations here can create security holes.

**Related Concepts:** Kubernetes, Docker Swarm, service mesh, automation