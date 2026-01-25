AC WorldBuilder Design Doc

**Repo:** <https://github.com/Chorizite/WorldBuilder>


## 1. Project Overview

WorldBuilder is a cross-platform, standalone desktop application designed to support the creation and editing of outdoor world environments for Asheron’s Call emulator servers. The tool facilitates terrain painting, height modification, and static object placement within .dat files and provides visual feedback through 2D and 3D views.


## 2. MVP Scope

### 2.1 In-Scope Features

#### 2.1.1 Data Integration & Project Management

- **Dat File Support:** Read, modify, and write Asheron’s Call .dat files (EoR-compatible).

- **Iteration Management:** Support generating incremented .dat versions with base-reference tracking.

- **Project Files:** Save/load entire project state, including landscape layers, object placements, and metadata.

- **State Snapshotting:** Create undo/redo checkpoints during editing sessions.


#### 2.1.2 Overworld Landscape Editor

- **2D/Isometric Canvas View**

  - Tile-based rendering of terrain.

  - Terrain texture painting via brush tool and texture palette.

  - Optional overlay layers: grid, object positions, height indicators.

- **Height Editing**

  - Per-vertex editing using only valid AC height table entries.

  - Tools for adjusting single or grouped vertices.

  - Walkable slope enforcement toggle (auto-adjusts surrounding vertices).

- **Static Object Placement**

  - Placement of non-scenery .dat static objects (e.g. buildings).

  - Snap objects to terrain height.

  - Tools for position, rotation, alignment.

  - Layer-based object visibility management.


#### 2.1.3 3D Visualization

- **Freecam World View**

  - Real-time 3D rendering of project state.

  - Camera modes: freecam, top-down, isometric.

  - Real-time terrain and object preview.


### 2.2 Out of Scope for MVP

The following features are not included in the MVP:

- Dungeon Editing

  - Dungeon cell layout tools

  - Interior connections or portal linkage

- Procedural Content

  - Scenery generation

  - Encounter zones or generators

- Advanced Asset Handling

  - Prefab systems

  - AI-assisted tagging or search

- Content Distribution Tools

  - Launchers, patchers, .dat deployment

  - Server-side live editing integration

- Collaborative Features

  - Multi-user editing

  - Network session sync


## 3. Development Milestones

|                                     |                                                                |
| ----------------------------------- | -------------------------------------------------------------- |
| Milestone                           | Description                                                    |
| **M1** – Initialization             | Base .dat read/write system, project format, iteration output. |
| **M2** – State & Export Integration | Project save/load, snapshot system, .dat export validation.    |
| **M3** – Terrain Texture Editing    | 2D canvas with paintbrush and tile-layer tools.                |
| **M4** – 3D Freecam Integration     | Real-time 3D preview of edited environment.                    |
| **M5** –  Height Editing Tools      | Vertex manipulation with slope constraint toggle.              |
| **M6** – Static Object Placement    | Place/edit .dat objects with snapping and transform UI.        |


## 4. Technical Constraints

- All terrain heights must conform to the AC height table.

- Object placement must exclude procedurally generated scenery.

- .dat export must follow EoR specification.

- Initial build targets desktop; web support is deferred.


## 5. Risks and Considerations

|                                        |                                                                  |
| -------------------------------------- | ---------------------------------------------------------------- |
| Risk                                   | Mitigation Strategy                                              |
| Complexity of .dat iteration handling  | Establish robust diffing and snapshot logic early                |
| UI complexity for terrain/height tools | Begin with simplified controls and expand based on test feedback |
| Confusion regarding dungeon support    | Clearly document dungeon exclusion in all user-facing materials  |
| Lack of deployment pathway             | Focus MVP on creation/editing; defer deployment tooling          |


## 6. Deliverables

- Cross-platform executable of WorldBuilder MVP.

- Example .dat output with terrain and object edits.

- Project file format supporting save/load and version control.

- User documentation for editor functionality and data export.
