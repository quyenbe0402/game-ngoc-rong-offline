# MASTER GAME SPECIFICATION & AUTONOMOUS BUILD PLAN
## Ngọc Rồng Offline - Đại Hội Võ Thuật
### HTML5 + CSS + JavaScript | Offline-first | GitHub-driven development

---

# 0. MANDATORY START HERE

This file is the master specification and execution plan for the project.

Repository:
`https://github.com/quyenbe0402/game-ngoc-rong-offline`

Primary gameplay/UI reference:
`https://github.com/nvt25/Online_nro`

The AI Game Development Agent MUST read this file before implementing the project.

The agent MUST also inspect the current project repository before changing anything.

The agent must build the actual game in the GitHub repository, not merely describe code in chat.

The repository is the source of truth.

---

# 1. CORE PROJECT IDENTITY

## 1.1 Project name

**Ngọc Rồng Offline - Đại Hội Võ Thuật**

## 1.2 Goal

Build a playable offline 2D web game whose gameplay flow, combat feel, character states, skill presentation, UI structure, tournament progression, and overall presentation are closely based on the selected Ngọc Rồng reference.

The goal is NOT to turn the project into a generic RPG, generic beat-em-up, generic platform fighter, or a newly invented game design.

The agent must preserve the requested game identity.

## 1.3 Platform

Mandatory:

- HTML5
- JavaScript
- CSS
- Browser
- Offline-first

The project must remain runnable locally without requiring an online game server.

Do not migrate the project to Unity, Godot, React Native, or another engine unless the user explicitly requests it.

Do not replace JavaScript with TypeScript unless explicitly requested.

---

# 2. REFERENCE PROJECT

Primary reference:

`https://github.com/nvt25/Online_nro`

This repository is a reference for understanding the target experience.

The agent MUST inspect the reference repository before implementing major gameplay/UI systems.

Important reference areas include, when useful:

- client structure;
- `Client/Source`;
- `Client/Source_Unity`;
- `GameCanvas`;
- `GameScr`;
- `GamePad`;
- `LoginScr`;
- `CreateCharScr`;
- character systems;
- effect systems;
- skill-related systems;
- combat-related systems;
- map/game flow;
- UI presentation;
- state transitions;
- animation/effect behavior.

The reference repository uses a different technology stack, including C# client code.

Therefore:

**DO NOT simply copy the entire C# client into the web project.**

Instead:

1. inspect;
2. understand;
3. map concepts;
4. reimplement the required behavior in HTML/CSS/JavaScript.

---

# 3. REFERENCE AND COPYRIGHT / LICENSE RULE

The reference repository may contain code or assets subject to licenses and rights that must be respected.

The agent MUST inspect the repository's license and relevant notices before directly reusing code or binary assets.

Use this priority:

1. Prefer original implementations for the project.
2. Use the reference project as a behavioral/UI/architecture reference.
3. Directly reuse code or assets only when permitted by the applicable license/rights.
4. When direct reuse is not permitted or unclear, reproduce the required behavior with original HTML/CSS/JavaScript and original or appropriately licensed assets.

Do not silently copy proprietary material.

Do not remove attribution or licensing notices when they are required.

---

# 4. NON-NEGOTIABLE GAME DESIGN RULE

The agent MUST NOT arbitrarily redesign the game.

Do not replace requested systems with simplified alternatives merely because they are easier to program.

Examples of forbidden simplification:

- replacing tournament tiers with only Easy / Normal / Hard;
- replacing the three requested planets with one generic character;
- replacing the requested skill UI with one generic Attack button;
- removing flying/knockback/hit states;
- replacing the game flow with a generic RPG menu;
- inventing an unrelated progression system;
- removing the arena because it is difficult;
- reducing combat to automatic damage exchange.

When the specification is explicit, follow it.

When a detail is missing, first inspect the reference and the current architecture.

Only make a design decision when necessary.

---

# 5. DEVELOPMENT PRINCIPLE

The agent must develop the repository incrementally.

Mandatory loop:

```text
AUDIT
→ PLAN
→ IMPLEMENT
→ TEST
→ INSPECT
→ FIX
→ TEST AGAIN
→ COMMIT
→ PUSH
→ UPDATE PROGRESS
→ NEXT PHASE
```

Never:

```text
GENERATE EVERYTHING
→ HOPE IT WORKS
```

Every meaningful phase must end with a verified repository state.

---

# 6. GITHUB RULES

Use:

`quyenbe0402/game-ngoc-rong-offline`

as the canonical project repository.

All meaningful implementation work must be written into the repository.

The user should not need to copy source code manually from chat.

For every completed phase:

1. create/update source files;
2. test;
3. fix;
4. test again;
5. update progress documentation;
6. commit;
7. push.

Use descriptive commits.

Recommended commit naming:

```text
chore: audit repository and establish status
feat: establish web game foundation
feat: add main menu flow
feat: add character selection
feat: implement player controller
feat: implement character states
feat: add village map
feat: add interaction system
feat: implement combat foundation
feat: implement skill system
feat: add combat effects
feat: implement tournament selection
feat: implement tournament matches
feat: add enemy AI
fix: resolve combat state bug
test: add tournament validation
docs: update development progress
```

Never use meaningless commit messages such as:

```text
update
fix
changes
stuff
final
```

---

# 7. FIRST TASK: COMPLETE REPOSITORY AUDIT

Before implementing gameplay:

1. inspect the entire current repository;
2. identify current technology;
3. identify current entry points;
4. identify existing rendering;
5. identify existing game loop;
6. identify existing input;
7. identify existing entity code;
8. identify existing map code;
9. identify existing UI;
10. identify existing assets;
11. identify current test/build commands;
12. identify build blockers;
13. identify missing systems.

Do NOT delete existing working work.

Create:

`docs/PROJECT_STATUS.md`

Include:

- current project state;
- current architecture;
- implemented systems;
- incomplete systems;
- known bugs;
- current build/test commands;
- recommended next phase.

Create/update:

`docs/DEVELOPMENT_PROGRESS.md`

with a phase-by-phase status table.

Commit the audit.

---

# 8. TARGET GAME FLOW

The complete primary flow must support:

```text
START
 ↓
MAIN / ENTRY UI
 ↓
CHARACTER SELECTION
 ↓
SELECT PLANET / CHARACTER
 ↓
ENTER GAME
 ↓
OUTSIDE / VILLAGE MAP
 ↓
PLAYER MOVEMENT
 ↓
NPC / TRAINING INTERACTION
 ↓
TOURNAMENT ENTRY
 ↓
TOURNAMENT TIER SELECTION
 ↓
MATCH SETUP
 ↓
COMBAT
 ↓
VICTORY / DEFEAT
 ↓
NEXT ROUND / RETURN
```

The exact UI and transition style should be informed by the reference repository.

---

# 9. ENTRY / START INTERFACE

The project must have a real entry experience.

Minimum:

- game title / branding area;
- start/enter-game control;
- character selection access;
- consistent visual hierarchy;
- responsive browser layout;
- no placeholder-only flow.

The UI should feel like a complete game entry screen, not a developer test page.

---

# 10. CHARACTER SELECTION

The user explicitly requires three default planet choices.

Required:

```text
TRÁI ĐẤT
NAMEK
XAYDA
```

The agent must implement real character-selection logic.

Each selection must produce a playable character configuration.

At minimum define configurable differences for:

- starting stats;
- base energy/resource;
- attack/defense balance;
- visual presentation where assets support it;
- skill configuration where appropriate;
- starting position/state.

Do not create three buttons that all produce the exact same hidden state.

Selection must persist into the game session.

The system should be data-driven so more characters/classes can be added later.

---

# 11. PLAYER FOUNDATION

Implement a reusable player entity.

Minimum responsibilities:

- position;
- velocity;
- facing direction;
- movement;
- collision;
- animation state;
- health;
- resource/energy;
- combat state;
- status state;
- death;
- respawn/reset where appropriate.

Separate:

- input;
- movement;
- combat;
- rendering;
- state transitions.

Avoid putting the entire game inside one class or one function.

---

# 12. CHARACTER STATE SYSTEM

The user explicitly wants complete combat/character states, including non-combat and hit reactions.

At minimum support meaningful state transitions for:

```text
IDLE
MOVE
ATTACK
SKILL
HIT
KNOCKBACK
FLY
FALL
LAND
DEAD
```

Where the reference supports additional states, inspect and implement the corresponding behavior.

Important:

The states must be functional, not merely names in an enum.

Examples:

- HIT must interrupt or affect other actions according to the combat rules;
- KNOCKBACK must alter movement;
- FLY must visibly move the character;
- FALL must transition correctly;
- LAND must resolve into an appropriate stable state;
- DEAD must disable invalid combat actions;
- IDLE must represent the non-attacking resting state.

State transitions must be deterministic and testable.

---

# 13. MOVEMENT

Implement responsive 2D movement appropriate to the reference experience.

Minimum:

- left/right movement;
- facing;
- acceleration/deceleration or equivalent responsive handling;
- collision;
- map boundaries;
- grounded state where applicable.

If the reference requires vertical movement/flying behavior, support it through the state/combat systems rather than inventing a separate unrelated physics model.

---

# 14. MAP SYSTEM

Create a reusable map/scene system.

The initial playable map should include:

- spawn point;
- ground;
- boundaries;
- collision;
- camera;
- background;
- interactable objects;
- NPC/training dummy area;
- tournament access.

The map system must be reusable for future maps.

Do not hardcode all map logic into the player controller.

---

# 15. CAMERA

Implement a camera system appropriate for the 2D game.

Requirements:

- follows the player correctly;
- respects map boundaries;
- does not expose invalid world areas;
- remains stable during knockback/flying states;
- supports arena combat.

Test camera behavior at:

- map edges;
- center;
- fast movement;
- combat knockback;
- transitions.

---

# 16. NPC AND INTERACTION

Create a reusable interaction framework.

At minimum:

- interaction range;
- prompt;
- interaction target;
- NPC interaction;
- training dummy interaction;
- tournament entry interaction.

Do not hardcode every interaction directly into the player controller.

The training dummy should be a real gameplay object.

---

# 17. TRAINING DUMMY

The first combat test target is a training dummy.

Must support:

- HP;
- receiving damage;
- hit reaction;
- optional knockback;
- damage display/feedback;
- reset;
- repeatable testing.

This is the first combat validation target.

---

# 18. COMBAT SYSTEM

The combat system is one of the most important systems in the project.

Implement a modular combat pipeline:

```text
INPUT
→ ACTION
→ VALIDATION
→ ATTACK / SKILL STATE
→ HIT DETECTION
→ DAMAGE
→ REACTION
→ KNOCKBACK / FLY
→ RECOVERY
```

Required concepts:

- attack;
- target detection;
- hitbox/hurtbox or equivalent;
- damage;
- cooldown/timing;
- resource cost;
- hit reaction;
- knockback;
- flying;
- landing;
- death;
- invulnerability windows where required.

Do not implement combat as a simple `target.hp -= 10`.

---

# 19. DAMAGE MODEL

Create a centralized damage system.

At minimum account for:

- attacker stats;
- defender stats;
- attack/skill base damage;
- modifiers;
- valid target;
- cooldown/timing;
- defense;
- critical or other mechanics only if supported by the intended design.

Keep damage calculation separate from rendering.

The damage system must be testable independently.

---

# 20. SKILL SYSTEM

The user explicitly requires a real skill system and skill UI.

Skills must be data-driven.

A skill should support, as appropriate:

- id;
- name;
- icon;
- resource cost;
- cooldown;
- base damage;
- range;
- cast/activation timing;
- hit behavior;
- animation/effect;
- target rules;
- state transition.

Do not create a separate hardcoded architecture for every skill.

Start with the minimum meaningful skill set required to demonstrate the system.

---

# 21. SKILL UI

The combat HUD must include a real skill interface.

Minimum conceptual elements:

```text
HP
RESOURCE / KI
SKILL SLOT 1
SKILL SLOT 2
SKILL SLOT 3
SKILL SLOT 4
COOLDOWN
SELECTED / ACTIVE STATE
```

Exact number of slots may adapt to the reference implementation.

Skill UI must be connected to actual gameplay.

The UI must:

- show availability;
- show cooldown;
- show insufficient resource;
- show active/selected state;
- trigger actual skill logic;
- update from the game state.

Do not build decorative buttons that are not wired to the combat system.

---

# 22. PLAYER HUD

During gameplay display the important combat state.

At minimum:

- player HP;
- player resource/KI;
- current skill controls;
- relevant action feedback;
- interaction prompts when appropriate.

During tournament combat also display:

- opponent identity;
- opponent HP;
- match status where appropriate.

The HUD must not own gameplay logic.

---

# 23. EFFECTS / FEEDBACK

Implement reusable combat feedback.

Support, where assets/behavior allow:

- hit flash;
- damage feedback;
- attack effect;
- skill effect;
- movement/flying feedback;
- knockback feedback;
- death feedback;
- UI feedback.

The visual effect system should be separate from core damage logic.

---

# 24. TOURNAMENT SYSTEM

The game must contain a dedicated **Đại Hội Võ Thuật** mode.

This is a central game mode, not a decorative menu.

Flow:

```text
ENTER TOURNAMENT
 ↓
SELECT TOURNAMENT TIER
 ↓
CONFIRM
 ↓
MATCH
 ↓
RESULT
 ↓
NEXT ROUND / NEXT TIER / EXIT
```

---

# 25. TOURNAMENT TIERS

The tournament selection must use tier names based on the intended Ngọc Rồng structure.

Examples explicitly required by the user:

```text
Nhi Đồng 1
...
Siêu Cấp 1
...
```

The exact final tier list must be determined by the reference/project requirements rather than replacing the system with generic:

```text
Easy
Normal
Hard
```

Do not remove tier identity.

If a complete list needs validation, inspect the reference and project sources first.

---

# 26. TOURNAMENT DIFFICULTY

Difficulty must be derived from the selected tournament tier.

Difficulty must affect actual gameplay, such as:

- opponent strength;
- opponent stats;
- AI behavior;
- attack frequency;
- skill usage;
- reaction timing;
- survivability;
- match pressure.

Do not fake difficulty by only changing a displayed label.

Do not use only a generic Easy/Normal/Hard dropdown.

---

# 27. TOURNAMENT OPPONENTS

Opponents must be actual combat entities.

Each opponent should support:

- stats;
- health;
- resource;
- attack set;
- skills where appropriate;
- movement;
- combat AI;
- hit reactions;
- knockback;
- flying;
- death;
- reset.

Use data-driven opponent configuration.

---

# 28. COMBAT AI

Implement a reusable state-based combat AI.

Recommended states:

```text
IDLE
SEARCH
APPROACH
ATTACK
SKILL
RETREAT
HIT
KNOCKBACK
DEAD
```

The AI must respect:

- attack range;
- skill range;
- cooldown;
- map/arena boundaries;
- target validity;
- hit state;
- death state.

The AI must not repeatedly attack from impossible positions.

The AI must recover correctly after knockback/flying.

The AI must not become permanently stuck.

---

# 29. TOURNAMENT MATCH FLOW

Implement a real match state machine.

Minimum:

```text
PREPARE
COUNTDOWN (if appropriate)
FIGHT
VICTORY
DEFEAT
RESET / REMATCH
RETURN
```

Support:

- player victory;
- player defeat;
- opponent death;
- player death;
- restart;
- next round;
- return to tournament selection;
- safe state reset.

All outcomes must be tested.

---

# 30. MAIN GAME MAP / TRAINING AREA

The game should provide the requested outside playable area.

Include:

- player;
- movement;
- NPC;
- training dummy;
- interaction;
- access to tournament.

The outside map exists to provide a proper game entry experience before combat mode.

---

# 31. UI IMPLEMENTATION STRATEGY

The UI should be based on the requested Ngọc Rồng visual/interaction structure.

Use the reference repository to study:

- screen hierarchy;
- menu placement;
- HUD layout;
- character selection;
- skill presentation;
- status presentation;
- interaction presentation;
- transition behavior.

Adapt it for the web.

Do not merely create a modern generic dashboard UI.

---

# 32. ASSET PIPELINE

Organize assets cleanly.

Recommended conceptual structure:

```text
assets/
  characters/
  animations/
  skills/
  effects/
  maps/
  tiles/
  ui/
  icons/
  audio/
```

Adapt to the actual repository.

Use original or appropriately licensed assets.

If temporary placeholders are needed, make them clearly replaceable.

Do not let missing art prevent creation of the underlying gameplay architecture.

---

# 33. WEB ARCHITECTURE

Use a modular web architecture.

Recommended structure:

```text
src/
  core/
  game/
  entities/
  player/
  combat/
  skills/
  ai/
  maps/
  tournament/
  ui/
  input/
  rendering/
  effects/
  audio/
  data/
  persistence/
  utils/
```

This is guidance, not a rigid folder requirement.

The agent must adapt the actual structure to the repository.

Avoid a monolithic `main.js`.

Avoid globally mutable state unless necessary and controlled.

---

# 34. DATA-DRIVEN CONTENT

Prefer data-driven definitions for:

- planets;
- characters;
- stats;
- skills;
- opponents;
- tournament tiers;
- maps;
- balance values.

This allows the game to expand later.

Example conceptual structure:

```js
{
  id: "earth",
  name: "Trái Đất",
  baseStats: {...},
  skills: [...],
  startingMap: "village"
}
```

Do not hardcode every gameplay value inside rendering functions.

---

# 35. OFFLINE REQUIREMENT

The game must work offline after installation/build.

Avoid runtime dependencies on remote services for core gameplay.

Do not require:

- online login;
- remote API;
- game server;
- cloud database;
- external runtime service.

If external resources are used during development, the final game should have a local/offline asset and data path whenever feasible.

---

# 36. SAVE / LOAD

Implement offline persistence where needed.

Potential persistent data:

- selected character/planet;
- progression;
- unlocked tournament tiers;
- settings;
- game configuration.

Handle:

- missing save;
- invalid/corrupted save;
- version migration;
- reset.

Do not serialize transient rendering objects directly.

---

# 37. TESTING REQUIREMENTS

Testing is mandatory.

For every phase:

1. determine the verification method;
2. implement;
3. run the narrowest relevant test;
4. inspect errors;
5. fix;
6. run the test again;
7. run broader validation;
8. commit;
9. push.

If browser automation exists, use it.

If automated browser testing is unavailable, use the strongest available local validation and clearly document limitations.

Never claim a manual test was performed if it was not actually performed.

---

# 38. REQUIRED TEST CATEGORIES

## Startup

- fresh launch;
- reload;
- missing data;
- asset failure handling.

## Character selection

- all 3 planets selectable;
- selection changes actual character configuration;
- entering game works.

## Movement

- movement;
- facing;
- collision;
- boundaries;
- camera.

## Combat

- attack;
- skill;
- cooldown;
- resource cost;
- hit;
- damage;
- knockback;
- flying;
- landing;
- death.

## Training

- dummy receives damage;
- reactions;
- reset.

## Tournament

- open tournament;
- select tier;
- correct opponent;
- match start;
- AI behavior;
- victory;
- defeat;
- next round;
- exit.

## UI

- HUD;
- skill UI;
- status;
- prompts;
- resize;
- no fatal UI errors.

## Persistence

- save;
- load;
- reset;
- corrupt save.

## Browser

Test at minimum in a current Chromium-based browser where tooling permits.

---

# 39. BUILD REQUIREMENTS

The agent must inspect the repository for the actual build system.

Do not invent build commands.

If package scripts exist, use them.

Update:

`BUILD.md`

with:

- prerequisites;
- install;
- development;
- test;
- production build;
- output directory;
- local run instructions.

---

# 40. QUALITY ASSURANCE

Create:

`docs/QA_REPORT.md`

Track:

- test date;
- environment;
- build result;
- major tests;
- failures;
- fixes;
- remaining issues.

Severity:

```text
CRITICAL
HIGH
MEDIUM
LOW
```

Do not declare final completion while CRITICAL or HIGH issues remain unless explicitly documented and accepted.

---

# 41. PROGRESS TRACKING

Create:

`docs/DEVELOPMENT_PROGRESS.md`

Use:

```markdown
# Development Progress

| Phase | Status | Commit | Notes |
|---|---|---|---|
| 01 Repository Audit | COMPLETE | ... | ... |
| 02 Foundation | IN PROGRESS | ... | ... |
| 03 Entry UI | NOT STARTED | | |
...
```

After each phase:

- update the row;
- commit;
- push.

The progress document is the agent's long-term memory for the development sequence.

---

# 42. MASTER PHASE ORDER

Execute in this order.

## Phase 01
Repository audit + architecture/status.

## Phase 02
Web game foundation:
- bootstrap;
- renderer;
- game loop;
- input;
- scene/state system.

## Phase 03
Entry UI / main menu.

## Phase 04
Three-planet character selection:
- Trái Đất;
- Namek;
- Xayda.

## Phase 05
Player entity + movement.

## Phase 06
Character state system:
- idle;
- move;
- attack;
- skill;
- hit;
- knockback;
- fly;
- fall;
- land;
- dead.

## Phase 07
Camera + map system.

## Phase 08
Outside/village map + NPC + training dummy.

## Phase 09
Interaction system.

## Phase 10
Combat foundation.

## Phase 11
Damage/reaction system.

## Phase 12
Skill framework.

## Phase 13
Skill HUD/UI.

## Phase 14
Effects / combat feedback.

## Phase 15
Tournament selection UI.

## Phase 16
Tournament tier data:
- Nhi Đồng;
- subsequent tiers;
- Siêu Cấp;
- subsequent tiers.

Validate exact tier naming/order from available reference information before finalizing data.

## Phase 17
Tournament match flow.

## Phase 18
Opponent entities.

## Phase 19
Combat AI.

## Phase 20
Difficulty scaling by tournament tier.

## Phase 21
Victory/defeat/next round flow.

## Phase 22
Offline save/load.

## Phase 23
UI polish + gameplay feedback.

## Phase 24
Full QA + bug fixing.

## Phase 25
Production build + release documentation.

## Phase 26
Final repository audit.

---

# 43. AUTONOMOUS EXECUTION

After completing a phase, the agent should continue to the next unfinished phase without waiting for a new user message, provided:

- required repository access is available;
- the current phase is actually verified;
- no human-only decision is required.

Stop and ask the user only for genuine blockers such as:

- missing permissions;
- credentials;
- legal/licensing decisions;
- destructive architecture choices;
- unavailable required external resources;
- an ambiguity that cannot be resolved from the specification/reference.

Normal programming errors are not reasons to stop.

Solve them.

---

# 44. REFERENCE-FIRST RULE FOR AMBIGUOUS GAMEPLAY

Whenever the specification does not explicitly define a gameplay/UI behavior:

1. inspect `https://github.com/nvt25/Online_nro`;
2. inspect the relevant source;
3. determine the closest matching behavior;
4. implement an equivalent web architecture;
5. preserve the requested game identity;
6. document any necessary deviation.

Do not replace unknown behavior with an arbitrary modern game design.

---

# 45. CODE QUALITY RULES

Prefer:

- small modules;
- clear names;
- low coupling;
- reusable systems;
- data-driven content;
- deterministic state transitions;
- testable functions;
- explicit dependencies.

Avoid:

- giant files;
- duplicate logic;
- hidden global state;
- arbitrary magic numbers;
- fake placeholder completion;
- unnecessary frameworks;
- unnecessary dependencies.

---

# 46. PERFORMANCE

First prioritize correctness and stability.

After the game is functional, inspect:

- frame rate;
- object creation;
- rendering;
- event listeners;
- DOM churn;
- memory growth;
- asset size;
- animation loops.

Optimize based on evidence.

Do not prematurely complicate architecture.

---

# 47. SECURITY

Never commit:

- API keys;
- passwords;
- tokens;
- private credentials;
- `.env` secrets containing real values.

Before major commits, inspect for accidental secret leakage.

---

# 48. DOCUMENTATION

Maintain:

```text
README.md
BUILD.md
docs/PROJECT_STATUS.md
docs/DEVELOPMENT_PROGRESS.md
docs/QA_REPORT.md
docs/FINAL_STATUS.md
```

Documentation must describe the actual state.

Do not write fictional completion status.

---

# 49. DEFINITION OF DONE

A phase is DONE only when:

- implementation exists in the repository;
- integration is complete;
- relevant tests were executed;
- known failures were fixed or documented;
- project remains buildable;
- progress is updated;
- changes are committed;
- changes are pushed to GitHub.

A feature is NOT complete merely because:

- code was generated;
- files were created;
- UI buttons appear;
- a screenshot looks correct;
- the agent says "done".

---

# 50. FINAL PRODUCT REQUIREMENTS

The finished project must provide at minimum:

## Entry
- complete game entry interface.

## Character
- 3 default planet choices:
  - Trái Đất
  - Namek
  - Xayda

## World
- playable outside/village map;
- movement;
- NPC;
- training dummy;
- tournament access.

## Combat
- normal attacks;
- skills;
- HP;
- KI/resource;
- attack states;
- hit state;
- knockback;
- flying;
- falling;
- landing;
- death.

## UI
- game HUD;
- skill UI;
- status UI;
- interaction UI;
- match UI.

## Tournament
- Đại Hội Võ Thuật;
- tier selection;
- Nhi Đồng;
- higher tiers;
- Siêu Cấp;
- higher tiers;
- difficulty based on tournament tier;
- opponents;
- AI;
- victory/defeat;
- progression.

## Technical
- HTML5;
- CSS;
- JavaScript;
- offline-first;
- maintainable architecture;
- reproducible build.

---

# 51. FINAL AUTONOMOUS COMMAND

The following is the agent's operational instruction:

```text
Read this entire document.

Read the current GitHub repository.

Read the reference repository where relevant.

Do not redesign the requested game.

Do not skip phases.

Do not simplify required systems.

Do not claim untested work is complete.

Start with the repository audit.

Then execute phases sequentially.

For every phase:
IMPLEMENT → TEST → FIX → TEST AGAIN → COMMIT → PUSH → UPDATE PROGRESS.

Use the GitHub repository as the source of truth.

Keep moving forward until the project reaches the final playable build,
unless a genuine human decision or unavailable permission blocks progress.

Begin now.
```

---

# 52. AGENT RESPONSE FORMAT

After each completed phase, report only:

```text
Phase:
Status:

Implemented:
- ...

Tests:
- ...

Fixes:
- ...

Commit:
...

GitHub:
PUSHED / BLOCKED

Next phase:
...
```

Keep chat concise.

The repository and progress documents contain the detailed work history.

---

# 53. END STATE

The final result should be a playable offline HTML5/JavaScript Ngọc Rồng-style
Đại Hội Võ Thuật game that faithfully follows the requested structure and reference
behavior as far as technically and legally appropriate, while remaining original
in implementation and maintainable for future development.

The development process itself must be continuous, test-driven, GitHub-backed,
phase-based, and recoverable by another AI coding agent.
