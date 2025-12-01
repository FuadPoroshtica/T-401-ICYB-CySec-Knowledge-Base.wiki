# POSIX

Last edited time: November 27, 2025 10:32 AM
Created by: Alfa Reynisdóttir
Created time: November 27, 2025 9:37 AM
Last edited by: Alfa Reynisdóttir

**Term**: POSIX

**Definition**:
Stands for “**P**ortable **O**perating **S**ystem **I**nterface” (the **X** stands for UNIX)
A family of standards that defines compatibility between different [Unix-like](Unix-Like%202b8aff999a638028bbdac1778bf7ec9d.md) operating systems. If an API works on [Unix-like](Unix-Like%202b8aff999a638028bbdac1778bf7ec9d.md) system A, then it should work on a [Unix-like](Unix-Like%202b8aff999a638028bbdac1778bf7ec9d.md) system B.

POSIX Model of permission:

- Permissions apply to three rigid categories:
    1. User (Owner)
    2. Group
    3. Others (World)
- The Bits: Read (r), Write (w), Execute (x)
- Representation: Octal (e.g., 755) or symbolic (rwxr-xr-x).

**Example:** Linux and MacOS are POSIX compliant, 

**Related Concepts**: [Unix](Unix-Like%202b8aff999a638028bbdac1778bf7ec9d.md), Linux, Permissions