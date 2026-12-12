# Chat Settings

Change settings in either place; they are the same settings:

- The editor's **Settings** tab (popup, then **Edit messages**)
- Blish HUD, **Manage Modules**, **LT Messages**

## Send as squad broadcast

| Box | What happens | Needs |
|---|---|---|
| **Ticked** (default) | Squad broadcast, shown large on your squad's screens (Shift+Enter) | Commander or lieutenant |
| **Unticked** | Normal chat (Enter) | Nothing |

A line under the box says where your next message will go. For broadcasts, set **Chat Command** to **Default**.

This replaces the **Chat Focus** setting from 1.0.x, and your old choice carries over.

## Chat Action

- **Send** (default): one click opens chat, pastes the message and sends it. Your clipboard is put back afterwards.
- **Paste Only**: the message is copied, and you paste it with Ctrl+V. If you copy nothing else, your previous clipboard comes back after 10 seconds.

## Chat Command

Puts a slash command in front of the message.

| Choice | Command |
|---|---|
| Default | none, uses the current channel |
| Squad | `/squad` |
| Subgroup | `/subgroup` |
| Party1 to Party5 | `/1` to `/5` |
| Guild | `/guild` |
| Guild1 to Guild6 | `/g1` to `/g6` |
| Say | `/say` |
| Map | `/map` |
| Party | `/party` |
| Team | `/team` |

## Chat Open Delay (ms)

How long to wait for the chat box before pasting. 50 to 500, default 150. Raise it if you see "the chat box did not open" or messages go missing.

## LT Mode Enabled

Messages are only sent while this is on. Turn it off when you are not leading, or set a keybind to toggle it.

## Show Corner Icon

Shows or hides the LT Messages icon. Its tooltip shows LT Mode and where messages will go.

## Keybinds

All optional and unset by default:

- **Popup Keybind**: open the message popup at your cursor
- **Toggle LT Mode Keybind**
- **Open Editor Keybind**
