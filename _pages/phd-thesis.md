---
title: "Shining Light on Critical Gaps in Memory-Safety: From Programming Language to Hardware"
permalink: /publications/phd-thesis/
author_profile: true
redirect_from:
  - /dissertation/
excerpt: "PhD thesis, KU Leuven, 2025. Secure rewind and discard of isolated domains, memory safety for unsafe Rust, and conditional capabilities for CHERI."
citation_meta:
  title: "Shining Light on Critical Gaps in Memory-Safety: From Programming Language to Hardware"
  authors:
    - "Gülmez, Merve"
  date: "2025/12/10"
  dissertation_institution: "KU Leuven, Faculty of Engineering Science, Leuven, Belgium"
  language: "en"
  keywords: "memory safety; software resilience; in-process isolation; Rust; CHERI; capability architectures; uninitialized memory"
  pdf: "/files/author_version/gulmez_thesis_final.pdf"
---

**Merve Gülmez**
*PhD Thesis, KU Leuven, Faculty of Engineering Science, Leuven, Belgium, December 2025.*

Supervisors: Wouter Joosen, Jan Tobias Mühlberg, Christoph Baumann.

[[PDF]](/files/author_version/gulmez_thesis_final.pdf) &nbsp; [[KU Leuven Lirias]](https://lirias.kuleuven.be/4274569&lang=en) &nbsp; [[Defense]](/gulmezphdinvitation/)

## Abstract

Memory safety refers to a program's property of ensuring that memory is accessed only in valid and intended ways. Memory-safety guarantees can be reinforced through programming languages with built-in safety features, such as garbage collection, compile- and run-time checks, or through hardware-based solutions like capability architectures. This thesis focuses on the gaps in the current state of the art: the lack of fault tolerance of software-based mitigations for C and C++, limits of the memory-safety properties in Rust, and initialization-time safety in hardware capability architectures, such as CHERI.

C and C++ are still the preferred languages for system programming, embedded systems, and various critical applications due to their performance. However, these languages lack built-in memory-safety properties. While several well-known defense techniques can mitigate common faults and memory safety vulnerabilities in software, many do not address the challenge of software resilience and availability—specifically, whether a system can continue to function and remain responsive under attack or when subjected to malicious inputs. As a solution, we propose secure rewind and discard of isolated domains as an efficient and secure method of improving the resilience of software that is targeted by run-time attacks. We show the practicability of our methodology by realizing a software library for Secure Domain Rewind and Discard (SDRaD) and demonstrate how SDRaD can be applied to real-world software.

Rust has performance characteristics close to traditional system programming languages such as C and C++ but, unlike these languages, Rust has memory safety guarantees enforced by compile-time analysis. However, in order to interact with hardware or call into non-Rust libraries, Rust provides unsafe language features that shift responsibility for ensuring memory safety to the developer. Failing to do so may lead to memory-safety violations in Rust code, which can violate the safety of the entire application. To shield safe program sections from safety violations that may happen through unsafe language features, we adapt SDRaD to protect Rust code. To be practical, security features such as SDRaD must be easy for developers to adopt. We design a Rust-native application programming interface for SDRaD that leverages Rust's powerful metaprogramming features to enable easy sandboxing of unsafe interfaces.

Up to 10% of memory-safety vulnerabilities in languages like C and C++ stem from uninitialized variables. Capability-based addressing, such as CHERI, mitigates many memory defects, including spatial and temporal safety violations at an architectural level. CHERI, however, does not handle undefined behavior from uninitialized variables. We extend the CHERI capability model to include "conditional capabilities", enabling memory-access policies based on prior operations. This allows enforcement of policies that satisfy memory-safety objectives such as "no reads to memory without at least one prior write".

Through these contributions, this thesis furthers the pursuit of comprehensive memory safety solutions by shining light on previously under-represented challenges: improving software resilience and availability and preventing uninitialized memory access. As complementary contributions, this thesis presents an efficient and comprehensive system call interposition mechanism, and provides compiler-assisted automated compartmentalization for Rust. In addition, it evaluates different memory-safety-defense techniques, such as stack canaries and shadow stacks, in terms of their effectiveness and performance. Orthogonally to these works, it proposes an extension to CHERI for enforcing data oblivious computation to harden software against timing side channels. Finally, it discusses environmental sustainability considerations related to SDRaD.

## Core contributions

* **Rewind & Discard: Improving Software Resilience Using Isolated Domains** — M. Gülmez, T. Nyman, C. Baumann, J. T. Mühlberg. DSN 2023. [doi:10.1109/DSN58367.2023.00046](http://doi.org/10.1109/DSN58367.2023.00046)
* **Friend or Foe Inside? Exploring In-Process Isolation to Maintain Memory Safety for Unsafe Rust** — M. Gülmez, T. Nyman, C. Baumann, J. T. Mühlberg. SecDev 2023. [doi:10.1109/SecDev56634.2023.00020](https://doi.org/10.1109/SecDev56634.2023.00020)
* **Mon CHÉRI: Mitigating Uninitialized Memory Access with Conditional Capabilities** — M. Gülmez, H. Englund, J. T. Mühlberg, T. Nyman. IEEE S&P 2025. [doi:10.1109/SP61157.2025.00133](https://doi.org/10.1109/SP61157.2025.00133)

## BibTeX

<pre>
@phdthesis{gulmez2025phd,
  title  = {Shining Light on Critical Gaps in Memory-Safety: From Programming Language to Hardware},
  author = {G{\"u}lmez, Merve},
  school = {KU Leuven},
  address = {Leuven, Belgium},
  year   = {2025},
  month  = dec,
  url    = {https://lirias.kuleuven.be/4274569&lang=en}
}
</pre>
