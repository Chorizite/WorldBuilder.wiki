# AC WorldBuilder - MVP Specification
---

## 1. Project Overview

### 1.1 Purpose
WorldBuilder is a cross-platform, standalone desktop application designed to support the creation and editing of outdoor world environments for Asheron's Call emulator servers. The tool facilitates terrain painting, height modification, scenery type assignment, and static object placement within .dat files, providing visual feedback through 2D and 3D views.

### 1.2 MVP Scope

#### Features
- **Data Integration & Project Management**
  - Read, modify, and write Asheron's Call .dat files (EoR-compatible)
  - Support generating incremented .dat versions with base-reference tracking
  - Save/load entire project state, including landscape layers, object placements, and metadata

- **Landscape Editing**
  - Terrain texture painting via brush tool, fill tool, and texture palette
  - Road painting with single-vertex and line drawing modes
  - Height manipulation with automatic height table constraint enforcement
  - Scenery type assignment per vertex (implementation details pending investigation)
  - Static object placement with transform controls

- **Visualization**
  - Real-time 2D and 3D rendering of project state
  - Multiple camera modes (2D top-down, 3D freecam)
  - Toggleable overlays (grid, objects, scenery, unwalkable slopes)

- **UI/UX**
  - Layer-based organization with visibility and export controls
  - Linear undo/redo history system
  - Brush-based editing tools with configurable parameters
  - Properties panel for static object manipulation

---

## 2. Core Systems Architecture

### 2.1 Data Management

#### 2.1.1 .dat File Support
- Read and parse Asheron's Call .dat files (EoR-compatible format)
- Modify terrain data (textures, heights, scenery types)
- Modify static object spawn data
- Write modified data back to .dat files

#### 2.1.2 Iteration Management
- Optionally generate incremented .dat iterations during export.
- Track base reference for each iteration
- Maintain iteration metadata in project files

#### 2.1.3 Project Files
- Save/load complete project state
- Project Database:
  - layer structure and data
    - Sparse textures / heights / scenery per vertice.
    - Static object placements
- User Settings:
  - Store camera position and view settings
  - Store UI state (panel visibility, tool settings)

### 2.2 Rendering Engine
- Real-time terrain mesh with texture blending
- Static object rendering with selection highlighting
- Overlay rendering (grid, objects, slope indicators)
- Brush preview visualization

#### 2.2.1 2D View
- Orthographic top-down view of entire landscape

#### 2.2.2 3D View
- Perspective rendering with freecam controls

### 2.3 Layer System

#### 2.3.1 Data Model
Each layer is a **sparse set of vertices** with the following properties:
- **Terrain Texture** (nullable)
- **Height** (nullable)
- **Scenery Type** (nullable)

Additionally, each layer contains a **list of static object spawns**.

#### 2.3.2 Compositing Rules
- Layers composite **top-to-bottom**
- For each vertex property, the first **non-null** value encountered (from top layer down) is used
- The **Base Layer** always contains complete data (no null values) and serves as the final fallback
- Static objects are aggregated from all visible layers, they do not override lower layer values

**Example:**
```
Layer 1:      Vertex (100,100) = {texture: null, height: 55, scenery: null}
Base Layer:   Vertex (100,100) = {texture: grass, height: 50, scenery: desert}
Final Result: Vertex (100,100) = {texture: grass, height: 55, scenery: desert}
```

#### 2.3.3 Base Layer
- Automatically created with every new project
- Contains the original/default landscape data
- Always positioned at the bottom of the layer stack
- **Cannot** be deleted or renamed
- **Cannot** be reordered above other layers
- **Cannot** be moved into a group
- **Cannot**  be toggled for Visual and export visibility.
- **Can** be modified (texture, height, scenery data, new static spawns)

#### 2.3.4 Layer Operations
- **Create:** New layers are inserted above the currently selected layer
- **Delete:** Deletes layer and all its data (prompts for confirmation)
- **Rename:** Inline renaming via double-click or context menu
- **Reorder:** Drag-and-drop reordering (except Base Layer)
- **Grouping:** Layers can be organized into nested folder groups
- **Visibility Toggle:** Show/hide layer content in viewport
- **Export Toggle:** Include/exclude layer content from .dat export

#### 2.3.5 Groups
- Groups are folder-like containers for organizing layers
- Groups can be nested to arbitrary depth
- Groups can be collapsed/expanded in the UI
- Deleting a group deletes all nested layers and subgroups (prompts for confirmation)
- Groups support visibility and export toggles that cascade to children

#### 2.3.6 Persistence
All layer data (structure, names, order, nesting, visibility states) is stored in the project database.

### 2.4 History System

#### 2.4.1 Overview
The History system provides linear undo/redo functionality for all editing operations.

#### 2.4.2 History Entry Creation
- One history entry is created per **discrete user action**
- Examples of discrete actions:
  - Complete brush stroke (mouse down → drag → mouse up)
  - Complete road line drawing (start point → end point)
  - Single vertex road placement
  - Texture fill operation
  - Creating a new static object
  - Moving/rotating a static object
  - Creating/deleting/renaming a layer

#### 2.4.3 Storage and Retention
- Each module retains up to **50 history entries**
- When the limit is reached, the oldest entries are discarded (FIFO behavior)
- History is stored **in-memory only** and cleared when the project closes
- The first entry of every session is labeled **"Original Document (Opened)"**, which allows for restoring to the original state when the document was opened.

#### 2.4.4 Navigation
- Selecting a history entry reverts the editor to that state (non-destructive)
- Forward entries (created after the selected one) are **dimmed** to indicate they will be overwritten by new actions
- Keyboard shortcuts: Ctrl+Z (undo), Ctrl+Y or Ctrl+Shift+Z (redo)

#### 2.4.5 Editing from an Older State
- Making a modification while an earlier history entry is selected **deletes all forward history entries**
- A new history sequence begins from the selected state

#### 2.4.6 UI Elements
- Unified chronological list of history entries
- Currently active entry is highlighted
- Forward entries are visually dimmed

---

## 3. Landscape Editor Module

### 3.1 Core Data Model

#### 3.1.1 Landscape Vertex
Each vertex in the landscape grid contains:
- **Texture ID:** References a terrain texture from the valid texture list
- **Height Value:** Must be a valid entry from the AC height table
- **Scenery Type:** Defines which scenery spawning algorithm to use (details TBD)

**Important Constraints:**
- Vertex positions are **fixed** and cannot be modified
- Triangle orientation is determined by a **hardcoded algorithm** and cannot be changed
- Texture blending between adjacent vertices is **automatic**

#### 3.1.2 Static Object Spawn
Each static object spawn contains:
- **Object ID:** References a .dat setup / gfxobj id
- **Position:** 3D coordinates (X, Y, Z), landcell
- **Rotation:** quaternion
- **Layer Assignment:** Which layer the object belongs to

**Note:** Static objects do **not** have scale values in AC.

#### 3.1.3 Scenery Spawning
- Scenery is **auto-generated** based on per-vertex scenery type
- An algorithm spawns scenery objects around vertices with defined scenery types
- **Investigation needed:** relationship to terrain textures, scenery type definitions
- **TODO:** Full specification pending research

### 3.2 Brush System

#### 3.2.1 Brush Shape
- All brushes are currently **circular**
- Brush radius is measured in **game units**
- Brush selection algorithm:
  1. Find the closest vertex under the mouse cursor
  2. Draw a circle of radius R centered on that vertex
  3. Select all vertices whose positions fall within the circle

#### 3.2.2 Brush Parameters
- **Radius:** Size of the brush in game units (adjustable via UI slider/input)
- **Strength/Falloff:** Applicable to height manipulation only
  - Controls the intensity of height changes from center to edge of brush

#### 3.2.3 Brush Modes by Tool
- **Texture Painting:** Replace/paint only (no blending at brush level; blending is automatic between vertices)
- **Height Manipulation:**
  - Raise: Increase height with falloff
  - Lower: Decrease height with falloff
  - Smooth: Blend heights between selected vertices (nice-to-have)
  - Flatten: Set all vertices in brush to same height (optional)

#### 3.2.4 Brush Preview
- Visual circle overlay in 2D and 3D views showing brush radius
- Highlighted vertices within brush selection
- Real-time update as mouse moves

### 3.3 Terrain Texture Painting

#### 3.3.1 Texture Palette
- **Source:** Predefined list of valid terrain textures
- **Display:** Thumbnail previews with texture names
- **Selection:** Click to select texture for painting
- **TODO:** This may include scenery type based on findings

#### 3.3.2 Painting Tool

##### Paint Mode
- **Mode:** Replace only (no blending modes)
- **Brush:** Uses circular brush system (see 3.2)
- **Application:** Each vertex in brush area is set to the selected texture
- **Preview:** Brush overlay shows affected vertices

##### Fill Mode
- **Activation:** Button or hotkey to switch to fill mode
- **Behavior:** Bucket fill algorithm
  1. User clicks on a vertex with texture A
  2. All contiguous vertices with texture A are selected
  3. All selected vertices are replaced with the currently selected texture from the palette
- **Contiguous Definition:** Vertices are considered contiguous if they share an edge (4-way connectivity)
- **Boundary:** Fill stops at vertices with different textures or layer boundaries
- **Preview:** Highlight all vertices that will be affected before applying
- **History:** Fill operation creates a single history entry

#### 3.3.3 Visual Feedback
- Selected texture highlighted in palette
- Brush cursor shows current radius (paint mode)
- Fill preview highlights affected vertices (fill mode)
- Immediate texture update in 2D/3D views

#### 3.3.4 Layer Integration
- Texture changes are applied to the currently active layer
- If a vertex already has a texture on the current layer, it is overwritten
- If a vertex has no texture on the current layer, the new texture is added (sparse storage)

### 3.4 Road Tool

#### 3.4.1 Overview
The Road Tool is a specialized texture painting tool designed for creating linear paths and roads. It operates independently from the standard texture painting brush and has two distinct modes: single-vertex painting and line drawing.

#### 3.4.2 Road Texture Selection
- **Road Texture Palette:** A separate palette containing road/path textures
- **Selection:** Click to select a road texture before painting
- Road textures are a subset of the overall terrain texture list, identified by their category or ID range

#### 3.4.3 Single-Vertex Mode
- **Activation:** Default mode when road tool is selected
- **Behavior:**
  1. User clicks on a vertex in the viewport
  2. That single vertex is immediately set to the selected road texture
  3. No brush radius or falloff applied
- **Use Case:** Precise single-vertex placement, touch-ups, endpoints
- **Preview:** Hover highlights the vertex under the cursor
- **History:** Each click creates a separate history entry

#### 3.4.4 Line Drawing Mode
- **Activation:** Button or modifier key (e.g., Shift) to enable line mode
- **Behavior:**
  1. User clicks to set starting vertex (Point A)
  2. User moves mouse to destination; a preview line is drawn showing the path
  3. User clicks again to set ending vertex (Point B)
  4. All vertices along the line from A to B are set to the selected road texture
- **Line Algorithm:** Bresenham's line algorithm or similar to determine which vertices fall on the line
- **Width:** Line is always 1 vertex wide (no radius control for MVP)
- **Preview:** Real-time line preview with highlighted vertices before committing
- **History:** Entire line operation creates a single history entry

#### 3.4.5 Intersection Handling
- Roads can intersect with existing roads or terrain textures
- Line drawing overwrites existing textures along the path
- No special blending or corner handling for MVP

#### 3.4.6 Layer Integration
- Road painting applies to the currently active layer
- Follows same sparse storage rules as standard texture painting

#### 3.4.7 UI Controls
- **Mode Toggle:** Button to switch between single-vertex and line modes
- **Road Texture Palette:** Separate panel or section showing road-specific textures
- **Cursor Feedback:**
  - Single-vertex mode: Crosshair or point cursor
  - Line mode: Crosshair with "start point" indicator after first click

### 3.5 Height Manipulation

#### 3.5.1 Height Table Constraints
- All height values must be valid entries from the AC height table
- The UI automatically snaps height adjustments to the nearest valid entry
- Users cannot set heights above the maximum or below the minimum table values
- **UI Consideration:** Display valid height values or provide visual feedback for constraints (TBD)

#### 3.5.2 Height Editing Tools

##### Raise Tool
- Increases height of vertices within brush radius
- Respects strength/falloff parameter (vertices at brush edge receive less adjustment)
- Automatically snaps to valid height table entries
- Stops at maximum height limit

##### Lower Tool
- Decreases height of vertices within brush radius
- Respects strength/falloff parameter
- Automatically snaps to valid height table entries
- Stops at minimum height limit

##### Smooth Tool
- Blends/interpolates heights between selected vertices
- Useful for softening sharp transitions
- Respects height table constraints (snaps interpolated values to valid entries)

#### 3.5.3 Slope Validation and Visualization
- **Walkable Slope:** Slopes below a certain angle threshold are walkable
- **Unwalkable Slope:** Slopes above the threshold are not walkable by characters
- **UI Toggle:** "Highlight Unwalkable Slopes"
  - When enabled, unwalkable slopes are rendered with a red shading in both 2D and 3D views

**Note:** All slopes are technically valid; this is purely for user feedback.

#### 3.5.4 Static Object Height Auto-Adjustment
When terrain height is modified beneath a static object:
- The object's Z position is automatically adjusted to maintain its **current offset from the terrain**
- Example: If an object is 5 units above the terrain, and the terrain is raised by 3 units, the object is raised by 3 units

#### 3.5.5 Building Placement Validation
- Buildings must be **entirely contained within a flat cell** (zero slope)
- **Research Note:** Test client compatibility with buildings on slopes or overlapping multiple cells
- **Validation:** No automatic validation; user is responsible for valid placement. This may come later.

#### 3.5.6 Layer Integration
- Height changes are applied to the currently active layer (sparse storage)
- Compositing rules apply (see 2.3.2)

### 3.6 Scenery Type Assignment

**Status:** Placeholder — Full specification pending investigation

#### 3.6.1 Overview
- Each vertex has an associated **Scenery Type**
- Scenery Type determines which scenery spawning algorithm is applied
- Scenery objects are **auto-generated** around vertices based on their type

#### 3.6.2 Research Needed
- How scenery types are defined (IDs, names, categories?)
- Relationship between scenery types and terrain textures
- Whether scenery types are painted separately or combined with texture painting

#### 3.6.3 Potential UI Approach
- Combine scenery type selection with texture painting
- "Texture + Scenery Combo" palette
- Single brush stroke applies both texture and scenery type to vertex

**Note:** This section will be expanded once research is complete.

### 3.7 Static Object Manipulation

#### 3.7.1 Static Object Browser

##### Object List
- **Source:** List of all available static objects?
- **Display:** Thumbnail preview and Object ID?
- **No Names:** Objects are identified by ID only currently
- **Search:** Search/filter by Object ID

##### Thumbnail Cache System
- Generate and cache thumbnail previews for each object
- Lazy loading: Generate thumbnails on-demand as user scrolls
- Cache persists across sessions to improve performance

#### 3.7.2 Object Placement

##### Placement Mode
- **Activation:** Select an object from the browser, then click in the viewport to place
- **Snap to Terrain:** Newly placed objects automatically snap to terrain height (Z position)
- **Layer Assignment:** Objects are placed on the currently active layer

##### Initial State
- Position: Mouse click location (X, Y) + terrain height (Z)
- Rotation: Default (0, 0, 0) or user-defined default
- No scale (scale not supported in AC)

#### 3.7.3 Object Selection
- **Click to Select:** Click on an object in the 3D view to select it
- **Visual Feedback:** Selected objects are highlighted with **edge highlighting** (outline shader or wireframe)
- **Single Selection:** Only one object can be selected at a time (multi-selection deferred)

#### 3.7.4 Transform Controls

##### OpenGL Gizmo
- Implement a custom OpenGL-based transform gizmo (similar to ImGuizmo)
- **Modes:**
  - Move (translate along X, Y, Z axes)
  - Rotate (rotate around X, Y, Z axes independently)
- **Interaction:** Click and drag gizmo handles to transform the selected object
- **Visual Feedback:** Gizmo axes color-coded (X=red, Y=green, Z=blue)

##### Properties Panel
When an object is selected, display a properties panel with:
- **Object ID:** Read-only display of the object's .dat ID
- **Position:** Editable X, Y, Z coordinates (numeric input)
- **Rotation:** Editable rotation values per axis (numeric input)
  - Support free rotation (no snap increments for MVP)

#### 3.7.5 Terrain Interaction
- **Z-Snap Toggle:** Button or shortcut to snap selected object's Z position to terrain height
- **Height Auto-Adjustment:** When terrain height changes beneath an object, maintain the object's **offset from terrain** (see 3.5.4)

#### 3.7.6 Object Deletion
- Delete selected object via Delete key or context menu
- Prompts for confirmation
- Adds deletion to history

#### 3.7.7 Copy/Paste
- **Copy/Paste Static Objects:** Supported
- **Paste Location:** Under mouse cursor
- **Deferred:** Copy/paste for textures, heights, or scenery

#### 3.7.8 Layer Integration
- Objects belong to a specific layer
- Layer visibility toggle affects object rendering
- Layer export toggle affects whether object is included in .dat export
- Moving an object between layers (TBD: properties panel dropdown?)

---

## 4. UI/UX Design

### 4.1 Main Window Layout

#### 4.1.1 Layout Structure
```
┌─────────────────────────────────────────────────────────┐
│ Menu Bar                                                │
├──────────────┬──────────────────────────┬───────────────┤
│              │                          │               │
│  Tool Panel  │    Viewport (2D/3D)      │ History Panel │
│  - Brush     │                          │               │
│  - Textures  │                          ├───────────────┤ 
│  - Road      │                          │               │
│  - Objects   │                          │               │
│              │                          │ Layers Panel  │
├──────────────┤                          │               |
│  Properties  |                          |               |
|    Panel     │                          │               │
├──────────────┴──────────────────────────┴───────────────┤
│ Status Bar / Logs?                                      │
└─────────────────────────────────────────────────────────┘
```

#### 4.1.2 Panel Docking
- All panels (Tool, Layers, Properties, History) can be docked or floated?
- User can customize layout and save preferences?
- Default layout as shown above
- TODO

### 4.2 Camera & View Controls

#### 4.2.1 View Modes
- **2D Top-Down:** Orthographic view from above
- **3D Freecam:** Perspective view with free camera movement
- **Toggle:** Button / hotkey to switch between modes

#### 4.2.2 2D Navigation
- **Pan:** Right-mouse drag or arrow keys
- **Zoom:** Mouse wheel or +/- keys
- **Reset:** Button to reset camera to default position/zoom

#### 4.2.3 3D Navigation (Freecam)
- **Rotate / Pan:** Right-mouse drag
- **Move Forward/Back:** W/S keys or mouse wheel
- **Strafe Left/Right:** A/D keys
- **Move Up/Down:** Q/E keys
- **Speed Adjustment:** Modifier key (e.g., Shift for faster movement)

#### 4.2.4 Overlay Toggles
Located in toolbar or view settings menu:
- **Grid:** Show landcell and landblock edge lines (rendered in shader)
- **Static Objects:** Toggle visibility of all static objects
- **Scenery:** Toggle visibility of auto-generated scenery
- **Unwalkable Slopes:** Highlight slopes above walkable threshold in red

**Note:** These toggles affect viewport rendering only, not layer visibility or export settings.

### 4.3 Tool Panels

#### 4.3.1 Brush Settings Panel
Displayed when a brush-based tool is active:
- **Radius Slider:** Adjust brush size in game units
- **Strength/Falloff Slider:** For height tools only
- **Tool Mode Buttons:**
  - Texture: Paint / Fill
  - Road: Paint / Line
  - Height: Raise / Lower / Smooth

#### 4.3.2 Texture Browser Panel
- **Thumbnail Grid:** Display all valid terrain textures with previews
- **Selected Texture:** Highlighted with border or background color

#### 4.3.3 Road Tool Panel
- **Road Texture Browser:** Thumbnail grid showing road/path textures
- **Mode Toggle Buttons:**
  - Single Vertex (default)
  - Line Drawing
- **Selected Road Texture:** Highlighted in the palette
- **Active Mode Indicator:** Visual indicator showing which mode is active

#### 4.3.4 Static Object Browser Panel
- **Thumbnail List:** Scrollable list of all static objects
- **Object ID Display:** Show ID next to each thumbnail
- **Search:** Filter by Object ID
- **Lazy Loading:** Generate thumbnails on-demand
- **Selected Object:** Highlighted for placement

### 4.4 Layers Panel

#### 4.4.1 Panel Layout
Hierarchical list displaying:
- Groups (collapsible folders)
- Layers (indented under groups)
- Base Layer (always at bottom, visually distinct)

#### 4.4.2 Layer/Group Entry Display
Each entry shows:
- **Icon:** Folder icon for groups, layer icon for layers
- **Name:** Editable via double-click
- **Visibility Toggle:** Eye icon (click to show/hide)
- **Export Toggle:** Export icon (click to include/exclude from export)

#### 4.4.3 Base Layer
- Displayed at the bottom with special styling (e.g., lock icon, different background color)
- Visibility and export toggles are not visible
- Cannot be renamed, deleted, or moved

#### 4.4.4 Toolbar Buttons
| Icon | Function | Behavior |
|------|----------|----------|
| ➕ | New Layer | Adds a new layer above the currently selected one |
| 📁 | New Group | Creates a new group at the current level |
| 🗑️ | Delete Selected | Deletes selected layer or group (prompts for confirmation) |

#### 4.4.5 Context Menu (Right-Click)
- Rename
- Delete
- Create Group

#### 4.4.6 Drag-and-Drop
- Layers and groups can be reordered via drag-and-drop
- Visual indicators show valid drop targets
- Invalid drops (e.g., moving Base Layer) are blocked
- Layers can be dragged into/out of groups

### 4.5 History Panel

#### 4.5.1 Panel Layout
Chronological list of history entries, most recent at bottom:
- Entry name (e.g., "Paint Texture: Grass", "Fill Texture: Dirt", "Road Line", "Raise Height", "Move Object #12345")
- Currently active entry is highlighted
- Forward entries (after selected entry) are dimmed

#### 4.5.2 Toolbar Buttons
| Icon | Function | Behavior |
|------|----------|----------|
| ⟲ | Undo | Move to previous history entry (Ctrl+Z) |
| ⟳ | Redo | Move to next history entry (Ctrl+Y) |

#### 4.5.3 Interaction
- Click an entry to revert to that state

### 4.6 Properties Panel

#### 4.6.1 Display Conditions
- **Hidden:** When no static object is selected
- **Visible:** When a static object is selected

#### 4.6.2 Content
Displays editable properties for the selected static object:
- **Object ID:** Read-only display (e.g., "ID: 0x12345678")
- **Position:**
  - X: Numeric input (float)
  - Y: Numeric input (float)
  - Z: Numeric input (float)
  - Landcell (hex)
  - Button: "Snap to Terrain" (sets Z to terrain height at X, Y)
- **Rotation:**
  - Rotation X: Numeric input (degrees or radians, TBD)
  - Rotation Y: Numeric input
  - Rotation Z: Numeric input
  - Format: Euler angles
- **Layer Assignment:** Dropdown to select which layer the object belongs to

#### 4.6.3 Interaction
- Changes in numeric inputs are applied on Enter/focus loss
- "Snap to Terrain" button immediately updates Z position
- All property changes are added to history

---

## 5. Data Import/Export

### 5.1 .dat Import
- Read existing .dat files to populate the Base Layer
- Parse terrain data (textures, heights, scenery types)
- Parse static object spawn data
- Load into project database with proper layer structure

### 5.2 .dat Export

#### 5.2.1 Export Process
1. Composite all layers (top-to-bottom) to produce final vertex data
2. Respect layer export toggles (skip layers with `exportEnabled: false`)
3. Collect all static object spawns from exported layers
5. Write data to .dat file in EoR format

#### 5.2.2 Iteration Naming
- Iteration number stored in project metadata

#### 5.2.3 Error Handling
- **MVP:** Best-effort export; no comprehensive validation
- **Warnings:** Display log messages for potential issues (e.g., objects outside landblock bounds)
- **Post-MVP:** Add validation step with errors/warnings before export

---

## 6. Development Milestones

| Milestone | Description | Key Deliverables |
|-----------|-------------|------------------|
| **M1** – Initialization | Base .dat read/write system, project format, iteration output | .dat parser, project file I/O, basic UI shell |
| **M2** – State & Export Integration | Project save/load, .dat export with iteration support | Full project persistence, export functionality |
| **M3** – 3D Freecam Integration | Real-time 3D preview with camera controls | 3D viewport, freecam navigation, overlay toggles |
| **M4** – Terrain Texture Editing | 2D/3D canvas with paintbrush, texture palette, fill tool, road tool, layer system | Texture painting tool, fill mode, road tool with single-vertex and line modes, texture browser, layer panel |
| **M5** – Static Object Placement | Place/edit .dat objects with transform gizmo, properties panel | Object browser, OpenGL gizmo, properties panel, copy/paste |
| **M6** – Height Editing Tools | Vertex height manipulation with slope highlighting, auto-adjustment | Height raise/lower/smooth tools, slope visualization, object height sync |
---

## 7. Research & Investigation Needed

The following areas require further research before full specification:

1. **Scenery Spawning Algorithm**
   - How scenery types are defined and mapped to vertices
   - Relationship between scenery types and terrain textures
   - Spawning parameters (density, object selection, randomization)
   - Whether scenery type assignment should be combined with texture painting UI

2. **Building Placement Validation**
   - Client compatibility with buildings on sloped terrain
   - Client behavior when buildings overlap multiple cells
   - Exact definition of "flat cell" tolerance

4. **OpenGL Gizmo Implementation**
   - Best practices for custom gizmo rendering in OpenGL
   - Input handling for gizmo interaction
   - Visual design (axis colors, handle shapes, screen-space vs. world-space sizing)

---

## 8. Success Criteria

The MVP is considered successful if it enables users to:

1. **Load and save projects** with full state persistence
2. **Export modified .dat files** with incremented iterations
3. **Paint terrain textures** using brush tool, fill tool, and road tool with visual feedback
4. **Create roads** using single-vertex placement and line drawing modes
5. **Modify terrain heights** with automatic constraint enforcement and slope visualization
6. **Place and transform static objects** with an intuitive gizmo and properties panel
7. **Organize content using layers** with visibility and export controls
8. **Undo/redo edits** with a 50-entry history
9. **Navigate the scene** in both 2D and 3D views with smooth camera controls
10. **Preview changes in real-time** in both 2D and 3D viewports

---

## Appendix A: Glossary

| Term | Definition |
|------|------------|
| **Vertex** | A point in the landscape grid with texture, height, and scenery type data |
| **Layer** | A sparse set of vertices with optional texture, height, and scenery data, plus a list of static objects |
| **Base Layer** | The initial, non-deletable layer containing complete landscape data |
| **Group** | A folder-like container for organizing layers in the layer panel |
| **History Entry** | A recorded state in the undo/redo system representing a single user action |
| **Brush** | A circular selection tool for applying textures or height changes to multiple vertices |
| **Fill Tool** | A bucket fill tool that replaces all contiguous vertices of the same texture with a new texture |
| **Road Tool** | A specialized texture painting tool for creating linear paths with single-vertex or line drawing modes |
| **Static Object** | A manually placed .dat object (building, structure, etc.) with position and rotation |
| **Scenery** | Auto-generated decorative objects spawned by an algorithm based on per-vertex scenery type |
| **Height Table** | A predefined list of valid height values for AC terrain (defined in the region file in the dats) |
| **Landcell** | A subdivision of the landscape grid  |
| **Landblock** | A larger subdivision of the landscape containing multiple landcells |
| **Iteration** | An incremented version of a .dat file |
| **Sparse Storage** | A data structure that only stores modified values; unmodified values are null |
| **Compositing** | The process of combining multiple layers to produce final rendered or exported data |

---