# Managing the /shop Menu

Linking shops to the main menu used to be a headache. Now it's a single command.

### 🛠️ Commands
* **Link a Shop:** `/sga link [shop] [slot] [material]`
* **Using Skins:** If you use `PLAYER_HEAD`, you can add a Base64 skin at the end:
  `/sga link test 10 PLAYER_HEAD [Base64_String]`
* **Unlinking:** To remove an icon and restore the default filler, use `/sga unlink [slot]`.

### 🎨 Visual Customization
You can change the name or lore of any main menu icon:
* `/sga menu [slot] name &6New Name`
* `/sga menu [slot] lore &7Line 1;&eLine 2` (Use `;` for new lines!)
