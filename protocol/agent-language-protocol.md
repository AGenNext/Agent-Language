# Agent Language Protocol

Agent Language Protocol defines how agents express intent, action, evidence, constraints, proposals, and outcomes.

## Rule

```text
Agents express.
Fabric validates.
Runtime executes.
Human is accountable.
```

## Protocol units

```text
Intent
Entity
Action
Constraint
Event
Evidence
Proposal
Decision
Outcome
Trace
```

## Lifecycle

```text
draft
proposed
validated
authorized
reconciled
projected
completed
challenged
rejected
archived
```

## Verbs

```text
observe
propose
validate
authorize
reconcile
project
query
explain
challenge
notify
```

## Envelope

```json
{
  "id": "msg:agent-language:001",
  "type": "observe",
  "actor": "agent:edge-observer",
  "subject": "box:local",
  "intent": "intent:maintain-stable-state",
  "constraint": ["no-direct-fabric-alteration"],
  "evidence": ["trace:001"],
  "payload": {},
  "createdAt": "2026-06-07T00:00:00Z"
}
```

## Agent statement

```text
AGENT <id>
INTENT <intent>
CAN <action>
MUST <constraint>
EMITS <event>
USES <tool|skill|memory>
PROPOSES <proposal>
```

Example:

```text
AGENT surrealdb-agent
INTENT store-governed-projections
CAN query
CAN store-event
CAN store-evidence
MUST no-direct-fabric-alteration
MUST projection-only-current-state
EMITS event-stored
PROPOSES projection-update
```

## Constraints

```text
no-direct-fabric-alteration
human-accountability-required
evidence-required
provenance-required
reconciliation-before-projection
freeze-not-destroy
canonical-vocabulary-only
```

## Semantics

- `observe` records reality.
- `propose` creates candidate change.
- `validate` checks structure and meaning.
- `authorize` checks permission.
- `reconcile` decides accepted change.
- `project` publishes current state.
- `query` reads state or evidence.
- `explain` returns traceable reasoning.
- `challenge` disputes a record.
- `notify` emits status.

## Hard constraints

```text
No agent alters Fabric directly.
No output becomes truth without reconciliation.
No claim exists without evidence.
No critical decision passes without human accountability.
```

## One-line definition

Agent Language Protocol is the canonical protocol for agents to express intent, constraints, evidence, proposals, actions, and outcomes without directly altering Fabric truth.
