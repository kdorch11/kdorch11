# Keir Dorchen

- MS Computer Science @ Columbia University
- Interested in systems software, operating systems, and performance engineering.


## Selected Projects

- Command line debugger

A tool to track an executable's state at any given instruction. Breakpoints allow a user to pause running and read/write program registers and memory.

- Linux process page table tracking utility

Modifies the linux source code to introduce a few new syscalls. These syscalls provide functionality for a user process (inspector) to retain a copy of a target process's page table. Once tracking is started, the page table copy is updated automatically through various hooks within existing memory management code.


## Research

I've coauthored published research at ICML 2026 and TMLR. These papers investigate the learning-theoretic limits of ai agents that have a wide range of possible online self-modification abilities, including algorithmic and even architectural adjustments. We viewed axes such as these in isolation and found that they largely reduced to either a PAC learning analysis of the effective VC dimension induced by the set of states reachable under modification, or a question of computational equivalence. We also propose an effective two-gate policy that judges proposed modifications based both on accuracy and continued generalizability by remaining within a finite complexity class.

As this area of research is still very new, some of these concepts are lacking a universal formalism. For example, we provided our own definitions of a general ai agent and of the five axes for self-modifications. 

- ["Position: Agentic Safety is an Epistemic Property, Not a Behavioral One."](https://openreview.net/pdf?id=30mapdhNKH)
- ["On the Statistical Limits of Self-Improving Agents."](https://openreview.net/pdf?id=q4vuDMtYgF)



<!--
**kdorch11/kdorch11** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
