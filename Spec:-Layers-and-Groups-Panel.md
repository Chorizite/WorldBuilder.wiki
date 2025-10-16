# Layers and Groups Panel Specification  
**Version: 1.0 — October 2025**

---

## 1. Overview  
This specification defines the behavior and design of the **Layers and Groups Panel** for the Asheron’s Call WorldBuilder desktop application. The panel allows users to:

- Organize map data into user-defined layers  
- Group layers into nested hierarchies of folders (Groups)  
- Control rendering order via layer and group reordering  
- Manage layer structure for modular editing and visibility

All map content types (terrain textures, scenery, buildings, static objects, etc.) can coexist on a single layer. The layering system does **not** treat content types as separate sublayers or children.

---

## 2. Scope  
The **Layers and Groups Panel** is available **only within the Landscape Editor module** of the WorldBuilder application. It is not accessible or functional outside of this context.

The panel provides tools for organizing and rendering map content within the Landscape Editor. Users can choose to display the panel as a docked sidebar or open it in a separate pop-out window, depending on their workspace layout preferences.

Layering affects visual stacking, organization, and render order but does not impose restrictions on the types of data each layer can contain.

---

## 3. Definitions  

| Term     | Description |
|----------|-------------|
| **Layer** | A container that holds any type of map data (textures, objects, buildings, etc.). Layers determine rendering order and can be shown/hidden. |
| **Group** | A folder-like container for organizing layers. Groups can be nested within other groups. |
| **Base Layer** | The initial, non-deletable layer created with every new project. Always rendered beneath all other content. |
| **Render Stack** | The effective visual draw order of layers, rendered from the **top** of the panel to the **bottom**; top layers are drawn over layers below. |

---

## 4. Core Behaviors  

### 4.1 Layer Creation  
- New layers can be created by the user at any time.  
- A layer is a flat container — no child layers based on data type.  
- A newly created layer is inserted **above the currently selected layer** (or at the top if none is selected).

### 4.2 Base Layer  
- The **Base** layer is created automatically when a new project is initialized.  
- It is always the bottom-most layer in the panel.  
- The Base layer **cannot be reordered above any other layer or group**.  
- It **cannot be deleted or renamed**, but content can still be drawn or placed on it.  
- It behaves like a locked background layer in terms of stacking but not editing.  
- The Base layer **cannot be moved into a group** — it always exists at the root level of the layer hierarchy.

### 4.3 Layer Reordering  
- Layers and groups can be freely reordered via drag-and-drop.  
- Reordering affects **rendering and visual stacking order**, from top (rendered last/visually on top) to bottom.  
- Only the **Base** layer is locked to the bottom and excluded from reordering.

### 4.4 Grouping  
- Groups can be created and used to organize layers.  
- Groups can be nested (e.g., Group A → Subgroup A1 → Layer X).  
- Groups affect panel organization and stacking, but do not change rendering behavior beyond vertical order.  
- Groups can be collapsed and expanded in the UI for easier navigation.

### 4.5 Renaming  
- Layers and groups can be renamed inline via double-click or via context menu.  
- The Base layer cannot be renamed.

### 4.6 Deletion  
- Layers and groups can be deleted.  
- Deleting a group deletes all of its child layers and subgroups.  
- The Base layer **cannot** be deleted.

### 4.7 Visibility and Export Toggles  
- Each **layer** and **group** includes two toggle buttons in the panel UI:  
  - **Visual Visibility Toggle** (eye icon):  
    - Controls whether the layer/group and all its children are visible in the editor viewport.  
    - When toggled off, the content on that layer/group is hidden from view but remains part of the project.  
  - **Export Visibility Toggle** (export/box icon or similar):  
    - Controls whether the layer/group’s content is included when exporting the map or project data.  
    - When toggled off, the layer/group is excluded from export but remains visible/editable in the editor (if visual visibility is on).  

- Visibility and export toggles cascade for groups: toggling a group affects all nested layers and subgroups’ effective visibility/export inclusion, but individual layers/groups can override this by their own toggles.  

- The **Base layer** shows both toggles in the UI, but **both buttons are disabled (greyed out)** and cannot be changed by the user.

- The UI displays toggle states clearly (highlighted icons for enabled, muted or crossed-out icons for disabled).

---

## 5. UI and Interaction Design  

### 5.1 Panel Layout  
- The panel displays a hierarchical list of layers and groups.  
- Grouped layers are indented beneath their parent group.  
- Nested groups display collapsible arrows for expand/collapse functionality.  
- The **Base** layer is visually distinguished (e.g., via a lock icon or different background color).  
- Visibility toggle buttons (eye icon) and export visibility toggle buttons are displayed next to each layer and group name in the panel.  
- For the Base layer, these buttons are visible but disabled/greyed out to indicate they cannot be changed.  
- The currently selected layer or group is highlighted.  
- Toggle buttons provide tooltip descriptions on hover.

### 5.2 Toolbar Buttons  

| Icon | Function | Behavior |
|------|----------|----------|
| ➕ | **New Layer** | Adds a new layer above the currently selected one |
| 📁 | **New Group** | Creates a new group at the current level |
| 🗑️ | **Delete Selected** | Deletes selected layer or group and all its children |

### 5.3 Context Menu (Right-Click)  

- **Rename**  
- **Delete**  
- **Create Group**

---

## 6. Edge Cases and Rules  

- Every new project includes a **Base** layer by default.  
- The Base layer is **always** at the bottom of the render stack and **cannot be moved**.  
- The Base layer **must remain at the root level** and **cannot be placed inside any group**.  
- Layers can be freely reordered above the Base layer and within groups.  
- Groups can be nested to arbitrary depth, with UI performance and usability in mind.  
- Duplicate names are allowed for layers and groups (no enforced uniqueness).  
- Deleting a group deletes all nested content within it.  
- Deleting a layer or group prompts confirmation.  
- The Base layer’s visual and export visibility toggles are shown but **cannot be modified** by the user.  
- Disabling a group’s visibility/export affects all nested content unless individually overridden.

---

## 7. Persistence Model  

| Data Type | Lifetime | Storage |
|-----------|----------|---------|
| Layer and Group Structure | Persistent | Stored in the project file |
| Layer and Group Names | Persistent | Stored in the project file |
| Layer Order | Persistent | Stored in the project file |
| Group Nesting | Persistent | Stored in the project file |

---

## 8. Visual Feedback  

- Drag-and-drop reordering shows visual indicators for valid drop targets.  
- Invalid drop targets (e.g., moving a layer below the Base layer or moving Base into a group) are blocked.  
- Layers and groups have distinct icons.  
- The Base layer is visually "locked" with styling cues.  
- Indentation and collapse arrows indicate nested group structure.  
- The currently selected item is clearly highlighted.  
- Visibility and export toggles reflect their current state with clear iconography.  
- Disabled toggle buttons for the Base layer are visually distinct (greyed out).

---