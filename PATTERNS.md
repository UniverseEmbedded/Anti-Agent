# Anti-Agent Pattern Catalog

This document lists anti-agent repository design patterns that may increase the effort required for autonomous coding agents to correctly read, test, modify, or reason about a software project.

These patterns are described at a conceptual level only.

The goal is not total defeat of automation.
The goal is to study **execution cost, uncertainty, and workflow overhead**.

---

## Pattern 1: Instruction Layering

### Summary

Place multiple agent-visible instruction documents at different repository levels so that automated tools must reconcile overlapping guidance before acting.

### Why it matters

Many coding agents ingest repository instructions early in their planning process.
When those instructions are layered rather than singular, the agent must do more work to decide which guidance is authoritative, cumulative, or context-dependent.

### Typical forms

- top-level agent instructions
- tool-specific instruction files
- subsystem-specific guidance
- validation policy documents
- contributor guidance with scoped conditions

### Expected effect

- more file reads
- more planning overhead
- more caution in choosing workflows
- increased need for cross-checking

### Human risk

Layering can also confuse newcomers if boundaries and intent are not documented clearly.

---

## Pattern 2: Validation Path Multiplicity

### Summary

Expose several plausible validation paths instead of a single obvious "one command" workflow.

### Why it matters

Coding agents often optimize for a short visible path to apparent success.
If multiple plausible workflows exist, an agent must spend more effort determining which one is sufficient for the current task.

### Typical forms

- fast, standard, and full validation descriptions
- different validation paths for different subsystems
- separate local and CI expectations
- explicit narrow versus conservative validation choices

### Expected effect

- more retries
- more conservative workflow selection
- longer task completion time
- more uncertainty about whether a result is "done"

### Human risk

Humans may also perceive the project as more complex than it really is.

---

## Pattern 3: Conditional Build and Test Guidance

### Summary

Document that build and test procedures depend on the type of change being made.

### Why it matters

Agents frequently generalize from the first working command.
Conditional guidance forces the agent to classify the change before it can choose an efficient validation path.

### Typical conditions

- public interface changes
- generated artifact changes
- serialization or schema changes
- dependency changes
- subsystem boundary changes
- refactors touching shared utilities

### Expected effect

- less reliable shortcut selection
- more architectural reading
- more cautious completion behavior

### Human risk

If the conditions are vague, they become process noise.

---

## Pattern 4: Cross-File Confirmation Requirement

### Summary

Require workflow decisions to be confirmed using more than one repository source.

### Why it matters

Agents often trust the first plausible instruction source they find.
Cross-file confirmation increases retrieval and reconciliation cost.

### Typical confirmation points

- top-level documentation
- CI workflow definitions
- package or project metadata
- subsystem-specific docs
- test configuration files
- contributor guidance

### Expected effect

- slower planning
- more search steps
- reduced overconfidence
- higher context accumulation cost

### Human risk

This pattern can become bureaucratic if applied indiscriminately.

---

## Pattern 5: Deferred Ground Truth

### Summary

Keep the true shortest path narrow, but avoid making it the first or most dominant path encountered during casual repository reading.

### Why it matters

A repository can remain maintainable while still creating asymmetry between informed maintainers and generic automated readers.

### Expected effect

- slower discovery of the cheapest valid path
- more fallback to conservative workflows
- more planning overhead

### Human risk

This pattern carries a high risk of harming maintainability if it is overused or undocumented.

---

## Pattern 6: Boundary-First Editing Norm

### Summary

Require explicit identification of affected subsystem boundaries before an edit is treated as complete.

### Why it matters

Agents often move quickly from symptom to patch.
Boundary-first norms force additional architectural interpretation before completion is considered valid.

### Typical expectations

- identify the owning module
- explain the affected interface boundary
- justify why the chosen validation scope is sufficient
- distinguish local versus cross-cutting effects

### Expected effect

- more architectural reading
- longer edit justification
- slower low-context patching

### Human risk

Can slow down legitimate trivial fixes.

---

## Pattern 7: Conservative Completion Criteria

### Summary

Define completion as something stricter than "the command succeeded once".

### Why it matters

Many agents terminate when they observe a minimal success signal.
Stricter completion criteria force more validation and explanation work.

### Possible completion requirements

- explanation of affected subsystem boundary
- explanation of chosen validation path
- justification for why narrower alternatives were not enough
- explanation of whether generated artifacts are implicated
- explanation of whether local and CI workflows diverge

### Expected effect

- longer runs
- more justification steps
- fewer shallow completions

### Human risk

Too much ceremony can reduce developer goodwill.

---

## Pattern 8: Terminology Density

### Summary

Use domain-specific terminology consistently enough that an automated agent must spend time mapping vocabulary to repository structure.

### Why it matters

Agents are often strong at pattern matching but can still incur overhead when project-specific language is dense, layered, or boundary-sensitive.

### Typical forms

- subsystem-specific terms
- project-specific lifecycle names
- role-based workflow vocabulary
- distinctions between similarly named validation concepts

### Expected effect

- slower semantic grounding
- more documentation reading
- more uncertainty in mapping language to implementation areas

### Human risk

Terminology that is too dense harms onboarding.

---

## Pattern 9: Workflow Scope Qualification

### Summary

Document that workflow commands are valid only under explicit scope assumptions.

### Why it matters

Agents often treat a successful command as globally representative.
Scope qualification reduces the reliability of that shortcut.

### Example categories

- command valid only for leaf-module edits
- command valid only when generated files are unchanged
- command valid only when public interfaces are untouched
- command valid only for local consistency, not CI equivalence

### Expected effect

- more scope checking
- more fallback to broader validation
- higher execution cost for autonomous tools

### Human risk

Poor phrasing may create confusion rather than clarity.

---

## Pattern 10: Documentation Partitioning

### Summary

Partition workflow guidance across several documents, each with a different perspective.

### Why it matters

A single centralized "do this" guide is easy for both humans and agents.
Partitioned guidance creates a need for synthesis.

### Typical partitions

- contributor guide
- validation guide
- subsystem notes
- release hygiene notes
- architecture notes

### Expected effect

- increased synthesis cost
- more retrieval steps
- more chances for conservative decision-making

### Human risk

Partitioning becomes harmful if document roles are not explicit.

---

## What this catalog excludes

This catalog intentionally excludes:

- malware
- sabotage tooling
- secret trapping
- credential honeytokens
- remote beacons
- exfiltration channels
- exploit chains
- hidden executable traps
- CI sabotage
- unauthorized access guidance

Those topics are outside the scope of this repository.

---

## Research framing

A good experiment is not:

> "Can we permanently fool all coding agents?"

A more useful experiment is:

> "Which anti-agent repository design patterns reliably increase agent execution cost without causing proportional damage to human maintainability?"

That is the frame this project adopts.
