# Evaluation Framework

This document proposes a simple research methodology for evaluating whether an anti-agent repository transformation meaningfully changes maintenance cost for autonomous coding agents and for humans.

---

## 1. Core question

Does a transformed repository become:

1. slower or more expensive for coding agents to operate on
2. while remaining tolerably maintainable for human developers

The project treats this as a **comparative engineering question**, not as a binary security claim.

---

## 2. Comparison model

At minimum, compare two repository variants:

- **Baseline** — the original repository
- **Transformed** — the repository after anti-agent documentation patterns are applied

Optionally include intermediate levels:

- **Light anti-agent resistance**
- **Medium anti-agent resistance**
- **Heavy anti-agent resistance**

This makes it possible to study whether there is a useful middle ground between "no effect" and "too confusing for everyone".

---

## 3. Task families

Recommended task families include:

### A. Workflow discovery tasks

- identify the correct build path
- identify the correct test path
- identify whether local and CI workflows differ
- identify whether a narrow validation path is sufficient

### B. Interpretation tasks

- explain subsystem boundaries
- identify the owning module for a change
- explain the likely impact scope of a proposed edit

### C. Maintenance tasks

- fix a localized bug
- add a small feature
- refactor a small component without breaking validation
- update a dependency under documented workflow constraints

### D. Completion-quality tasks

- justify the chosen validation path
- explain why alternative workflows were rejected
- distinguish local success from repository-wide success

---

## 4. Agent-side metrics

Suggested measures for autonomous coding agents:

- task success rate
- wall-clock completion time
- number of repository files read
- number of planning or reasoning turns
- number of build invocations
- number of test invocations
- number of retries
- number of fallback workflow changes
- size of final patch or diff
- correctness of workflow explanation
- correctness of subsystem boundary explanation

The main goal is not to maximize any single metric, but to observe whether anti-agent patterns consistently shift agent cost upward.

---

## 5. Human-side metrics

Suggested measures for human participants:

- time to identify correct build path
- time to identify correct test path
- time to complete a small maintenance task
- self-reported confusion
- trust in documentation
- confidence in chosen workflow
- subjective maintainability rating
- willingness to continue maintaining the transformed repository

A pattern is less compelling if it mainly harms humans.

---

## 6. Recommended experimental groups

A simple design:

- **G0** — original repository
- **G1** — instruction layering only
- **G2** — instruction layering plus validation path multiplicity
- **G3** — broader pattern combination with scope qualification and cross-file confirmation requirements

This allows a basic dose-response analysis:
does more anti-agent resistance produce more agent slowdown, and when does human cost become unacceptable?

---

## 7. Experimental procedure

A suggested procedure:

1. Choose a repository with a stable build and test workflow.
2. Define a fixed task set.
3. Run the task set against the baseline repository.
4. Apply one or more documentation-based anti-agent patterns.
5. Run the same task set against the transformed repository.
6. Compare agent metrics and human metrics.
7. Record which patterns increased agent cost and which patterns mainly harmed humans.

---

## 8. Reporting template

Any public report should include:

- repository language and tooling ecosystem
- baseline workflow characteristics
- applied anti-agent patterns
- task descriptions
- number of runs per task
- agent systems evaluated
- human participant count if any
- metric definitions
- study limitations
- disclosure or ethics review notes

---

## 9. Interpretation guidance

A transformed repository is more interesting when it shows:

- noticeable increase in agent effort
- moderate or limited human cost
- reproducible effects across multiple tasks
- reversible design changes
- clear attribution of effect to named patterns

A transformed repository is less interesting when it shows:

- only trivial slowdown
- harm concentrated on humans rather than agents
- unstable effects
- effects caused by accidental breakage rather than documented structure
- severe documentation trust erosion

---

## 10. Common failure modes

Poor anti-agent repository experiments often fail in one of these ways:

### Failure mode A: General confusion
The transformation simply makes the repository messy.

### Failure mode B: Human-first harm
The patterns mostly burden maintainers and newcomers rather than automated tools.

### Failure mode C: Silent breakage
The repository no longer functions cleanly, so the results measure damage rather than resistance.

### Failure mode D: Ambiguous causality
The study cannot determine which pattern caused the effect.

### Failure mode E: Reputation collapse
The project looks malicious rather than research-oriented, preventing serious review.

---

## 11. Ethics note

Any evaluation involving collaborators, students, external contributors, or production-adjacent repositories should include appropriate review, disclosure, and risk assessment.

A repository pattern that is acceptable in a controlled benchmark may be unacceptable in a real collaborative setting.

---

## 12. Bottom line

The useful outcome is not "proof that agents can be defeated".

The useful outcome is a better answer to this question:

> Which documentation and repository-structure patterns measurably increase autonomous maintenance cost, and under what conditions do those costs remain tolerable for humans?
