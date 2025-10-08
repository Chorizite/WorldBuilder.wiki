# History and Snapshot Panel Specification
*Version: 1.1 — October 2025*

## 1. Overview
This specification outlines the design and functional behavior of the History and Snapshot Panel in the World Builder desktop application. The panel enables users to:

- Review and navigate through incremental edit history.
- Create and manage persistent snapshots of the editor’s state.
- Revert, delete, or branch from previous states.

The system is modeled after Adobe Photoshop’s History panel, providing intuitive state management for non-destructive editing workflows.

## 2. Scope
- The History and Snapshot Panel operates independently for each editing module (e.g., Landscape Editor, Dungeon Editor).
- Each module maintains its own history stack and snapshot collection.
- The panel is cleared when a module is closed or a new document is loaded, except for snapshots, which persist.
- Snapshots persist across sessions; history does not.

## 3. Definitions
| Term            | Description                                                                 |
|-----------------|-----------------------------------------------------------------------------|
| History Entry   | An incremental record of user modifications made during the current session. Stored in memory. |
| Snapshot        | A user-created or automatically generated save point representing the complete editor state at a specific moment. Stored on disk. |
| Forward History | Entries created after the currently selected history item.                   |
| Active State    | The editor’s currently applied document state, as represented by the selected history or snapshot. |

## 4. Core Behaviors

### 4.1 History Management
#### Creation
- A history entry is automatically generated after each action that modifies the active document.
- The first entry of every session is labeled **“Original Document (Opened)”** and represents the state when the module was first loaded.

#### Storage and Retention
- Each module retains up to 50 history entries.
- When the limit is reached, the oldest entries are discarded (FIFO behavior).
- History is not persisted to disk and is cleared when the document or module closes.

#### Selection
- Clicking a history entry reverts the editor to that state (non-destructive).
- Forward entries (those created after the selected one) are dimmed to indicate that new changes will overwrite them.

#### Editing from an Older State
- Making a modification while an earlier history entry is selected deletes all forward history entries.
- Snapshots created after the selected entry remain intact.

#### Deletion
- Deleting a history entry removes it and all forward history entries.
- Snapshots are not affected.

### 4.2 Snapshot Management
#### Creation
- **Snapshot 0** is automatically created when a document is first created, capturing the initial editor state.
- Additional snapshots can be created by clicking “New Snapshot,” capturing a full copy of the editor’s current state.
- Snapshots are created silently (no dialog).
- Snapshots are auto-named sequentially (e.g., Snapshot 0, Snapshot 1, Snapshot 2, …).
- Names can be edited inline via double-click.

#### Persistence
- Snapshots are stored on disk and persist across sessions.
- Each snapshot represents a complete copy of the relevant editor data.

#### Selection
- Selecting a snapshot restores the editor to that saved state.
- While a snapshot is active, all history entries are dimmed, indicating the snapshot is outside the current undo stack.

#### Editing from a Snapshot
- Any modification made while a snapshot is selected clears the entire current history stack.
- A new history sequence begins from the snapshot’s restored state.

#### Deletion
- Deleting a snapshot removes only that snapshot from disk.
- History and other snapshots are unaffected.

#### Ordering
- Snapshots are always listed at the top of the panel, sorted chronologically by creation date (Snapshot 0 is always the first).
- History entries are listed below snapshots, also in chronological order by creation date.
- The panel visually distinguishes snapshots from history entries (via icon or color).

## 5. UI and Interaction Design

### 5.1 Panel Layout
- Unified list with snapshots displayed at the top, followed by history entries.
- The currently active entry (snapshot or history) is highlighted.
- Visual distinction between snapshots and history entries (via icons or color).

### 5.2 Toolbar Buttons
| Icon | Function          | Behavior                                                    |
|------|-------------------|-------------------------------------------------------------|
| 🕓   | New Snapshot      | Creates a snapshot from the current editor state.           |
| 🗑️   | Delete Selected   | Deletes the selected entry (history deletes forward entries; snapshot deletes only that snapshot). |
| ⟳    | Revert            | Reverts editor to the selected state.                       |

### 5.3 Context Menu (Right-Click)
- Revert to This State
- Rename (Snapshots only)
- Delete

## 6. Edge Cases and Rules
- **Snapshot 0** is automatically created when a document is initialized, it can be manually deleted.
- Creating a snapshot from an older history entry records that state and adds the snapshot to the top section of the panel, maintaining chronological order among snapshots.
- Selecting an older history entry allows editing, which deletes forward history entries but preserves snapshots.
- Selecting a snapshot preserves all history entries but dims them visually.
- Deleting a snapshot (except Snapshot 0) affects only that snapshot, leaving history intact.
- History entries are cleared on session closure; snapshots persist.

## 7. Persistence Model
| Data Type | Lifetime       | Storage           |
|-----------|----------------|-------------------|
| History   | In-memory      | Cleared on close  |
| Snapshot  | Persistent     | Stored on disk per module |

## 8. Visual Feedback
- Forward history entries are dimmed when an older entry is selected.
- The history list is dimmed when a snapshot is active.
- Snapshots have distinct visual markers/icons.

## 9. Error Handling and Constraints
- Delete actions prompt confirmation for snapshots (except Snapshot 0) and multi-entry history deletions.
