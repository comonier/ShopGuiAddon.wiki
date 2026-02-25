Welcome to the ShopGuiAddon wiki!

To test all commands!

# 1. Shop & Item Setup
/sga shopcreate test
/sga itemadd test 10 100 50
/sga edit test 10
/sga item test 10 name &aSpecial_Item
/sga item test 10 lore &7Line_1;&eLine_2

# 2. Main Menu Management
/sga link test 20 DIAMOND_BLOCK
/sga link test 20 GOLD_BLOCK
/sga replace test 20 GOLD_BLOCK
/sga menu 20 name &6&lVIP_Shop
/sga menu 20 lore &7Line_1;&eLine_2
/sga link test 21 PLAYER_HEAD [Base64]

# 3. Cleanup & Finalization
/sga unlink 20
/sga itemremove test 10
/sga shopremove test
/sga reload

# 4. GUI Internal Controls
GUI: Click Slot 26 (Toggle White to Black) -> Verify Decrease
GUI: Click Green Panes (Check Visor)
GUI: Click Slot 26 (Toggle Black to White) -> Verify Increase
GUI: Click Slot 53 (Reload ShopGUI+)