# Awesome GATE CSE & DA Roadmap

[![GATE CSE](https://img.shields.io/badge/GATE-CSE%20%26%20DA-blue.svg)](https://trygateai.com/pyq)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://makeapullrequest.com)

> A data-driven GATE CSE (and overlapping GATE DA) roadmap, standard textbook list, and interactive PYQ practice set — built to score **70+** without getting lost in 200-hour video playlists.

Practice on **[trygateai.com](https://trygateai.com)**: 1,400+ official GATE CSE previous year questions, a free 20-minute diagnostic, and an optimized study path.

---

## Table of contents

- [The data-driven reality (what actually carries marks)](#the-data-driven-reality-what-actually-carries-marks)
- [The 4-phase optimal learning order](#the-4-phase-optimal-learning-order)
- [Subject-wise free lectures, textbooks & PYQs](#subject-wise-free-lectures-textbooks--pyqs)
  - [1. Programming in C & Data Structures](#1-programming-in-c--data-structures)
  - [2. Algorithms & Asymptotics](#2-algorithms--asymptotics)
  - [3. Discrete Mathematics & Graph Theory](#3-discrete-mathematics--graph-theory)
  - [4. Operating Systems](#4-operating-systems)
  - [5. Computer Organization & Architecture (COA)](#5-computer-organization--architecture-coa)
  - [6. Theory of Computation (TOC)](#6-theory-of-computation-toc)
  - [7. Database Management Systems (DBMS)](#7-database-management-systems-dbms)
  - [8. Computer Networks (CN)](#8-computer-networks-cn)
  - [9. Compiler Design](#9-compiler-design)
  - [10. Digital Logic](#10-digital-logic)
  - [11. Engineering Mathematics & General Aptitude](#11-engineering-mathematics--general-aptitude)
- [Free interactive practice & diagnostic tools](#free-interactive-practice--diagnostic-tools)
- [Contributing](#contributing)
- [Development](#development)

---

## The data-driven reality (what actually carries marks)

Most students fail GATE not because they didn't study, but because they studied in the **wrong order**.

Based on empirical analysis of **1,400+ GATE CSE questions** (see the [GATE CSE optimized study path](https://trygateai.com/study-path-gate-cs)):

| Rank | Highest-yield topics | Intensity (marks/session) | Character / question style | Practice |
| :---: | :--- | :---: | :--- | :--- |
| **1** | **[Programming in C](https://trygateai.com/pyq/programming-and-data-structures/programming-in-c)** | **2.93** | Pointers, recursion, scope (33% NAT) | [PYQs](https://trygateai.com/pyq/programming-and-data-structures/programming-in-c) |
| **2** | **[Asymptotic complexity](https://trygateai.com/pyq/algorithms/asymptotic-analysis)** | **2.80** | Master theorem, recurrence, loop tracing | [PYQs](https://trygateai.com/pyq/algorithms/asymptotic-analysis) |
| **3** | **[Virtual memory & paging](https://trygateai.com/pyq/operating-systems/memory-management-and-virtual-memory)** | **2.40** | 75% NAT — mechanical once the method is known | [PYQs](https://trygateai.com/pyq/operating-systems/memory-management-and-virtual-memory) |
| **4** | **[Cache memory mapping](https://trygateai.com/pyq/computer-organization-and-architecture/cache-memory-and-hierarchy)** | **2.33** | Direct / set-associative bit partitioning | [PYQs](https://trygateai.com/pyq/computer-organization-and-architecture/cache-memory-and-hierarchy) |
| **5** | **[Graph connectivity & trees](https://trygateai.com/pyq/engineering-mathematics/graph-theory)** | **2.33** | DFS/BFS properties, MST (Kruskal/Prim) | [PYQs](https://trygateai.com/pyq/engineering-mathematics/graph-theory) |
| **6** | **[Pipeline hazards & stalls](https://trygateai.com/pyq/computer-organization-and-architecture/instruction-pipelining)** | **1.73** | Clock-cycle calculations (67% NAT) | [PYQs](https://trygateai.com/pyq/computer-organization-and-architecture/instruction-pipelining) |
| **7** | **[Process synchronization](https://trygateai.com/pyq/operating-systems/concurrency-and-synchronization)** | **1.67** | Semaphores, Peterson's algorithm, code tracing | [PYQs](https://trygateai.com/pyq/operating-systems/concurrency-and-synchronization) |

> **Key takeaway:** Learn what is **cheap, reusable, and unlocking** first (C, Boolean algebra, logic, graphs). Then tackle the high-intensity scoring machines (cache, paging, pipelining).

---

## The 4-phase optimal learning order

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ PHASE 1: FOUNDATIONS (Month 1–2)                                            │
│ • Programming in C → Discrete Math (Logic & Sets) → Digital Logic           │
│   Unlocks data structures, CPU architectures, and formal languages          │
├─────────────────────────────────────────────────────────────────────────────┤
│ PHASE 2: CORE SYSTEMS & THEORY (Month 3–4)                                  │
│ • Data Structures & Algorithms → Theory of Computation → Operating Systems  │
│   Builds intuition for graph traversal, state machines, and memory          │
├─────────────────────────────────────────────────────────────────────────────┤
│ PHASE 3: ARCHITECTURE & DATA (Month 5–6)                                    │
│ • Computer Organization (COA) → DBMS → Computer Networks                    │
│   High NAT yield: cache, pipelining, normalization, subnetting              │
├─────────────────────────────────────────────────────────────────────────────┤
│ PHASE 4: REVISION & ACCELERATION (Month 7–8)                                │
│ • Compiler Design → General Aptitude (daily) → Full-length mocks            │
└─────────────────────────────────────────────────────────────────────────────┘
```

Full unit-by-unit order, formulas, and mastery gates: **[Interactive GATE CSE study path](https://trygateai.com/study-path-gate-cs)**.

---

## Subject-wise free lectures, textbooks & PYQs

### 1. Programming in C & Data Structures

- **Weightage:** 10–12 marks
- **Standard textbook:** *The C Programming Language* (K&R) / *Data Structures Using C* (Tanenbaum)
- **Best free lectures:** [NPTEL Introduction to Programming in C — Prof. Satyadev Nandakumar](https://nptel.ac.in/courses/106104128) / [Abdul Bari Algorithms](https://www.youtube.com/playlist?list=PLDN4rrl48XKpZkf03iYFl-O29szjTrs_O)
- **Interactive practice:** [Programming & Data Structures PYQs](https://trygateai.com/pyq/programming-and-data-structures) · [Programming in C](https://trygateai.com/pyq/programming-and-data-structures/programming-in-c)

### 2. Algorithms & Asymptotics

- **Weightage:** 7–9 marks
- **Standard textbook:** *Introduction to Algorithms* (CLRS)
- **Best free lectures:** [Abdul Bari Algorithms playlist](https://www.youtube.com/playlist?list=PLDN4rrl48XKpZkf03iYFl-O29szjTrs_O) / [MIT 6.006 Introduction to Algorithms](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/)
- **Interactive practice:** [Algorithms PYQs](https://trygateai.com/pyq/algorithms) · [Asymptotic analysis](https://trygateai.com/pyq/algorithms/asymptotic-analysis)

### 3. Discrete Mathematics & Graph Theory

- **Weightage:** 8–10 marks (inside Engineering Mathematics)
- **Standard textbook:** *Discrete Mathematics and Its Applications* (Kenneth Rosen)
- **Best free lectures:** [NPTEL Discrete Mathematics — Prof. Sugata Gangopadhyay](https://nptel.ac.in/courses/111107058)
- **Interactive practice:** [Discrete Mathematics PYQs](https://trygateai.com/pyq/engineering-mathematics/discrete-mathematics) · [Graph theory](https://trygateai.com/pyq/engineering-mathematics/graph-theory) · [All Engineering Mathematics](https://trygateai.com/pyq/engineering-mathematics)

### 4. Operating Systems

- **Weightage:** 8–10 marks
- **Standard textbook:** *Operating System Concepts* (Silberschatz, Galvin, Gagne)
- **Key focus:** Multi-level paging, semaphores, CPU scheduling, Banker's algorithm
- **Interactive practice:** [Operating Systems PYQs](https://trygateai.com/pyq/operating-systems) · [Virtual memory](https://trygateai.com/pyq/operating-systems/memory-management-and-virtual-memory) · [Synchronization](https://trygateai.com/pyq/operating-systems/concurrency-and-synchronization)

### 5. Computer Organization & Architecture (COA)

- **Weightage:** 8–11 marks
- **Standard textbook:** *Computer Organization and Embedded Systems* (Hamacher) / Patterson & Hennessy
- **Key focus:** Cache hit ratios, 5-stage pipelining stalls, IEEE 754 floating point
- **Interactive practice:** [COA PYQs](https://trygateai.com/pyq/computer-organization-and-architecture) · [Cache memory](https://trygateai.com/pyq/computer-organization-and-architecture/cache-memory-and-hierarchy) · [Pipelining](https://trygateai.com/pyq/computer-organization-and-architecture/instruction-pipelining)

### 6. Theory of Computation (TOC)

- **Weightage:** 7–9 marks
- **Standard textbook:** *Introduction to Automata Theory* (Hopcroft & Ullman) / Michael Sipser
- **Key focus:** Minimal DFA states, closure properties, undecidability reductions
- **Interactive practice:** [TOC PYQs](https://trygateai.com/pyq/theory-of-computation)

### 7. Database Management Systems (DBMS)

- **Weightage:** 6–8 marks
- **Standard textbook:** *Database System Concepts* (Korth, Silberschatz) / Navathe
- **Key focus:** BCNF & 3NF lossless decomposition, conflict serializability, B+ trees
- **Interactive practice:** [DBMS PYQs](https://trygateai.com/pyq/databases)

### 8. Computer Networks (CN)

- **Weightage:** 7–9 marks
- **Standard textbook:** *Computer Networking: A Top-Down Approach* (Kurose & Ross)
- **Key focus:** IPv4 CIDR subnetting, TCP congestion control, sliding-window flow control
- **Interactive practice:** [Computer Networks PYQs](https://trygateai.com/pyq/computer-networks)

### 9. Compiler Design

- **Weightage:** 4–6 marks
- **Standard textbook:** *Compilers: Principles, Techniques, and Tools* (Dragon Book — Aho & Ullman)
- **Key focus:** LL(1) / LR(0) / LALR parser tables, syntax-directed translation (SDT)
- **Interactive practice:** [Compiler Design PYQs](https://trygateai.com/pyq/compiler-design)

### 10. Digital Logic

- **Weightage:** ~5–6 marks
- **Standard textbook:** *Digital Design* (Morris Mano) / *Fundamentals of Digital Logic* (Brown & Vranesic)
- **Key focus:** Boolean algebra, K-maps, combinational/sequential circuits, number representation
- **Interactive practice:** [Digital Logic PYQs](https://trygateai.com/pyq/digital-logic) · [Boolean algebra](https://trygateai.com/pyq/digital-logic/boolean-algebra-and-minimization)

### 11. Engineering Mathematics & General Aptitude

- **Weightage:** 28 marks combined (13 math + 15 aptitude)
- **Interactive practice:**
  - [Engineering Mathematics PYQs](https://trygateai.com/pyq/engineering-mathematics)
  - [General Aptitude PYQs](https://trygateai.com/pyq/general-aptitude) (quantitative, verbal, spatial, analytical)

---

## Free interactive practice & diagnostic tools

Tools on [GateAI](https://trygateai.com) for serious GATE CSE aspirants:

1. **[Topic-wise GATE CSE PYQ archive](https://trygateai.com/pyq)** — 1,400+ official questions with step-by-step solutions, examiner-trap notes, and Socratic hints.
2. **[Free 20-minute GATE CS diagnostic](https://trygateai.com/)** — pinpoint subject blind spots and marks left on the table. How it works: [trygateai.com/how-it-works](https://trygateai.com/how-it-works).
3. **[Interactive GATE CSE study path](https://trygateai.com/study-path-gate-cs)** — topic order, weightage, and PYQ strategy.

Other free community tools:

- **[GateTrack](https://gatetrack.pages.dev/)** ([GitHub](https://github.com/UtsavMurudi/GateTrack), MIT) — free, no-login study planner with a pre-loaded 11-subject GATE CS/IT syllabus (82 chapters, 464 lectures, 90 DPPs, 63 planned tests), adaptive timetable, FSRS-6 spaced repetition, PYQ tracker, and Study Clock. Runs privately in the browser or locally on desktop.

GATE DA shares Engineering Mathematics, Programming, and General Aptitude with CSE. Use those hubs above; the archive itself is GATE CSE papers.

---
