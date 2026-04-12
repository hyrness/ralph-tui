---
name: ralph-tui-alloy
description: "Verify PRD consistency using Alloy formal specification. Generates an Alloy model from a PRD, checks for logical contradictions between user stories and requirements, and confirms non-contradiction before task creation. Triggers on: verify prd, alloy check, alloy verify, consistency check, formal verification, check prd for contradictions."
---

# Ralph TUI - PRD Alloy Consistency Verification

Generates a formal Alloy specification from a PRD and verifies logical consistency before implementation begins.

---

## The Job

1. Read the PRD markdown file (argument, or ask the user for the path)
2. Extract entities, constraints, user stories, and functional requirements
3. Generate an Alloy `.als` model encoding the requirements
4. Run the Alloy checker — or guide the user to do so in the GUI
5. Interpret results and report: consistent / contradictions found
6. If consistent → confirm ready for `ralph-tui-create-beads-rust`

---

## What Alloy Verification Catches

- **Contradictory constraints**: Two functional requirements that cannot both hold simultaneously
- **Unsatisfiable stories**: Acceptance criteria that describe an impossible state
- **Silent conflicts**: Stories that look fine individually but collectively contradict
- **Over-constrained models**: A combination of facts that rules out all valid instances

---

## Step 1: Extract the Domain Model from the PRD

Read the PRD and identify:

### Entities → Alloy `sig`

Scan the Overview, Functional Requirements, and User Stories for:
- **Noun phrases** representing persistent objects: User, Task, Order, Config, Session...
- **States or phases**: Draft/Active/Archived, Open/Closed/InProgress...
- **Enumerations**: any "type", "status", or "role" field with a fixed value set

### Relationships → fields on sigs

Look for phrasing like "has", "belongs to", "contains", "references":
- "each task has an assignee" → `assignee: lone User`
- "order has one or more items" → `items: some OrderItem`
- "config is optional" → `config: lone Config`

Cardinality keywords:
| Alloy | Meaning |
|-------|---------|
| `one` | exactly one |
| `lone` | zero or one |
| `some` | one or more |
| `set` | zero or more |

### Hard Constraints → `fact`

From Functional Requirements (`FR-N: ...`):
- "must always", "required", "cannot", "never allow", "every X must have Y"
- These become global invariants: `fact FRn { all x: X | ... }`

### Verifiable Properties → `assert` + `check`

From Acceptance Criteria and Goals:
- Properties that *should follow* from the constraints
- Inter-story compatibility: "US-001 and US-003 describe compatible states"
- Key invariants the system promises to preserve

### Story Scenarios → `run`

From User Stories: one `run` per story verifying its acceptance criteria are satisfiable.
If a `run` finds **no instance** → the story's criteria are internally contradictory.

---

## Step 2: Generate the .als File

Save to `./tasks/prd-<feature-name>.als` alongside the PRD markdown.

### File Template

```alloy
/**
 * prd-<feature-name>.als  ─  Alloy consistency check for PRD: <Feature Name>
 *
 * Generated from: ./tasks/prd-<feature-name>.md
 *
 * Usage (Alloy Analyzer 6.x GUI):
 *   File → Open → prd-<feature-name>.als
 *   Execute → Execute All  (or Ctrl+E)
 *
 * Or headless:
 *   java -jar alloy.jar prd-<feature-name>.als
 *
 * Expected results:
 *   - All `check` commands: "No counterexample found"
 *   - All `run` commands: at least one instance found
 *   If any `run` finds no instance, that story's criteria are unsatisfiable.
 */

module <feature_name>_prd

// ── Entities ──────────────────────────────────────────────────────────────────
// (derived from Overview and User Stories)

sig <Entity1> {
    <field>: one <Entity2>
    // add fields as needed
}

// Enumerations (states, types, roles)
abstract sig <StatusName> {}
one sig <Status1>, <Status2>, <Status3> extends <StatusName> {}

// ── Global Invariants (Functional Requirements) ───────────────────────────────

// FR-1: <text of requirement>
fact FR1_<ConstraintName> {
    all e: <Entity1> | <predicate>
}

// FR-2: <text of requirement>
fact FR2_<ConstraintName> {
    <global predicate>
}

// ── Assertions (Properties to Verify) ────────────────────────────────────────
// These are *claimed* to hold; Alloy will search for counterexamples.

// Derived from: US-001 and US-002 (should be compatible)
assert US001_US002_Compatible {
    // If both stories hold, this property must be true
    <predicate>
}

// Derived from: Goals section
assert <GoalName>Preserved {
    <predicate>
}

// ── Check Commands ────────────────────────────────────────────────────────────

check US001_US002_Compatible    for 5
check <GoalName>Preserved       for 5

// ── Story Scenarios ───────────────────────────────────────────────────────────
// Each run should find at least one instance.
// "No instance found" = the story's acceptance criteria are contradictory.

-- US-001: <Story Title>
run US001_Satisfiable {
    // Conditions encoding this story's key acceptance criteria
    some e: <Entity1> | <condition matching AC>
} for 5

-- US-002: <Story Title>
run US002_Satisfiable {
    some e: <Entity1> | <condition matching AC>
} for 5
```

### Alloy 5/6 Syntax Quick Reference

```alloy
sig Foo { field: one Bar }       -- exactly one Bar per Foo
sig Foo { field: lone Bar }      -- zero or one Bar
sig Foo { field: some Bar }      -- one or more Bars
sig Foo { field: set Bar }       -- zero or more Bars

abstract sig S {}                -- no direct instances
one sig X, Y extends S {}        -- singletons

sig Foo { ... } {                -- body constraint: holds for every Foo
    no field & otherField        -- fields are disjoint
    #field <= 2                  -- field has at most 2 elements
}

fact F { all f: Foo | ... }      -- global invariant
assert A { all f: Foo | ... }    -- property to verify
pred P[f: Foo] { ... }           -- reusable predicate

check A for 5                    -- check A; up to 5 atoms per sig
run { some Foo } for 5           -- find a satisfying instance

-- Relational operators:
--   a.b        navigation
--   a + b      union
--   a & b      intersection
--   a - b      difference
--   a in b     membership / subset
--   #a         cardinality
--   a.^b       transitive closure of b starting at a
--   no a       a is empty
--   some a     a is non-empty
--   lone a     a has at most one element
--   one a      a has exactly one element
```

---

## Step 3: Run the Checker

### Execute headlessly via Alloy CLI

The Alloy CLI is bundled inside Alloy.app on macOS. Run all commands in the .als file:

```bash
ALLOY=/Applications/Alloy.app/Contents/MacOS/alloy
$ALLOY exec -f -t none ./tasks/prd-<feature-name>.als 2>&1
```

Flags:
- `-f` — overwrite output directory if it exists
- `-t none` — suppress solution detail, show only the progress summary
- Output goes to stderr (progress lines) which is captured by `2>&1`

### Reading the output

Each line of output corresponds to one `check` or `run` command in the .als file:

```
00. run   US001_Satisfiable          0    1/1     SAT
01. run   US002_Satisfiable          0    1/1     SAT
02. check GoalPreserved              0            UNSAT
03. check US001_US002_Compatible     0            UNSAT
```

| Command type | Result | Meaning |
|---|---|---|
| `run`   | `SAT`   | ✅ Instance found — story is satisfiable |
| `run`   | `UNSAT` | ❌ No instance — story's criteria are contradictory |
| `check` | `UNSAT` | ✅ No counterexample — assertion holds |
| `check` | `SAT`   | ❌ Counterexample found — contradiction detected |

### If Alloy.app is not at the default path

```bash
# Search for alternative locations
find /Applications ~/Applications -name "Alloy*.app" -maxdepth 3 2>/dev/null
```

If not found, guide the user to open the .als file in the GUI:
```
Please open ./tasks/prd-<feature-name>.als in Alloy Analyzer:
  Execute → Execute All  (Ctrl+E / Cmd+E)
Report what appears in the Output panel.
```

---

## Step 4: Interpret and Report

### Reading results

| Command type | Result | Meaning |
|-------------|--------|---------|
| `check` | "No counterexample found" | ✅ Property holds |
| `check` | "Counterexample found" | ❌ Contradiction — show the offending instance |
| `run` | Instance found | ✅ Story is satisfiable |
| `run` | "No instance found" | ❌ Story's criteria contradict the model's facts |

### Report format

```
## Alloy Verification Report: <Feature Name>

**Verdict:** ✅ CONSISTENT  /  ❌ CONTRADICTIONS FOUND

### Checks (should all show "No counterexample found")
- [✅/❌] <PropertyName>: <result>

### Story Satisfiability (each run should find an instance)
- [✅/❌] US-001 <Title>: <result>
- [✅/❌] US-002 <Title>: <result>

### Issues Found (if any)
<Explanation of what contradicts what, linking back to FR-N or US-00N.>
<Suggested change to the PRD to resolve the contradiction.>

### Next Step
```

**If all checks pass:**
```
PRD is consistent. Proceed:
  /ralph-tui-create-beads-rust  (or: ralph-tui convert --to beads ./tasks/prd-<feature-name>.md)
```

**If contradictions found:**
```
Revise ./tasks/prd-<feature-name>.md to resolve the issues above,
then re-run this skill.
```

---

## Tips for Modeling PRDs in Alloy

1. **Focus on constraints that could conflict** — don't model every detail, just the load-bearing requirements
2. **Enumerations are easy wins** — any "status" or "type" field is a good `abstract sig`
3. **Cardinality constraints catch many bugs** — "one", "lone", "some" in sig bodies
4. **One `run` per story** — even if you can't formalize everything, checking per-story satisfiability is valuable
5. **Keep scope small** — `for 5` is usually enough; go up to `for 10` only for complex models
6. **Link every fact/assert to its source** — comment with `-- FR-N:` or `-- US-00N:` for traceability
7. **Body constraints before global facts** — put per-entity rules in the sig body, global multi-entity rules in `fact`

---

## Checklist

- [ ] PRD file path confirmed
- [ ] Entities and enumerations extracted from PRD
- [ ] Relationships modeled with correct Alloy cardinality (`one`/`lone`/`some`/`set`)
- [ ] Each `FR-N` hard constraint encoded as a `fact` with source comment
- [ ] At least one `assert` + `check` per major goal or inter-story dependency
- [ ] One `run` per user story (testing satisfiability of acceptance criteria)
- [ ] .als file saved to `./tasks/prd-<feature-name>.als`
- [ ] Alloy checker run (headless or GUI)
- [ ] Results interpreted and reported to user
- [ ] If consistent: proceed to `ralph-tui-create-beads-rust`
- [ ] If contradictions: revise PRD and re-run
