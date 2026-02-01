# Troubleshooting

Common issues and their solutions. If you're experiencing problems with LT Messages, check this page first!

---

## 🚫 Messages Not Sending

### LT Mode is Disabled

**Symptom**: Click a message, nothing happens or you get a notification "LT Mode is disabled"

**Solution**:
1. Open Blish HUD settings
2. Go to **Module Settings** → **LT Messages**
3. Enable **LT Mode Enabled** checkbox
4. Try sending again

**Why it happens**: LT Mode is a safety feature to prevent accidental sends when you're not commanding.

---

### Wrong Chat Channel

**Symptom**: Messages send, but to the wrong channel (e.g., going to say instead of squad)

**Solution**: Check your Chat Command setting

1. Open Module Settings → LT Messages
2. Check **Chat Command** setting:
   - **Default**: Uses whatever channel is currently active in GW2
   - **/squad**: Forces squad chat
   - **/map**: Forces map chat
   - See [Chat Settings](Chat-Settings) for all options

**For "Default" mode**:
- Manually switch to the channel you want in GW2 **before** clicking a message
- The message will go to whatever chat you have active

---

### Message Gets Cut Off

**Symptom**: Only part of your message appears in chat, rest is missing

**Solution**: Increase the typing delay

1. Open Module Settings → LT Messages
2. Find **Typing Delay (ms)**
3. Increase to a higher value (try 50ms, 60ms, or 75ms)
4. Test again

**Why it happens**: The game's chat box can't keep up with fast typing on some systems.

**Recommended delays**:
- **Fast PC**: 20-30ms
- **Average PC**: 40-50ms
- **Slower PC or lag**: 60-75ms

---

### Nothing Happens When Clicking Messages

**Symptom**: Click a message in the popup, nothing happens at all

**Checklist**:
1. ✅ Is LT Mode Enabled? (check settings)
2. ✅ Are you in Guild Wars 2? (must have GW2 window active)
3. ✅ Is Chat Action set correctly? (Send vs Paste Only)
4. ✅ Is Blish HUD running properly?

**If still not working**:
- Try closing and reopening Blish HUD
- Check the Blish HUD logs for errors
- Reinstall the module

---

## ⌨️ Chat Focus Issues

### Shift+Enter Opens Wrong Chat

**Symptom**: Chat Focus is set to "Shift+Enter" but doesn't open squad chat

**Cause**: Guild Wars 2 keybind conflict

**Solution**: Check your GW2 keybinds

1. In Guild Wars 2, open **Options** → **Controls**
2. Go to **Chat Commands**
3. Make sure **Squad Message** is bound to **Shift+Enter**
4. If it's different, either:
   - Change GW2 to use Shift+Enter, OR
   - Change LT Messages "Chat Focus" to match your GW2 keybind

---

### Enter Doesn't Open Chat

**Symptom**: Messages don't send when Chat Focus is set to "Enter"

**This is normal!** When using "Enter" mode:
- The message goes to **whatever channel was last active** in GW2
- You need to manually switch channels in GW2 before clicking a message

**Example workflow**:
1. In GW2, press **Enter** to open chat
2. Type **/squad** and press **Enter** (sets squad as active)
3. Now click your LT Message
4. It will go to squad chat

---

## 📋 Clipboard Mode Issues

### Paste Only Doesn't Work

**Symptom**: Chat Action is "Paste Only" but Ctrl+V doesn't paste

**Solution**:
1. Click a message in LT Messages
2. Manually open GW2 chat (press Enter or Shift+Enter)
3. Press **Ctrl+V** to paste
4. Press **Enter** to send

**In Paste Only mode**, the module only copies to clipboard - you must manually paste and send!

---

### Clipboard Paste Shows Old Text

**Symptom**: Pasting shows a previous message, not the one you just clicked

**Cause**: Another program overwrote the clipboard

**Solution**:
- Click the message again in LT Messages
- Immediately paste (Ctrl+V) before doing anything else
- Avoid copying other text between clicking and pasting

---

## 🎯 Message Popup Issues

### Popup Doesn't Appear

**Symptom**: Left-click [LT] icon, no popup shows up

**Solutions**:
1. **Check if module is enabled**:
   - Open Blish HUD → Manage Modules
   - Make sure LT Messages is enabled

2. **Try the keybind instead**:
   - Set a "Popup Keybind" in module settings
   - Test with the keybind

3. **Restart Blish HUD**:
   - Close and reopen Blish HUD
   - Test again

---

### Popup Appears in Wrong Location

**Symptom**: Popup appears far from cursor or off-screen

**This is normal**: The popup appears at your cursor position when you click the [LT] icon.

**If it's off-screen**:
- Click the [LT] icon when your cursor is in a visible area
- Or use the keybind instead

---

## 📝 Editor Issues

### Can't Open Editor

**Symptom**: Right-click [LT] icon, editor doesn't open

**Solutions**:
1. **Try left-click first**: Make sure the module is responding
2. **Set an Editor keybind**:
   - Module Settings → Open Editor keybind
   - Test with the hotkey
3. **Check file permissions**:
   - Make sure Blish HUD can write to `Documents\Guild Wars 2\addons\blishhud\lt_messages\`

---

### Changes Don't Save

**Symptom**: Edit a message, close editor, changes are gone

**Cause**: File permissions or file lock

**Solutions**:
1. **Check file isn't read-only**:
   - Navigate to `Documents\Guild Wars 2\addons\blishhud\lt_messages\messages.txt`
   - Right-click → Properties
   - Uncheck "Read-only"

2. **Close other programs**:
   - Make sure `messages.txt` isn't open in Notepad or another editor
   - Close any file managers showing that folder

3. **Run Blish HUD as administrator** (if needed)

---

### Can't Rename Lists

**Symptom**: Rename button doesn't work or names don't save

**Solutions**:
1. **List 0 cannot be renamed**: It's always called "Default"
2. **For Lists 1-5**: Make sure you clicked Save after entering the new name
3. **Check file permissions** for `module_data.txt`

---

## 🎮 Guild Wars 2 Integration Issues

### GW2 Doesn't Respond to Messages

**Symptom**: Messages send but GW2 doesn't show them or acts weird

**Cause**: GW2 window not focused or chat box not responding

**Solutions**:
1. **Click on GW2 window** before sending messages
2. **Make sure GW2 is in windowed or windowed fullscreen mode** (not true fullscreen)
3. **Close and reopen GW2 chat** (press Escape to close)

---

### Special Characters Don't Work

**Symptom**: Characters like @, #, ! don't appear correctly

**This is rare but can happen with certain keyboard layouts.**

**Solutions**:
1. **Increase typing delay** (helps with character recognition)
2. **Avoid special characters** in messages when possible
3. **Use Paste Only mode** instead of Send (more reliable for special chars)

---

## 🖥️ Blish HUD Integration Issues

### [LT] Icon Not Visible

**Symptom**: Can't find the [LT] corner icon

**Solutions**:
1. **Check module is enabled**:
   - Blish HUD → Manage Modules → LT Messages (enabled)

2. **Check "Show Corner Icon" setting**:
   - Module Settings → Show Corner Icon (enabled)

3. **Look in the corner icon menu**:
   - Bottom-left corner of screen (by default)
   - Click the Blish icon to open corner menu
   - Look for [LT] in the list

---

### Module Won't Enable

**Symptom**: LT Messages shows as disabled in Manage Modules, can't enable it

**Solutions**:
1. **Check Blish HUD version**: Make sure you're running a recent version
2. **Reinstall the module**:
   - Remove the `.bhm` file from `Documents\Guild Wars 2\addons\blishhud\modules\`
   - Download the latest release
   - Place it back in the folder
   - Restart Blish HUD

3. **Check Blish HUD logs**:
   - Look for error messages related to LT Messages
   - Report issues to the Blish HUD Discord

---

## 📁 File and Storage Issues

### Messages.txt Not Found

**Symptom**: Module can't find or load messages

**Solution**: The file should auto-create on first run at:
```
Documents\Guild Wars 2\addons\blishhud\lt_messages\messages.txt
```

**If it doesn't exist**:
1. Manually create the folder: `lt_messages`
2. Create an empty file: `messages.txt`
3. Restart Blish HUD
4. Use the editor to add messages

---

### Lost All Messages

**Symptom**: All messages disappeared, lists are empty

**Cause**: `messages.txt` was deleted or corrupted

**Solution**:
1. **If you have a backup**: Copy it back to the folder
2. **If no backup**: Use the editor to recreate messages
3. **For the future**: Make regular backups of `messages.txt`!

---

### Module Keeps Resetting Settings

**Symptom**: Settings reset every time you restart Blish HUD

**Cause**: Blish HUD can't save settings

**Solutions**:
1. **Run Blish HUD as administrator** (may need elevated permissions)
2. **Check file permissions** on the Blish HUD settings folder
3. **Reinstall Blish HUD**

---

## ⚙️ Settings Issues

### Settings Don't Stick

**Symptom**: Change a setting, it reverts to default

**Cause**: Blish HUD settings not saving

**Solutions**:
1. **Close Blish HUD properly** (don't force-close)
2. **Check file permissions** for Blish HUD config folder
3. **Clear Blish HUD cache**:
   - Close Blish HUD
   - Delete cache folder (varies by installation)
   - Restart Blish HUD

---

### Can't Find Module Settings

**Symptom**: Don't know where to configure LT Messages

**Location**:
1. Open Blish HUD
2. Click **Settings** (gear icon)
3. Navigate to **Module Settings** in the left sidebar
4. Find **LT Messages** in the list
5. Click to expand and see all settings

---

## 🆘 Still Having Issues?

### Getting Help

1. **Check the Help Dialog**:
   - In the editor, click the **Help** button
   - Or enable **Show Help** in settings
   - Comprehensive examples and explanations

2. **Review the Wiki**:
   - [Getting Started](Getting-Started)
   - [Chat Settings](Chat-Settings)
   - [Common Configurations](Common-Configurations)

3. **Ask the Community**:
   - [Blish HUD Discord](https://discord.gg/FYKN3qh)
   - #modules-discussion channel
   - Mention you're using LT Messages

4. **Report a Bug**:
   - [GitHub Issues](https://github.com/senzal/LTMessages/issues)
   - Include:
     - Your Blish HUD version
     - LT Messages version (from manifest)
     - Steps to reproduce the problem
     - Any error messages

---

## 📊 Quick Diagnostic Checklist

Use this checklist to diagnose most issues:

- [ ] **Blish HUD is running** and showing the UI
- [ ] **LT Messages module is enabled** in Manage Modules
- [ ] **LT Mode is enabled** in module settings
- [ ] **[LT] icon is visible** in corner menu (or keybind set)
- [ ] **Guild Wars 2 is running** (windowed or borderless window mode)
- [ ] **Chat Focus** matches your GW2 keybind (Shift+Enter or Enter)
- [ ] **Chat Action** is set correctly (Send or Paste Only)
- [ ] **Chat Command** is appropriate for your use case
- [ ] **messages.txt file exists** at the correct location
- [ ] **File permissions allow** Blish HUD to read/write

If all checkboxes pass and it still doesn't work, seek help in the Blish HUD Discord!

---

**Remember**: Most issues are quick fixes! Check LT Mode first, then settings, then file permissions.
