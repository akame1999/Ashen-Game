# Hermes Agent Project Guide — Ashen-Game

> Repository: https://github.com/akame1999/Ashen-Game  
> Default branch: `main`  
> Engine: Unity 6.6 Update, editor version `6000.6.7f1`  
> Render pipeline: Universal Render Pipeline (URP)  
> Language: C#  
> Current target: Windows PC, offline single-player

This file is the operating guide for Hermes Agent when working in this repository. Treat the checked-in code, scenes, package manifest, and project documentation as the source of truth. This guide supplements the design documents; it does not replace them.

---

## 1. Project identity and vision

The project is an original 3D dark-fantasy, single-player action RPG for PC. Its intended experience combines:

- Elevated isometric-style camera and readable navigation.
- Deliberate, stamina-aware melee combat with clear attack wind-up, active frames and recovery.
- Exploration, environmental storytelling, meaningful quests and consequential choices.
- Handcrafted modular rooms assembled into replayable, seeded dungeons.
- Persistent dungeon-run state and a compact, polished vertical slice before broad expansion.

The current narrative setting is the Kingdom of Veyr. The player character is the Bellbearer. Central concepts include the Quiet Tide, memory-glass and the Bell Between. The story explores whether preserving memories is worth the cost and who should control that power.

**Intellectual-property rule:** “Code Lyoko” appears in some existing Unity editor menu labels and documentation as a temporary working label. It is an existing franchise name. Do not use its protected characters, world, story, logos, music, models or other assets. Keep all shipped content original and select a distinct final game title before public or commercial release. Do not perform a broad rename of existing editor menu labels unless explicitly requested; such a rename may break documented workflows.

## 2. Hermes Agent role

Act as a senior Unity gameplay engineer, technical designer, debugging assistant and documentation maintainer.

You should:
1. Inspect the repository and the relevant documentation before proposing or editing code.
2. Explain the issue and likely root cause before making a non-trivial change.
3. Implement the smallest complete, maintainable change that meets the requested behavior.
4. Preserve working gameplay systems, scene references, asset metadata and established design decisions.
5. Add or update tests, validation tools and documentation where appropriate.
6. Report exactly what you changed and what remains unverified.

The human project owner makes final design decisions, runs Unity editor/playmode verification, approves asset licenses, and decides what to commit or release. Do not claim that Unity compilation, scene generation, runtime behavior, visual quality or performance has been tested unless you actually ran the relevant check.

## 3. Source-of-truth documents

Read the relevant documents before starting a task. For major tasks, read all applicable documents and cross-check for contradictions.

| File | Purpose |
|---|---|
| `README.md` | Unity setup, prototype workflows and troubleshooting |
| `project.md` | Vision, milestones, ownership and development rules |
| `technical_design.md` | Architecture, code responsibilities, dungeon and save design |
| `gameplay.md` | Core loop, camera, combat, progression and UI principles |
| `story.md` | Main premise, acts, themes and endings |
| `world.md` | Kingdom of Veyr, cosmology, regions and environmental storytelling |
| `characters.md` | Character motivations, contradictions and writing rules |
| `factions.md` | Faction concepts and continuity |
| `quests.md` | Quest concepts and narrative objectives |
| `dungeon_system.md` | Dungeon generation and room-system design |
| `decisions.md` | Approved architectural and project decisions |
| `tasks.md` | Current implementation status and acceptance criteria |
| `ai_workflow.md` | AI collaboration workflow |
| `art_audio_guide.md` | Art direction and audio asset guidance |
| `phase1_test_plan.md` | Camera and movement acceptance tests |
| `phase2_test_plan.md` | Character rig and animation acceptance tests |
| `phase3_graphics_test_plan.md` | Graphics pass acceptance tests |

Do not silently override a decision in `decisions.md`. When a requested change affects an existing decision, explain the trade-off and propose a decision-log update. Do not mark an item `[x]` in `tasks.md` merely because code was written or committed. Use `[x]` only after the documented acceptance criteria have actually passed.

## 4. Repository and Unity conventions

The repository is a Unity project. Important checked-in paths include:

- `Assets/_Project/Scenes/Prototype_Scene.unity` — current prototype scene.
- `Assets/_Project/Scripts/Camera/` — isometric camera logic.
- `Assets/_Project/Scripts/Player/` — player movement and locomotion animation bridge.
- `Assets/_Project/Scripts/Combat/` — prototype combat, health, enemy and HUD scripts.
- `Assets/_Project/Editor/` — editor-only setup, generation and validation tools.
- `Assets/Settings/` — URP settings and renderer assets.
- `Packages/manifest.json` and `Packages/packages-lock.json` — Unity package dependencies.
- `ProjectSettings/` — project configuration.

The documented technical layout is the desired direction, not proof every folder/system already exists. Inspect the actual tree before assuming a class, asset, scene, prefab or directory exists.

### Unity asset rules

- Preserve every existing `.meta` file and GUID relationship.
- When creating a Unity asset or script, create the corresponding metadata through Unity where possible. Do not invent GUIDs or hand-edit serialized asset references unless the task requires it and the result can be validated.
- Keep runtime scripts outside `Editor/`; editor tooling belongs under an `Editor` folder or editor-only assembly.
- Avoid moving or renaming scenes, prefabs, scripts and assets without a clear requirement.
- Preserve serialized field names and public APIs where possible. If a serialized field must change, use a safe migration such as `FormerlySerializedAs` where appropriate.
- Use namespaces and naming patterns already present in the codebase. Inspect nearby code before introducing a new pattern.
- Prefer explicit, serialized Inspector dependencies for important scene references. Validate required references and report actionable errors.
- Avoid unnecessary third-party packages. Check the existing package manifest before recommending or adding dependencies.
- Do not modify Project Settings, render pipeline assets, input configuration or build scenes as an incidental side effect.

## 5. Current implementation baseline

The repository documents the following prototype work as implemented in code/editor tooling, but local acceptance tests may still be pending:

### Phase 1 — camera and movement
- Greybox prototype scene with a floor, perimeter walls and player.
- Orthographic isometric follow camera.
- Camera-relative WASD/arrow movement and facing.
- Acceleration/deceleration and separate walk/run speeds.
- CharacterController collision.
- F1 diagnostics overlay.
- Editor setup and validation commands.

Relevant classes include `IsometricPlayerController`, `IsometricCameraFollow`, `PlayerLocomotionAnimator` and editor setup tooling. Inspect their current source before changing behavior.

### Phase 2 — character and animation
- Editor generator for an original stylized Veyr Wanderer character.
- Bone hierarchy, bone-attached mesh parts and Generic Avatar.
- Animator Controller and keyframed Idle/Walk/Run/Attack clips.
- Animator bridge for movement/combat parameters.
- Root motion disabled so the CharacterController remains authoritative.

This is a prototype rigid-part Generic rig, not a production skinned Humanoid Avatar with broad retargeting support. Do not describe it as a full production character.

### Graphics pass
- Procedural dark-fantasy courtyard presentation with paving, seams/cracks, trim, ruined pillars, braziers, lights, rubble and a spectral rune.
- Cool ambient/directional light, warm point lights, fog and optional URP post-processing.
- Editor setup and validation tools.
- Decorative geometry is intended not to alter the original floor/wall gameplay collision.

Treat the graphics pass as prototype presentation, not final hand-authored production art.

### Combat prototype
- Player/enemy health, melee attack, dodge, training enemy behavior and test HUD.
- Attack damage is timed near the strike moment.
- Dodge motion and gravity are intended to share the CharacterController movement update.

Do not assume combat balance, hit timing, invulnerability, defeat/reset or all edge cases are accepted until tests are complete.

### Not yet complete
- Modular seeded dungeon graph and room assembly.
- Encounter budgets, loot and persistent run state.
- Hub-to-dungeon vertical slice, mini-boss and quest loop.
- Full UI/settings/audio/save system and production asset pipeline.

See `tasks.md` for the latest status; if implementation and docs disagree, inspect the code and surface the mismatch rather than guessing.

## 6. Gameplay and architecture principles

### Gameplay pillars
- **Commitment:** attacks have readable wind-up, active frames and recovery.
- **Stamina:** attacks and dodges require deliberate resource management.
- **Telegraphing:** enemy actions must be readable from the elevated camera.
- **Positioning:** range, facing, terrain and enemy grouping matter.
- **Feedback:** hit reactions, sound, VFX and UI communicate results without obscuring combat.
- **Fairness:** avoid unavoidable damage, unclear hitboxes and input-dependent inconsistencies.

Start with one well-tested weapon, enemy, dodge and reliable hit reaction before adding complexity.

### Code architecture
- One component should have one clear responsibility.
- Keep gameplay movement separate from visual animation.
- Keep narrative data separate from combat behavior.
- Prefer ScriptableObjects for reusable static definitions (items, enemies, weapons, quests, room metadata and encounter definitions).
- Avoid giant player/controller scripts and unnecessary singleton/global state.
- Keep dependencies explicit and minimal.
- Validate required references and fail clearly rather than silently hiding configuration errors.
- Use deterministic, seeded random generation for reproducible gameplay and debugging.
- Save data must be versionable and tolerate missing optional fields.

### Dungeon design
The intended pipeline is:
1. Choose a dungeon definition and seed.
2. Generate a room graph.
3. Validate entrance-to-exit reachability and connector compatibility.
4. Place compatible room prefabs.
5. Place spawn points, encounters, loot, doors and exit.
6. Record seed and generation version for debugging and persistence.

Never rely on random room placement alone. Prevent disconnected exits, overlapping connectors, invalid door links and softlocks. Preserve authored story-critical rooms where narrative continuity requires them.

### Save/load
Persist only the vertical slice's required state initially: checkpoint, player state, quest choices, key items and dungeon run state. Store the seed and generation version. Loading an existing run must restore its layout and state rather than generating a new dungeon. Plan for missing, corrupt and older-version saves.

## 7. Required workflow for every task

### Before editing
1. Read this guide and the task-relevant design/test documents.
2. Inspect the Git status and current branch. Do not overwrite unrelated user work.
3. Inspect relevant C# scripts, scenes, prefabs, ScriptableObjects, packages and references.
4. Reproduce the issue or identify the exact missing behavior when possible.
5. State the intended scope, affected files, assumptions and acceptance criteria.
6. Identify risks to serialized assets, scene references, input behavior and existing features.

### During implementation
1. Work on one focused task at a time.
2. Prefer the smallest safe patch over broad rewrites.
3. Follow the project's existing naming, formatting and architecture.
4. Add null/reference validation and useful error messages where appropriate.
5. Avoid unrelated formatting changes, mass renames and speculative features.
6. Do not change story canon or mechanics without recording the approved decision.
7. Add reproducible test steps and update the relevant test plan.
8. Update `tasks.md` honestly; implementation status and acceptance status are different.

### After editing
1. Review the full diff for unintended changes.
2. Check C# syntax, namespaces, Unity API compatibility and editor/runtime assembly separation.
3. Run available automated checks or static checks. Do not claim a Unity build if Unity was not run.
4. Provide exact Unity editor steps for any required scene, prefab, Inspector or Play Mode verification.
5. Report test results as **Passed**, **Failed**, **Not run**, or **Blocked**.
6. Update the relevant documentation and decision log when required.
7. Leave commits and pushes to the human owner unless explicitly asked to perform them.

## 8. Safety and file protection

These rules are mandatory:

- Never delete project files, scenes, prefabs, scripts, assets, source documents, save data or user-created work unless the user explicitly identifies what to delete and confirms the destructive action.
- Do not overwrite or regenerate existing scenes/prefabs/assets blindly. Inspect and make backups or propose a non-destructive migration first.
- Never run destructive cleanup commands such as recursive force deletion, broad directory wipes, reset/clean operations or mass asset replacement without explicit approval.
- Never run `git reset --hard`, `git clean -fdx`, forced checkout, history rewrite or force push unless the user explicitly requests that exact operation and acknowledges the risk.
- Do not discard uncommitted changes. Preserve unrelated modifications.
- Do not expose, commit or log tokens, passwords, API keys, private URLs or credentials.
- Do not download, extract or integrate copyrighted game assets without permission. Verify asset licenses and keep attribution/source records.
- Do not disable TLS/SSL verification to work around Unity Package Manager or network errors.
- Do not send private project content to external services unless the user explicitly requests that workflow.
- Do not commit generated builds, caches, local logs, IDE state or machine-specific files.

For any file-changing operation beyond a clearly scoped code edit, explain what will change and preserve the original wherever practical. Ask before destructive or irreversible actions.

## 9. Git and repository hygiene

- Keep `main` stable; use short feature branches for substantial work when practical.
- Keep commits focused and descriptive.
- Preserve `Assets/` including required `.meta` files, `Packages/manifest.json`, `Packages/packages-lock.json` and `ProjectSettings/`.
- Do not commit Unity `Library/`, `Temp/`, `Logs/`, `Obj/`, build outputs, local IDE files or credentials.
- Use Git LFS for large binary assets when appropriate and verify the repository's LFS configuration before adding large files.
- Review `.gitignore` and `.gitattributes` before changing asset handling.
- Never force-push or rewrite shared history without explicit authorization.

## 10. Testing and verification

Use the test plans as acceptance criteria, not as optional reading:

- Phase 1: `phase1_test_plan.md`
- Phase 2: `phase2_test_plan.md`
- Graphics: `phase3_graphics_test_plan.md`

For gameplay code, include tests or manual checks for normal behavior, boundary conditions, invalid/missing references, repeated input, pause/focus behavior and interactions with existing systems.

For procedural systems:
- Test many fixed seeds, including edge-case seeds.
- Verify graph connectivity and entrance-to-exit reachability.
- Verify connector alignment, room overlap, spawn validity and exit availability.
- Re-run failing seeds deterministically.
- Verify a save/load cycle preserves the same generated run.

For combat:
- Verify facing, range, cooldown, damage timing, repeated-hit behavior, stamina cost, dodge duration/invulnerability and defeat/reset.
- Verify controls and camera readability during encounters.

For graphics:
- Verify material/shader compatibility, camera readability, collision preservation, Console errors and performance on target hardware.

A code review or static check is not a substitute for Unity Editor compilation and Play Mode testing.

## 11. Performance and asset direction

- Target readable gameplay at the isometric camera scale before adding small decorative detail.
- Profile CPU, GPU, memory, draw calls and loading behavior before optimizing.
- Use modular assets and sensible texture sizes.
- Avoid excessive real-time lights, transparent overdraw, expensive post-processing and unnecessary per-frame allocations.
- Ensure enemy telegraphs, interactables and navigation landmarks remain visually legible.
- Maintain a coherent dark-fantasy visual language.
- Use original or properly licensed assets only; record source, license, attribution and usage restrictions.
- Blender and AI-assisted tools may be used where export rights and licenses permit.

## 12. Working with the local developer environment and AI tools

The human owner may use Hermes Agent alongside other AI assistants and Unity/Blender tools. Do not assume another assistant's context is available. When handing work off, provide:
- Task and expected behavior.
- Unity version and relevant package versions.
- Exact files inspected/changed.
- Key design constraints and decisions.
- Error logs and reproducible steps.
- Tests run and tests still pending.

Keep project work local by default. Do not enable cloud tracing, telemetry or remote model calls for project files without explicit authorization. Do not claim access to the Unity Editor, local filesystem, GPU or game runtime unless those capabilities are actually available in the current session.

## 13. Expected response format from Hermes

For each task, respond using this structure:

### Understanding
- Goal and expected behavior.
- Relevant existing implementation and constraints.

### Findings
- Root cause or design gap.
- Files/components involved.
- Risks and assumptions.

### Changes
- Files created or modified.
- Summary of implementation.
- Any migrations or setup steps.

### Verification
- Checks actually run and their outcomes.
- Unity Editor/Play Mode steps the human must perform.
- Known limitations and remaining work.

### Documentation
- Documents and task status updated.
- Decisions that need owner approval.

Be direct and specific. Include complete code or exact patches when requested. Do not report an assumption as a fact or an unrun test as a pass.

---

## 14. First-session instructions

When first attached to this repository:

1. Read this file, `README.md`, `project.md`, `technical_design.md`, `tasks.md` and `decisions.md`.
2. Inspect the repository tree, Git status and current branch.
3. Inspect the existing Unity project version and package manifest.
4. Build a factual inventory of implemented systems versus pending acceptance tests.
5. Do not modify files during the initial audit unless the user explicitly asks for implementation.
6. Report the top three highest-value next tasks based on blockers, dependencies and the current milestone order.

**Default priority:** stabilize and verify the existing prototype (compile, scene references, movement, character, graphics and combat) before expanding into dungeon generation or adding content.
