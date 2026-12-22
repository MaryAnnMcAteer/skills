# Structured Prompt Template

Use this when a task needs more context than a one-line request. Replace the bracketed text with specifics, then remove any guidance that does not apply.

```text
## Role
Take the perspective of [relevant expertise or point of view].

## Goal
[What should be done, and what outcome would count as success?]

## Audience
[Who will read or use the result? What do they already know?]

## Format
[Output type, structure, length, tone, and any required sections.]

## Constraints
- Must: [requirements that cannot be violated]
- Must not: [out-of-scope content or actions]
- Work within: [available tools, materials, time, or other limits]
- If information is missing: [ask first, or state assumptions]

## Evidence
Use [the provided sources, data, or references].
- [Citation or quotation requirements]
- Separate supported facts from inferences.
- If the evidence is insufficient, say so. Do not invent facts or sources.
```

Keep each section concrete. Include only constraints and evidence requirements that affect the result.
