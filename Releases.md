# Release History

Complete changelog and release notes for all LT Messages versions.

---

## v1.1.0 (release pending)

Requires Blish HUD 1.3.0 or newer.

- "Send as squad broadcast" checkbox with a line showing where messages go
- Settings tab in the editor, message reordering, list switching from the popup
- Messages are pasted instead of typed, and your clipboard is restored
- Fixes: deleted messages returning, selected list forgotten, possible crash in Paste Only mode
- Right-clicking the icon no longer opens the editor

---

## v1.0.1

- Two-tab editor with an About panel
- Documentation and Ko-fi links

---

## Version 0.9.1 - February 1, 2026
**UX Improvements Release**

### 🎯 Highlights
- Unsaved changes protection (never lose work!)
- Mode tooltip enhancement (see settings at a glance)
- Improved popup and editor windows (better sizing, layout)
- Auto-save to file (immediate persistence)

### ✨ New Features

#### Unsaved Changes Protection
- **List Switching Warning**: Warns when switching lists while editing
  - Options: Save & Switch, Discard & Switch, Cancel
- **Editor Close Warning**: Warns when closing editor with unsaved edits
  - Options: Save & Close, Discard & Close, Cancel
- **Auto-Save**: Messages save to file immediately when you click Save

#### Mode Tooltip
- Corner icon tooltip now shows current mode configuration
- Format: `Mode: Enter | Send | Squad`
- Updates dynamically when settings change
- See your Chat Focus, Chat Action, and Chat Command at a glance

#### Message Popup Improvements
- Dynamic sizing (3-15 messages visible, scrollbar for 16+)
- Symmetric borders and proper X button positioning
- Better scrollbar behavior
- Smooth, professional appearance

#### Editor Window Improvements
- Dynamic sizing (3-6 messages visible)
- Reorganized button layout with left-right justification
- Removed redundant Save button (auto-save replaces it)
- Cleaner, more intuitive interface

### 🐛 Bug Fixes
- Fixed scrollbar not updating when message list changes
- Fixed popup border asymmetry
- Fixed X button positioning
- Improved window sizing consistency

### 📦 Download
- [Release v0.9.1](https://github.com/senzal/LTMessages/releases/tag/v0.9.1)

---

## Version 0.9.0 - January 31, 2026
**Major Feature Update**

### 🎯 Highlights
- Custom list names (rename all 6 lists!)
- Completely refactored chat system
- 20+ chat channel options
- In-game help dialog
- Optimized typing delays

### ✨ New Features

#### Custom List Names
- Rename any of the 6 message lists with custom names (up to 30 characters)
- "Rename" button in message editor
- List 0 defaults to "Default", others are "List 1-5"
- Names persist across sessions

#### Refactored Chat System
Three new settings for complete control:

**Chat Focus** - How to open chat:
- Shift+Enter (squad chat directly)
- Enter (last used chat)

**Chat Action** - What to do with message:
- Send (auto-type and send)
- Paste Only (copy to clipboard)

**Chat Command** - Which channel (20+ options):
- Default (current channel)
- /squad, /subgroup
- /1 through /5 (party member whispers)
- /guild, /g1 through /g6 (guild channels)
- /say, /map, /party, /team

#### Typing Delay
- 16 optimized delay options (5-150ms, default 40ms)
- Finer control at lower delays
- Automatic migration from old settings

#### Help Dialog
- Comprehensive in-game help system
- "Help" button in message editor
- Covers quick start, settings, configurations, troubleshooting
- Scrollable content with fixed title bar

### 🔧 Changes
- Maximum message length: 199 characters (GW2's actual limit, was 200)
- Default typing delay: 40ms (was 200ms) for faster sending
- Enhanced manifest description

### 🗑️ Removed
- "Max Message Length" setting (now hardcoded to 199)
- "Active Message List" and "List Names Data" from settings UI (stored internally)

### 📦 Download
- [Release v0.9.0](https://github.com/senzal/LTMessages/releases/tag/v0.9.0)

---

## Version 0.8.6 - January 28, 2026
**Complete Commander Toolkit**

### ✨ New Features

#### Restore Defaults Button
- Added to message editor
- Shows confirmation dialog before restoring
- Automatically saves to file after restoring

#### 13 New Default Messages
Expanded from 17 to 30 total messages:

**Movement**: Wait, Stop, Portal, Unlock-WP
**Combat**: Focus, Spread, Rez, Stealth, Blast, Safe
**Objectives**: POI-Marker
**Squad Management**: Buffs, Loot

### 🔧 Changes
- Updated default messages to use authentic GW2 commander language
- Reorganized messages in logical commanding flow order:
  - Pre-Movement & Positioning (5 messages)
  - Movement Commands (7 messages)
  - Combat - Priority Actions (8 messages)
  - Objectives (5 messages)
  - Squad Management (5 messages)
- Improved waypoint messages for map completion trains
- Changed "Ping-WP" to "Link-WP" (more common GW2 terminology)
- Fixed spelling: "Springer" (was "Spriger"), "dropped" (was "droped")

### 🎯 Milestone
Complete, production-ready commander toolkit with all essential messages!

### 📦 Download
- [Release v0.8.6](https://github.com/senzal/LTMessages/releases/tag/v0.8.6)

---

## Version 0.8.5 - January 27, 2026
**First Public Release** 🎉

### 🔧 Changes
- Corner icon click behavior: Left-click shows message popup, Right-click opens editor
- Updated tooltip to reflect correct click actions

### 📦 Download
- [Release v0.8.5](https://github.com/senzal/LTMessages/releases/tag/v0.8.5)

---

## Version 0.8.4 - January 27, 2026

### 🔧 Changes
- Right-click on corner icon now opens the message editor (previously showed context menu)
- Updated corner icon tooltip to show left-click and right-click actions
- Removed context menu from corner icon

---

## Version 0.8.3 - January 27, 2026

### ✨ New Features
- "Messages" header label to popup window for better clarity

---

## Version 0.8.2 - January 27, 2026

### 🐛 Bug Fixes
- Close button now properly positioned and visible on popup window when resized

---

## Version 0.8.1 - January 27, 2026

### 🔧 Changes
- Updated module description text
- Fixed grammar and spelling in description

---

## Version 0.8.0 - January 27, 2026
**Initial Development Release**

### ✨ Core Features

#### Message Management
- Send preset messages to squad/subgroup chat with one click
- 17 default commander/LT messages included
- In-game message editor for adding, editing, and deleting messages
- File-based configuration with auto-reload
- Support for unlimited custom messages

#### User Interface
- Corner icon with left-click (show messages) and right-click (open editor)
- Popup message menu at cursor with GW2-styled appearance
- X button, ESC key, or click-outside to close popup
- "Messages" header for clarity

#### Sending Options
- Auto-send mode: Automatically types and sends messages to chat
- Clipboard mode: Copies message to clipboard for manual sending
- Support for `/squad` and `/subgroup` chat commands
- Adjustable typing speed (50-500ms)

#### Safety & Control
- LT Mode toggle: Prevent accidental sends when not commanding
- Warning notifications when LT Mode is disabled
- Character limits enforce GW2 chat restrictions

#### Optional Keybinds
- Popup keybind: Open message popup (no default)
- Toggle LT Mode keybind: Quick on/off toggle (no default)
- Open Editor keybind: Quick editor access (no default)

#### Configuration
- Highly configurable settings for all features
- Message file location customizable
- Corner icon can be hidden if desired

---

## 🔗 Resources

- **GitHub Repository**: [github.com/senzal/LTMessages](https://github.com/senzal/LTMessages)
- **Full Changelog**: [CHANGELOG.md](https://github.com/senzal/LTMessages/blob/main/CHANGELOG.md)
- **Wiki Home**: [Wiki](Home)
- **Blish HUD**: [blishhud.com](https://blishhud.com/)

---

## 📅 Release Schedule

LT Messages follows semantic versioning:
- **Major versions** (1.0.0): Breaking changes or major features
- **Minor versions** (0.9.0): New features, non-breaking changes
- **Patch versions** (0.9.1): Bug fixes, minor improvements

---

*Last updated: February 1, 2026*
