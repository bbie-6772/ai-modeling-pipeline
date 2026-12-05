---
name: qa-review
description: Collect Blender screenshot and geometry evidence, and draft defects for asset QA review.
license: MIT
metadata:
  author: https://github.com/arjun988
  version: "1.0.0"
  domain: blender
  role: specialist
---

# QA Review

Collect screenshot-backed findings. Record final verdicts and approval through the repository contract.

## Repository Entry Point

Follow [the Blender execution route](../../../docs/workflows/blender-preview.md) before using MCP.
Use the current project specification for budgets, units and naming. Keep production results and
approvals in the existing run and Surface Gate. Treat this skill's examples as technique guidance.
Open the relevant pipeline reference only for the stage in scope.


## When to Use

- Before export or handoff
- After major modeling/lookdev milestones
- Reference-match final compare
- Periodic scene health checks

## Workflow

```
Gather brief budgets → Screenshot key angles → Run checklists
  → List defects (severity) → Fix or reject → Re-verify → Verdict
```

## Required Screenshots

1. 3/4 hero angle
2. Ortho or profile if proportion-critical
3. Wireframe or poly overview (optional but useful)
4. Material/light beauty
5. Vs reference (if reference task)

Use `look` via MCP when connected.

## Checklists (load as needed)

- `../../../docs/contracts/game-asset-v1.md`
- `../references/visual-match-checklist.md` (reference tasks)
- `../references/naming-conventions.md`
- `../../../docs/contracts/game-asset-v1.md#qa와-프로필-정책`

## Defect Severity

| Level | Meaning |
|-------|---------|
| Blocker | Wrong scale, broken normals, fails budget badly |
| Major | Silhouette/readability issues, bad pivots |
| Minor | Naming, minor shading, small gaps |
| Note | Optional polish |

## Constraints

### MUST DO
- Record observations and evidence in the current run
- Attach or capture screenshots for visual claims
- Repeat the checks after each scoped fix

### MUST NOT DO
- Rubber-stamp without screenshots on visual tasks
- Ignore budget overruns without approval

## Reference Guide

| Topic | Reference | Load When |
|-------|-----------|----------|
| Screenshot Angles | `references/screenshot-angles.md` | When needed |
