# Editing Messages

## Open the editor

Click **Edit messages** at the bottom of the popup, use your **Open Editor** keybind, or press **Open message editor** under Manage Modules.

## The Messages tab

| Control | What it does |
|---|---|
| List dropdown | Choose the list. It also becomes the list in the popup. |
| Rename list | Give the list your own name |
| Add message | Create a message |
| Restore defaults | Replace this list with the default messages |
| Reset all lists | Replace all six lists with the defaults |
| Up / Down | Reorder |
| Edit | Change the title or message |
| Delete | Remove, after a confirmation |

Changes are saved as soon as you make them.

## Limits

- **Title**: up to 16 characters, no commas, cannot start with `#`
- **Message**: up to 199 characters (the Guild Wars 2 chat limit). A channel command such as `/squad` is added in front, so keep long messages a little shorter.

Waypoint and item chat codes such as `[&ABC123]` can be part of a message.

## Editing the files directly

The lists are plain text files in:

```
Documents\Guild Wars 2\addons\blishhud\ltmessages\
```

(If Blish HUD runs in portable mode or with `--settings`, look in that folder instead.)

| File | List |
|---|---|
| `messages.txt` | the first list, "Default" |
| `messages_1.txt` to `messages_5.txt` | lists 1 to 5 |
| `module_data.txt` | list names and the selected list |

One message per line, as `Title,Message`:

```
# Lines starting with # are ignored
Stack,Stack on Tag
Moving,Tag is moving
```

Save the file and the module reloads it; there is no need to restart. Only the first comma separates the title, so messages can contain commas.

## Backups

Each save keeps the previous version beside the file, for example `messages.txt.bak`. To undo your last change, replace the file with its `.bak`. Comments you added by hand are not kept when you save from the editor.
