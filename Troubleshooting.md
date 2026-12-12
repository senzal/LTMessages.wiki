# Troubleshooting

## Notices you might see

| Notice | What to do |
|---|---|
| LT Mode is disabled | Turn on **LT Mode Enabled** |
| Not sent: the chat box did not open | For a squad broadcast you must be commander or lieutenant; otherwise untick **Send as squad broadcast**. If that is fine, raise **Chat Open Delay**. |
| Not sent: close the text box you are typing in first | Press Escape to leave the text box, then try again |
| Not sent: Guild Wars 2 lost focus | Stay in the game while the message sends |
| Messages can only be sent while you are in game | Not on character select or a loading screen |
| Failed to send | Check the Blish HUD log (below) |

## The message goes to the wrong place

Check the line under **Send as squad broadcast**; it says where messages will go. For broadcasts, set **Chat Command** to **Default**.

## Nothing happens at all

- If Guild Wars 2 runs as administrator, Blish HUD must too, or Windows blocks the key presses.
- Test with **Send as squad broadcast** unticked and **Chat Command** on **Say**.
- Set **Chat Action** to **Paste Only** and paste by hand to rule out the key presses.

## The popup does not open

- It only opens in game with the world map closed.
- If the icon is missing, turn on **Show Corner Icon** or set a **Popup Keybind**.
- Right-clicking the icon no longer opens the editor; use **Edit messages** in the popup.

## The module does not load

- Version 1.1.0 needs Blish HUD 1.3.0 or newer.
- Keep only one LT Messages `.bhm` file in the `modules` folder (close Blish HUD before removing others).

## My messages are missing

They are in `Documents\Guild Wars 2\addons\blishhud\ltmessages\` (or your Blish settings folder). Each file has a `.bak` copy of its previous version. See [Editing Messages](Editing-Messages).

## Still stuck?

Open an issue on [GitHub](https://github.com/senzal/LTMessages/issues) or ask on the [Blish HUD Discord](https://discord.gg/FYKN3qh). Include:

- Your LT Messages and Blish HUD versions
- What you clicked and what happened
- Lines mentioning `LTMessages` from the newest log in `Documents\Guild Wars 2\addons\blishhud\logs\`
