# Race condition

Last edited time: November 27, 2025 10:21 AM
Created by: Ivan Ilanic
Created time: November 27, 2025 10:14 AM
Last edited by: Ivan Ilanic

**Term**: Race condition

**Definition**: When multiple threats or processes are trying to access the shared data in the same time, this is not good! This causes you not to know what will go to hell, addr leaks, memory corruption, security vulnerabilities.

**Context/Example**: 3 Threads accessing the same picture in the same time, 1st thread is looking at the picture, 2nd one changes it and 3th one deletes it… This causes chaos

**Related Concepts**: Memory, threads, cpu