# 📖 Command Reference Guide

All commands require the base permission: `shopguiaddon.admin`

---

### 🛠️ General Commands

#### `/sga help`
* **Description:** Shows the interactive help menu with all available subcommands.
* **Usage:** `/sga help`

#### `/sga reload`
* **Description:** Reloads the `config.yml`, `messages.yml`, and refreshes the internal shop cache for Tab-Completion.
* **Usage:** `/sga reload`

---

### 📂 Shop & Item Management

#### `/sga shopcreate [name]`
* **Description:** Generates a new `.yml` shop file in the ShopGUI+ shops folder with a basic template.
* **Example:** `/sga shopcreate ores`

#### `/sga shopremove [name]`
* **Description:** Permanently deletes the specified shop `.yml` file from the server.
* **Example:** `/sga shopremove old_test`

#### `/sga itemadd [shop] [slot] [buyPrice] [sellPrice]`
* **Description:** Adds the item currently in your main hand to the specified shop and slot.
* **Example:** `/sga itemadd vip 10 500.0 250.0`

#### `/sga itemremove [shop] [slot]`
* **Description:** Clears a specific slot within a shop file.
* **Example:** `/sga itemremove vip 10`

---

### 🎨 Visual & Menu Editing

#### `/sga edit [shop] [slot]`
* **Description:** Opens the Visual Price Editor GUI for the specified item.
* **Example:** `/sga edit tools 15`

#### `/sga link [shop] [slot] [material] [skin]`
* **Description:** Adds a shortcut to the main `/shop` menu.
* **Note:** Use `PLAYER_HEAD` as material to enable the optional `[skin]` (Base64) parameter.
* **Example:** `/sga link vip 20 DIAMOND_BLOCK`

#### `/sga replace [shop] [slot] [material] [skin]`
* **Description:** Overwrites an existing shortcut in the main menu.
* **Example:** `/sga replace vip 20 GOLD_BLOCK`

#### `/sga unlink [slot]`
* **Description:** Removes a shortcut from the main menu and restores the default filler.
* **Example:** `/sga unlink 20`

#### `/sga menu [slot] [name|lore] [text]`
* **Description:** Edits the display of a main menu icon. Use `;` to split lines in lore.
* **Example:** `/sga menu 20 lore &7Best shop;&eClick now!`

#### `/sga item [shop] [slot] [name|lore] [text]`
* **Description:** Edits the display of an item inside a shop.
* **Example:** `/sga item ores 10 name &b&lPure Diamond`
