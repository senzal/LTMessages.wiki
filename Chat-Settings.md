# Chat Settings Explained

Understanding the chat settings is key to using LT Messages effectively. This page explains each setting in detail.

---

## 🎛️ The Three Core Settings

LT Messages uses three settings to control how messages are sent:

1. **Chat Focus** - How to open the chat box
2. **Chat Action** - What to do with the message
3. **Chat Command** - Which channel to send to

Think of it like this: **Focus** opens chat → **Action** decides send or paste → **Command** determines the channel.

---

## 1️⃣ Chat Focus

**Where to find**: Module Settings → Chat Focus

### What It Does
Controls which key opens the Guild Wars 2 chat box.

### Options

#### Shift+Enter ⭐ Recommended for Commanders
- Opens **squad chat directly**
- Fastest for squad broadcast messages
- GW2's default keybind for squad chat
- **Best for**: WvW commanders, meta event leaders

#### Enter
- Opens **last used chat channel**
- Flexible for switching between channels
- Works with whatever chat you used before
- **Best for**: Multi-channel communication, map chat recruiting

### When It Matters
- Only matters when **Chat Action = Send** (auto-typing)
- Doesn't affect **Paste Only** mode

---

## 2️⃣ Chat Action

**Where to find**: Module Settings → Chat Action

### What It Does
Determines whether messages are automatically sent or copied to clipboard.

### Options

#### Send ⭐ Recommended for Squad Commands
- **Automatically types** the message character-by-character
- **Automatically presses Enter** to send
- Fast and hands-free
- **Best for**: Active commanding, rapid message sending

**How it works**:
1. You click a message
2. Module opens chat (using Chat Focus setting)
3. Types the message with the typing delay
4. Presses Enter to send
5. Done! Message appears in chat

#### Paste Only
- **Copies message to clipboard**
- You manually paste with Ctrl+V
- You manually press Enter to send
- **Best for**: Guild recruiting, answering questions, multi-channel flexibility

**How it works**:
1. You click a message
2. Module copies it to clipboard
3. You open chat manually
4. You press Ctrl+V to paste
5. You press Enter to send

### Which Should You Use?

| Use Case | Recommended Setting |
|----------|-------------------|
| Squad commanding | **Send** |
| WvW tactical commands | **Send** |
| Meta event coordination | **Send** |
| Guild recruiting | **Paste Only** |
| Answering questions | **Paste Only** |
| Multi-channel messaging | **Paste Only** |

---

## 3️⃣ Chat Command

**Where to find**: Module Settings → Chat Command

### What It Does
Determines which GW2 chat channel the message goes to.

### All 20+ Options Explained

#### Default ⭐ Most Flexible
- Uses whatever channel is **currently active** in GW2
- No command prefix added
- Message goes to your active chat
- **Best for**: When you switch channels frequently

#### Squad Commands
- **/squad** - Sends to entire squad (broadcast)
- **/subgroup** - Sends only to your subgroup

#### Party & Whispers
- **/party** - Party chat
- **/1** through **/5** - Direct whisper to party members 1-5

#### Guild Channels
- **/guild** - Main guild chat
- **/g1** through **/g6** - Guild channels 1-6
  - Useful for multi-guild members
  - Coordinate with specific guilds

#### Public Channels
- **/map** - Map-wide chat (everyone on your map)
- **/say** - Local say (nearby players)
- **/team** - PvP/WvW team chat

### How Commands Work

When you select a Chat Command other than "Default", the module **prepends the command** to your message.

**Example**:
- Your message: `"Stack on Tag"`
- Chat Command: **/map**
- What gets sent: `/map Stack on Tag`

### When It Matters
Only when **Chat Action = Send**. In Paste Only mode, you manually choose the channel.

---

## ⚡ Typing Delay

**Where to find**: Module Settings → Typing Delay (ms)

### What It Does
Controls the delay between each keystroke when auto-typing messages.

### Options
16 choices from 5ms to 150ms
- **Default**: 40ms (recommended for most systems)
- **Fast**: 5-25ms (requires fast PC)
- **Slow**: 75-150ms (for slower systems or network lag)

### When to Adjust

**Decrease delay** (faster) if:
- Messages send successfully
- You want faster typing
- You have a fast system

**Increase delay** (slower) if:
- Messages get cut off
- Some characters are missing
- Chat doesn't keep up

---

## 🔐 LT Mode Enabled

**Where to find**: Module Settings → LT Mode Enabled

### What It Does
**Master on/off switch** for message sending.

### Why It Exists
Prevents accidental message sends when you're **not** in a commanding/LT role.

### Best Practice
- ✅ **ON** when commanding or LT
- ❌ **OFF** when just playing normally
- Set a keybind for quick toggling!

### What Happens When Disabled
- Messages **won't send**
- You get a warning notification
- Prevents embarrassing accidental squad messages when not commanding

---

## 🎨 Optional Settings

### Show Corner Icon
- Toggle [LT] icon visibility
- Hide if you need screen space
- Can still use keybinds when hidden

### Mode Tooltip (New in v0.9.1)
The [LT] corner icon tooltip now shows your active mode configuration:

```
LT Messages
Left-click: Show messages
Right-click: Open editor
LT Mode: ENABLED
Mode: Enter | Send | Squad
```

This displays:
- **Chat Focus**: Shift+Enter or Enter
- **Chat Action**: Send or Paste Only
- **Chat Command**: Default, Squad, Map, etc.
- Updates automatically when you change settings

Perfect for confirming your configuration at a glance without opening settings!

### Keybinds
- **Popup Keybind**: Open message popup anywhere
- **Toggle LT Mode**: Quick on/off switch
- **Open Editor**: Open editor with hotkey

All keybinds are **optional** - the [LT] icon works great on its own!

---

## 📖 See Also

- **[Common Configurations](Common-Configurations)** - Ready-to-use setups
- **[Getting Started](Getting-Started)** - Installation guide
- **[Troubleshooting](Troubleshooting)** - If settings aren't working

---

**Pro Tip**: Use the in-game **Help** dialog for quick reference while playing!
