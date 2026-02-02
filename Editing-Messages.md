# Editing Messages

A complete guide to creating, editing, and managing your message library with the in-game editor.

---

## 🎨 Opening the Editor

### Method 1: Corner Icon (Recommended)
**Right-click the [LT] icon** → Editor window opens

### Method 2: Keyboard Shortcut (Optional)
1. Go to Module Settings
2. Set an "Open Editor" keybind
3. Press your hotkey anywhere

---

## 📝 The Editor Interface

### Layout

```
┌─────────────────────────────────────────┐
│ LT Messages Editor              [Close] │
├─────────────────────────────────────────┤
│ [Defaults] [Reset All]    [Add] [Close] │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │ 1. Stack                      [Edit]│ │
│ │ 2. Push                       [Edit]│ │
│ │ 3. Pull Back                  [Edit]│ │
│ │ ...                                 │ │
│ │                                     │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ [List: Default ▼] [Rename]     [Help]  │
└─────────────────────────────────────────┘
```

### Components

- **Defaults Button**: Restore default messages
- **Reset All Button**: Clear all messages with confirmation
- **Add Button**: Create a new message
- **Close Button**: Close the editor (warns if unsaved changes)
- **Message List**: Scrollable list showing 3-6 messages at a time
- **Edit Buttons**: Modify or delete existing messages
- **List Selector**: Choose which list (0-5) to edit
- **Rename Button**: Change the list name (Lists 1-5 only)
- **Help Button**: Open the comprehensive help dialog

### Auto-Save Behavior

**Messages save immediately!** When you click "Save" in the edit dialog:
- ✅ The message is saved to the active list
- ✅ Changes are written to disk instantly
- ✅ No additional "Save All" step needed

**Unsaved Changes Protection** (New in v0.9.1):
- Warns when switching lists with unsaved edits
- Warns when closing editor with unsaved edits
- Options: Save & Switch/Close, Discard & Switch/Close, or Cancel

---

## ➕ Adding a New Message

### Steps

1. **Open the editor** (right-click [LT] icon)
2. **Select the list** you want to add to
3. **Click "Add"** button at the top
4. **Type your message** (up to 199 characters)
5. **Click "Save"** - Message is saved immediately to disk!

### Example

**Scenario**: Adding a WvW rally call

1. Select "List 1 (WvW)" from dropdown
2. Click "Add" button
3. Type: `Rally on tag! Res your allies!`
4. Click "Save"
5. Message appears in the list and is saved to file immediately!

---

## ✏️ Editing an Existing Message

### Steps

1. **Open the editor**
2. **Find the message** you want to change
3. **Click "Edit"** next to that message
4. **Modify the text**
5. **Click "Save"** - Changes are saved immediately to disk!

### Tips

- You can completely rewrite the message
- Maximum length: **199 characters**
- Changes are **saved immediately** (no restart needed)
- **Auto-save**: The entire list is saved to disk when you click Save
- If you try to switch lists or close with unsaved changes, you'll get a warning

---

## 🗑️ Deleting a Message

### Steps

1. **Open the editor**
2. **Click "Edit"** next to the message you want to remove
3. **Click "Delete"** in the edit dialog
4. **Confirm** the deletion

**Warning**: Deletion is permanent! There's no undo.

---

## 📏 Character Limits

### Guild Wars 2 Chat Limit

**Maximum**: 199 characters per message

The editor will prevent you from saving messages longer than this.

### Why 199?

Guild Wars 2's chat system has a hard limit of 199 characters. Any message longer than this will be truncated by the game.

### Working with Long Messages

If you need to send more information:

1. **Break into multiple messages**
   - Message 1: "HP train forming! Whisper for invite."
   - Message 2: "Starting at [&ABC123] in 5 minutes"

2. **Use abbreviations**
   - "Please" → "Pls"
   - "Follow the tag" → "Follow tag"
   - "Waypoint" → "WP"

3. **Remove unnecessary words**
   - ❌ "Could everyone please stack on the commander tag now"
   - ✅ "Stack on tag"

---

## 🔄 Reordering Messages

Currently, messages are displayed in the order they were created.

### Workaround for Custom Order

1. **Plan your order** before creating messages
2. **Delete and recreate** messages to change order
3. **Use a text file** to plan your message list first

**Future Feature**: Drag-and-drop reordering may be added in a future update!

---

## 💡 Message Writing Tips

### Be Concise

Squad members need to understand quickly:
- ✅ "Stack"
- ❌ "Please everyone stack on the commander tag so we can move together"

### Use Action Words

Start with verbs:
- ✅ "Push now!", "Take WP", "Dodge!", "Stack"
- ❌ "We should push", "Maybe dodge", "Let's stack"

### Include Context When Needed

For complex instructions:
- ✅ "Stack for portal - don't move until I say go"
- ✅ "Dodge the orange AoE circles"

### Use Chat Links

You can include GW2 chat codes:
- **Waypoints**: `[&ABC123]`
- **Items**: `[&AgHqBAAA]`
- **Skills**: `[&Bsk7AAA=]`

Copy these from GW2 chat and paste into your messages!

---

## 📋 Example Message Sets

### WvW Tactical Commands (List 1)

```
1. Stack on tag
2. Push now!
3. Pull back to tag
4. Focus the tag
5. Dodge the bomb
6. Water fields
7. Blast for might
8. Stabilize!
9. Hold position
10. Portal up in 10 seconds
```

### Meta Event Coordination (List 2)

```
1. Tag moving
2. Stack for meta start
3. Take waypoint: [&ABC123]
4. Prep phase - get ready
5. Boss spawning in 30s
6. DPS burn phase now
7. Break bar - CC now!
8. Spread out for AoE
9. Res the downed
10. Loot and move to next
```

### HP Train Instructions (List 3)

```
1. Stack for next HP
2. Tag moving - follow
3. Wait for squad
4. Whisper for invite
5. Glide to the hero point
6. Commune - don't kill
7. This one needs Springer
8. Kill the champion first
9. Next HP: [&DEF456]
10. Thanks for coming!
```

### Common Questions/Answers (List 4)

```
1. Whisper me for squad invite
2. Check LFG for squad listing
3. Use Shift+Enter for squad chat
4. Meta starts in 5 minutes
5. Requirements: Level 80, mounts helpful
6. Join our Discord: discord.gg/example
7. Donations appreciated but not required
8. See commander tag on map
9. We run this daily at 8pm server time
10. Thanks for joining!
```

---

## 🔒 Message File Storage

### Location

Your messages are stored in:
```
Documents\Guild Wars 2\addons\blishhud\lt_messages\messages.txt
```

### File Format

```
{List Number}|{Message Text}
```

Example:
```
0|Stack on tag
0|Push now
1|WvW rally call
1|Portal up in 10s
```

### Manual Editing

You **can** edit this file directly with a text editor:

1. **Close Blish HUD** (important!)
2. Open `messages.txt` in Notepad
3. Edit messages using the format above
4. Save the file
5. Restart Blish HUD

**Caution**: Incorrect formatting will prevent messages from loading!

### Backup Your Messages

**Highly recommended**: Copy `messages.txt` to a safe location periodically!

If you reinstall Blish HUD or the module, you can restore your messages by copying this file back.

---

## 🆘 Troubleshooting

### Changes Don't Appear

- Make sure you clicked **Save** after editing
- Messages are **auto-saved immediately** to disk - no restart needed
- The entire list saves when you click Save on any individual message
- If messages still don't update, check the file isn't read-only

### Can't Edit a Message

- Try closing and reopening the editor
- Make sure Blish HUD has write permissions to the messages.txt file
- Check that the file isn't open in another program

### Unsaved Changes Warning Appearing

- This is a safety feature (new in v0.9.1)
- Appears when you try to switch lists or close editor with unsaved changes
- Choose "Save & Switch/Close" to keep your changes
- Choose "Discard & Switch/Close" to abandon changes
- Choose "Cancel" to continue editing

### Message Got Deleted Accidentally

- If you have a backup of `messages.txt`, restore it
- Otherwise, you'll need to recreate the message manually
- **Prevention**: Make regular backups!

### Character Limit Error

- Guild Wars 2 has a 199 character limit
- Shorten your message or split into multiple messages
- The editor will show an error if you exceed this

---

## 📖 See Also

- **[Message Lists](Message-Lists)** - Organizing with multiple lists
- **[Common Configurations](Common-Configurations)** - Example setups
- **[Chat Settings](Chat-Settings)** - Configure sending behavior

---

**Pro Tip**: Keep a text file backup of your favorite messages! This makes it easy to restore if you reinstall or share with other commanders.
