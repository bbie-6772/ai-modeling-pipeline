---
name: blender-director
description: Coordinate a Blender production brief, select local specialist skills, or match a reference through staged modeling and visual checks.
license: MIT
metadata:
  author: https://github.com/arjun988
---

# Blender Director

Use this route for multi-stage asset production. For a single known operation, go directly to its specialist.

1. Read the [modeling workflow](../../../docs/workflows/modeling.md), the current run, and the asset's approved scope. Use asset_pipeline.planner for the current stage. Record target, silhouette, material/texture needs, engine and the actual budgets in the existing run record.
2. Select the specialist for the immediate phase from the table. If a reference was supplied, complete the [reference analysis](../references/reference-analysis-template.md). Use the [reference matching procedure](../references/reference-image-match.md) to set the camera, check large forms and log gaps after each fixed-camera comparison.
3. Use the [Blender execution route](../../../docs/workflows/blender-preview.md) to choose tools for the current stage. Check the exact Blender scene and output path before mutations. Keep live exploratory work in the requested new proxy or candidate workspace, and use the repository's guarded execution route for production geometry changes.
4. Review each consequential pass with a targeted scene query and image. Record material or lighting problems separately from geometry; keep unsolved items open. Record approval and evidence in the existing run rather than a separate director verdict.

| Work | Specialist |
|---|---|
| Blockout and modifier-based modeling | [blender-modeler](../blender-modeler/SKILL.md) |
| Mechanical forms or everyday props | [hard-surface](../hard-surface/SKILL.md) or [prop-artist](../prop-artist/SKILL.md) |
| Character mesh, retopology and rig | [character-artist](../character-artist/SKILL.md), [retopology](../retopology/SKILL.md), [rigging](../rigging/SKILL.md) |
| UV layout, material graph or texture bakes | [uv-workflow](../uv-workflow/SKILL.md), [materials](../materials/SKILL.md), [texture-workflow](../texture-workflow/SKILL.md) |
| Camera comparison, shading and light | [lighting](../lighting/SKILL.md), [rendering](../rendering/SKILL.md) |
| Cleanup, budgets and visual review | [asset-optimization](../asset-optimization/SKILL.md), [qa-review](../qa-review/SKILL.md) |
| Export preparation and Unity settings | [export-pipeline](../export-pipeline/SKILL.md), [unity-export](../unity-export/SKILL.md). Run the repository's [Unity workflow](../../../docs/workflows/unity.md) for its static-mesh checks. |
