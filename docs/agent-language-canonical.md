# Agent Language — Canonical

All constructs in Agent Language are canonical. No filler words, no scaffolding, no temporary or implied structures.

## Principles

1. Declarative: define desired outcomes, constraints, observations.
2. Composable: combine other Agents, skills, or tools explicitly.
3. Observable: record all outputs, decisions, state transitions with provenance.
4. Reconciliable: Agents propose changes; Fabric validates and reconciles state.
5. Contextual: respect environment, runtime, operational constraints.
6. Versioned: every Agent behavior, skill, memory type is versioned.
7. Human-accountable: critical decisions require human approval.

## Syntax

ENTITY: data object or actor
ACTION: operation or skill
CONDITION: pre/post constraint
RULE: logic combining entities, actions, conditions
EVENT: observable trigger
MEMORY: persistent or ephemeral state
PROVENANCE: metadata linking action to source

## Execution Semantics

- Agents never alter Fabric directly.
- Agents record evidence of all operations.
- Fabric Runtime reconciles proposed changes.
- Human accountability gates critical operations.

## Vocabulary

Agent, Skill, Tool, Memory, Event, Constraint, Decision

## Integration

TypeScript DSL, JSON/JSON-LD contracts, Rust runtime adapters

## One-line definition

Agent Language is declarative, composable, observable, and reconciliable specification for Agents to act, propose, and interact safely within AGenNext Fabric ecosystem with human accountability.