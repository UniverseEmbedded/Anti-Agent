# Anti-Agent Engineering

A documentation-only open project for studying how software repositories can be structured to impose higher execution cost and cognitive overhead on autonomous coding agents, while remaining interpretable to human maintainers.

> This repository is a research and documentation project.
> It is not malware, not a sabotage toolkit, not an exploit framework, and not an operational product for compromising third-party systems.

---

## Overview

Autonomous coding agents increasingly read repository instructions, inspect build and test paths, modify code, and propose or apply changes with limited human supervision.

This project studies a narrower software engineering question:

> Can a repository be intentionally designed so that automated coding agents become slower, less certain, or more expensive to use, while the repository remains understandable to human maintainers?

This repository focuses on **concepts, taxonomies, documentation patterns, and evaluation methodology**.

It contains **no code**, **no binaries**, **no scripts**, and **no executable artifacts**.

---

## What this project is

Anti-Agent Engineering is a public documentation project for discussing:

- repository-level anti-agent design for coding agents
- agent-visible instruction layering
- validation path complexity
- cross-file workflow confirmation requirements
- human-versus-agent maintainability trade-offs
- experimental methods for measuring agent slowdown

This project is intended for:

- software engineering researchers
- AI evaluation researchers
- maintainers studying repository ergonomics
- AI safety and robustness researchers
- benchmark designers
- tool builders studying agent failure modes

---

## What this project is not

This repository is **not**:

- a virus
- a trojan
- ransomware
- spyware
- an exploit kit
- a credential theft toolkit
- a prompt injection payload collection
- an infrastructure sabotage playbook
- a CI/CD disruption guide
- an operational red-team toolkit

This repository does **not** contain:

- attack code
- malware samples
- automated transformation scripts
- remote callbacks
- credential honeytokens
- exfiltration payloads
- hidden executable traps

---

## Scope

This repository covers:

- conceptual anti-agent repository design
- documentation-based anti-agent patterns
- repository structure patterns
- measurement and evaluation methods
- disclosure and ethics considerations

This repository does **not** cover:

- malicious deployment
- covert compromise techniques
- persistence
- privilege escalation
- exploit construction
- remote command execution
- stealth or evasion
- credential trapping
- real-world attack operations

---

## Why "anti-agent"?

The term **anti-agent** is used deliberately to describe defensive design against autonomous tool characteristics.

The purpose of this project is not to claim that repositories can completely defeat advanced coding agents.
Instead, the project studies whether repository design choices can introduce **measurable resistance** for automated tools, such as:

- more file reads
- more build/test retries
- more uncertainty in workflow selection
- more time to identify subsystem boundaries
- more conservative validation behavior

The relevant research question is not:

> "Can we fool an agent forever?"

A better research question is:

> "Which repository patterns reliably increase agent execution cost without causing proportional harm to human maintainability?"

---

## Repository contents

- `DISCLAIMER.md` — safety, legal, and ethics clarifications
- `PATTERNS.md` — catalog of non-executable repository anti-agent patterns
- `EVALUATION.md` — suggested methodology for evaluating human-versus-agent maintenance cost
- `LICENSE` — project license

---

## Design principles

This repository follows six principles:

1. **Documentation only**
2. **Research framing first**
3. **No executable content**
4. **No malware-adjacent operational material**
5. **No secret handling or credential traps**
6. **Reproducibility through structure, not tooling**

---

## Intended use

Appropriate uses include:

- academic discussion
- software engineering research
- controlled internal experiments
- benchmark design
- documentation review
- robustness analysis of coding agents

Inappropriate uses include:

- sabotaging real third-party projects
- deploying undocumented anti-agent design into active collaborative environments
- misleading contributors without disclosure
- publishing harmful artifacts disguised as documentation
- interfering with developer tools or CI systems

---

## Project status

This repository is a deliberately small, text-only starting point.

It is meant to serve as:

- a vocabulary scaffold
- a pattern catalog
- a research framing document
- a reviewable public artifact

---

## Citation and attribution

If you build on this repository, please preserve attribution and license terms.

Suggested citation format:

> Anti-Agent Engineering. Documentation-only open project on repository design patterns for studying maintenance asymmetry between human developers and autonomous coding agents.

---

## License

This project is licensed under **Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)**.

See `LICENSE` for details.

---

## Final clarification

This repository is about **software engineering research and documentation**.

It should not be interpreted as:

- malicious software
- a destructive toolkit
- a vulnerability package
- a guide for compromising systems

No code is shipped here.
Only documents.
