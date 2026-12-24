# Planner Framework - Quick Reference

## Installation

```bash
# Core
pip install pyyaml click networkx pydantic python-dateutil

# Web UI (optional)
pip install flask
# or: pip install lplan[web]
```

## CLI Commands

### Validate Plan
```bash
plan validate ./plan
# Checks: required fields, types, cross-references, design constraints
# Exit code 0 = valid, 1 = errors
```

### Analyze Priorities
```bash
plan priority ./plan
# Shows: project priority, computed score, drivers, mismatches
# ✓ = priority matches drivers, ✗ = mismatch (update priority)
```

### Show Project Dependencies
```bash
plan deps P001 ./plan
# Shows: what blocks P001, what P001 blocks, transitive deps
```

### List Blocked Projects
```bash
plan blocked ./plan
# Shows: all BLOCKED projects and their direct blockers
```

### Dependency Graph Report
```bash
plan graph-report ./plan
# Shows: total projects, dependencies, cycles, roots, leaves, cross-repo refs
```

### Show Statistics
```bash
plan stats ./plan
# Shows: project counts, % done, blocked count, priority mismatches
```

### Show Execution Timeline
```bash
plan timeline ./plan
# Shows: projects grouped by execution phase (what can run in parallel)
```

### Time Estimate Rollup
```bash
plan estimate ./plan
# Shows: total effort days, projects with/without estimates
```

### Velocity Analysis
```bash
plan velocity ./plan
# Shows: completed projects, actual vs estimated variance
```

### Log Entry
```bash
plan log P001 "Work in progress" ./plan
plan log P001 "Completed work" ./plan --status DONE
# Appends to entity's Log section, optionally updates status
```

### Update Entity
```bash
plan update P001 ./plan --status IN_PROGRESS
plan update P001 ./plan --priority HIGH
# Modifies frontmatter fields
```

### Generate Index
```bash
plan generate-index ./plan
# Regenerates INDEX.md from filesystem (repo name auto-detected from parent dir)
# Timestamp: "Last updated: YYYY-MM-DD HH:MM:SS UTC"
# Links use actual filenames, not title slugs — immune to title changes

plan generate-index ./plan --repo-name "MyProject"
# Override auto-detected repo name
```

### Web UI
```bash
plan serve ./plan                        # Read-only browser UI (port 8000)
plan serve ./plan --edit                 # Enable raw file editing
plan serve ./plan --port 9000            # Custom port
plan serve ./plan --edit --no-validate   # Skip validation on save
plan stop ./plan                         # Stop running server
plan restart ./plan                      # Restart with same options
# Server writes .plan-server.pid; stop/restart read it
```

### Initialize Plan
```bash
plan init ./new-plan --name "Project Name"
plan init ./new-plan --name "Project Name" --first-project "Initial Project"
# Creates: INDEX.md, FOCUS.md, CHANGELOG.md, REFLECTION.md, VALIDATION.md,
#          README.md, projects/, designs/, actions/
```

### Check References
```bash
plan check-refs ./plan
# Validates cross-references, flags orphaned entities, unused projects
```

### Governed Commit
```bash
plan commit ./plan -m "Updated project P001 status"
# Validates plan, stages changes, creates git commit (or reports validation errors)
```

### Generate HTML Report
```bash
plan report ./plan -o report.html
# Creates self-contained HTML with stats, tables, and SVG dependency graph
```

### Watch for Changes
```bash
plan watch ./plan
plan watch ./plan --interval 10
# Monitors plan directory, alerts on status changes, cycles, BLOCKED transitions
# (Ctrl-C to stop)
```

## Python API

### Parse Files
```python
from planner import PlanParser
from pathlib import Path

files = PlanParser.parse_directory(Path("plan/"))
for filepath, plan_file in files.items():
    print(f"{plan_file.entity.id}: {plan_file.entity.title}")
```

### Score Priorities
```python
from planner import PriorityEngine, Project

engine = PriorityEngine()
analysis = engine.analyze_project(project)

print(f"Score: {analysis['score']}")
print(f"Computed: {analysis['computed_priority']}")
print(f"Match: {analysis['match']}")
```

### Analyze Dependencies
```python
from planner import DependencyGraph

graph = DependencyGraph(projects)

# Blocking dependencies
blocking = graph.get_blocking_deps("P001")

# Impact analysis
impact = graph.impact_analysis("P001")
print(f"Unblocks: {impact['blocks']}")

# Cycle detection
if graph.has_cycles():
    print(f"Cycles: {graph.find_cycles()}")

# Execution order
order = graph.get_topological_order()
```

### Validate Schema
```python
from planner import SchemaValidator

validator = SchemaValidator()
if validator.validate_entity(project):
    print("Valid")

if validator.validate_relationships(entities):
    print("No broken refs")
```

## YAML Frontmatter Format

### Concept
```yaml
---
id: C001
title: Concept Name
type: mode           # mode | term | pattern | constraint | rule | finding
status: STABLE       # STABLE | DRAFT | DEPRECATED
created: 2026-08-20
updated: 2026-08-20
related:             # optional: plan IDs, schema files, result files
  - D001
  - test-schema.json
---
```

**When to add a concept** — use a Concept (not a Thesis or Design) when:
- The abstraction is already validated and stable, not a hypothesis you're testing
- You want a precise, lookup-able definition that future sessions can reference
- It captures a hard constraint, an operating mode, or a structural rule that affects
  multiple designs/projects and isn't documented anywhere else
- A Thesis captures *what you believe*; a Concept captures *what you have confirmed*

**Concept types:**
- `mode` — an operating configuration with defined inputs, outputs, and trade-offs
- `term` — a domain-specific term with a precise, non-obvious definition
- `pattern` — a recurring structural or behavioral pattern worth naming
- `constraint` — a hard rule that limits design space (often cross-cutting)
- `rule` — a validated heuristic or decision rule
- `finding` — a validated empirical result too stable/important to leave in a journal entry

### Thesis
```yaml
---
id: T001
title: Falsifiable belief about how the world works
status: HELD         # HELD | QUESTIONING | ABANDONED
conviction: 7       # 1-10 integer: how confident are you?
created: 2026-08-20
updated: 2026-08-20
parent_thesis: []   # optional: related/predecessor theses
---
```

**When to add a thesis** — use a Thesis when:
- You have a falsifiable belief about markets, technology, or human behavior
- This belief informs which master plans and projects get pursued
- You can articulate what evidence would change your mind
- A Thesis captures *what you believe*; a Concept captures *what you have confirmed*

**Conviction scale:**
- 8-10 — strong evidence, low uncertainty
- 5-7 — moderate evidence, willing to bet on it
- 1-4 — early hypothesis, needs validation

### Project
```yaml
---
id: P001
title: Project Title
status: PLANNING
priority: HIGH
priority_drivers:
  - strategic_edge
created: 2026-08-20
updated: 2026-08-20
depends:
  - P002
  - ltools:L001
enables:
  - P003
external_dependencies:
  - repo: external_sys
    feature: "Feature name"
    status: DONE
    blocking: false
estimate:
  effort_days: 5.0
  confidence: high
  started: 2026-08-20
  completed: 2026-08-25
---
```

**Estimate fields (all optional):**
- `effort_days`: Estimated effort in days (float)
- `confidence`: low | medium | high
- `started`: Date work started (ISO format)
- `completed`: Date work completed (ISO format)

### Design
```yaml
---
id: D001
title: Design Title
status: PLANNING
project: P001
created: 2026-08-20
updated: 2026-08-20
---
```

### Action
```yaml
---
id: A001
title: Task Title
status: IN_PROGRESS
design: D001
project: P001
priority: HIGH
created: 2026-08-20
updated: 2026-08-20
---
```

### Outcome
```yaml
---
id: O001
title: Integration Handoff — from Us, for the Next Repo
status: DONE          # typically DONE — documents work already shipped
project: P001          # optional
audience: [other-repo-1, other-repo-2]   # which repos this was written for
sources: [D001, A001]                     # which designs/actions this distills
created: 2026-08-20
updated: 2026-08-20
---
```

**When to add an outcome** — use an Outcome (not a Design or Action) when:
- Real work has already shipped, and you're writing it up for a DIFFERENT repo's
  maintainer to read, not just recording this repo's own history
- A Design specifies work not yet done; an Action is a terse task; an Outcome is a
  retrospective/handoff meant to be read start to end by someone else

### Inbox Message
```yaml
---
id: I001
title: Short Subject Line
status: IDEA           # IDEA = unread, DONE = acknowledged (reused loosely)
from_project: EphemNet
to: lplan maintainers
created: 2026-08-20
updated: 2026-08-20
---
```

**When to add an inbox message** — use an InboxMessage (not an Action) when:
- Another repo or agent is leaving a short, dated note for THIS repo's maintainers
  (a tool-extension request, a "this is ready" pointer) — not a task to schedule,
  not a body of finished work (see Outcome for that)

## Title Conventions

In the Items view and throughout the UI, entity titles display as: **ID badge** + **Title text** + **Parent ID badges** (if applicable).

### Title field content (YAML):
The `title` field in your entity file should contain **only the main descriptive name**, nothing else.

### What appears in the title display:
- **Entity ID** (P001, D001, T001, C001, etc.) — shown as a color-coded badge
- **Title text** — your concise human-readable name
- **Parent entity IDs** (if applicable) — shown as badges (e.g., P001 parent for designs, D001 for actions)

### What does NOT go in the title field:
- Related file names or schema references → use `related` field instead
- Concept type (mode, term, pattern, etc.) → shown separately as badge
- Status, priority, or stakeholder → shown in separate columns/badges
- Dependency or enables list → shown via other fields
- Any metadata that belongs in structured YAML fields

### Examples (title field content only):

| Entity Type | Good Title | ❌ Bad Title |
|---|---|---|
| Concept | `Event-Driven Mode` | `Event-Driven Mode (event-schema.json, pub-sub-rules.json)` |
| Thesis | `Async Improves UX` | `Async Improves UX (conviction: 8/10, HELD)` |
| Project | `Build Auth Service` | `Build Auth Service [P001→P003, HIGH, strategic_edge]` |
| Design | `JWT Token Strategy` | `JWT Token Strategy (for P001, auth-spec.json)` |
| Action | `Implement Token Validation` | `Implement Token Validation (D001→A002, HIGH)` |
| Outcome | `Stripe Integration Handoff` | `Stripe Integration Handoff (for cinderapps, offgridapp, DONE)` |
| Inbox Message | `O001 Is Ready` | `O001 Is Ready (from: EphemNet, to: lplan maintainers)` |

**Golden rule:** Your title field should be readable in a plain text editor without any special characters or metadata cruft. The UI layers on ID badges and parent links — your title just needs to name the thing.

## Enums

### Status
General: `IDEA` | `PLANNING` | `IN_PROGRESS` | `BLOCKED` | `DONE` | `DEFERRED` | `CANCELLED`  
Thesis-specific: `HELD` | `QUESTIONING` | `ABANDONED`  
Concept-specific: `STABLE` | `DRAFT` | `DEPRECATED`

### Priority
`HIGH` | `MEDIUM` | `LOW`

### Driver Weights (Core Framework)
| Driver | Weight |
|--------|--------|
| `critical_live_path_only` | +2.5 |
| `live_critical` | +2.0 |
| `improves_active` | +1.5 |
| `enables_multiple` | +1.5 |
| `strategic_edge` | +1.0 |
| `improves_accuracy` | +1.0 |
| `technical_debt` | +0.5 |
| `blocked_on_infrastructure` | -2.5 |
| `deferred_wait_*` | -2.0 |

### Priority Mapping
| Score | Priority |
|-------|----------|
| ≥ 2.0 | HIGH |
| 1.0–1.9 | MEDIUM |
| < 1.0 | LOW |

## File Structure
```
plan/
  INDEX.md          ← dashboard (auto-generated or hand-maintained)
  FOCUS.md          ← current active/blocked/next (rewritten each session)
  CHANGELOG.md      ← append-only status change log
  REFLECTION.md     ← append-only learnings, gotchas, patterns
  VALIDATION.md     ← validation workflow reference
  README.md         ← framework overview
  concepts/         ← stable named abstractions (modes, terms, constraints, rules)
    C001-name.md
  theses/           ← falsifiable beliefs about the world
    T001-name.md
  master_plans/     ← constrained possibilities seeded by theses
    M001-name.md
  projects/         ← high-level goals
    P001-name.md
  designs/          ← architectural specs and decisions
    D001-name.md
  actions/          ← concrete implementation task lists
    A001-name.md
```

### FOCUS.md format (rewritten, not appended)
```markdown
## Active
What is being worked on right now.

## Blocked
What cannot proceed and why.

## Next
Ordered list of next 2–4 concrete steps.

## Parked
Threads set aside on purpose; carried over as they stand on a rewrite.
```

### REFLECTION.md format (append-only)
```
YYYY-MM-DD | CATEGORY | insight text
```
Categories: `GOTCHA` · `PATTERN` · `LEARNING` · `WARNING` · `DECISION`

## Common Patterns

### Check What Blocks Progress
```bash
plan blocked plan/
# Shows all BLOCKED projects + direct blockers
```

### Find Critical Projects
```bash
plan graph-report plan/
# Look for projects with high fan-in (many dependents)
```

### Validate Before Commit
```bash
#!/bin/bash
plan validate plan/ || exit 1
plan graph-report plan/ | grep -q "Cycles: No" || exit 1
```

### Compute Priorities Programmatically
```python
from planner import *
from pathlib import Path

files = PlanParser.parse_directory(Path("plan/"))
engine = PriorityEngine()

for plan_file in files.values():
    if hasattr(plan_file, 'entity') and plan_file.entity.__class__.__name__ == 'Project':
        analysis = engine.analyze_project(plan_file.entity)
        if not analysis['match']:
            print(f"{analysis['project_id']}: update priority")
```

### Find Transitive Dependencies
```python
from planner import *

graph = DependencyGraph(projects)
transitive = graph.get_transitive_deps("P001")
print(f"P001 depends on (transitively): {transitive}")
```

## Troubleshooting

| Issue | Solution |
|-------|----------|
| ModuleNotFoundError | Set `PYTHONPATH=src` or `PYTHONPATH=/path/to/lplan/src` |
| "Referenced project not found" | Check project exists: `find plan/ -name "*P999*"` or it's cross-repo (`repo:P999`) |
| Priority mismatch | Run `plan priority`, update priority field to match computed |
| Cycles detected | Run `plan graph-report`, break circular dependency |
| Slow validation | Check for very large `plan/` directory, validate subdirs separately |

## Example: Complete Workflow

```bash
# 1. Validate structure
plan validate plan/

# 2. Check priorities
plan priority plan/

# 3. Find what blocks progress
plan blocked plan/

# 4. Drill into specific dependency
plan deps P001 plan/

# 5. Full analysis
plan graph-report plan/
```

## Environment Setup

### Bash
```bash
# .bashrc or .zshrc
export PYTHONPATH="/path/to/lplan/src:${PYTHONPATH}"
alias plan="python3 -m planner.cli"
```

### Python Script
```python
import sys
sys.path.insert(0, '/path/to/lplan/src')
from planner import *
```

### CI/CD (.github/workflows/validate.yml)
```yaml
- name: Validate plan
  run: |
    pip install pyyaml click networkx pydantic python-dateutil
    PYTHONPATH=src python3 -m planner.cli validate plan/
    PYTHONPATH=src python3 -m planner.cli graph-report plan/ | grep -q "Cycles: No"
```

---

**Need more?** See IMPLEMENTATION.md for architecture, TROUBLESHOOTING.md for issues.
