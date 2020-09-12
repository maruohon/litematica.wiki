**Litematica's Rebuild mode for changing schematic blocks (= editing schematics) Quick Howto:**

To start, change to the Schematic Rebuild mode (Litematica menu bottom left button, or like normally Ctrl + scrolling while holding the "tool").
When you are finished, change out of the Schematic Rebuild mode, as otherwise if you try to place or break blocks intersecting the schematic you will just keep editing the schematic instead...

**- Change all identical blocks of one type to another type:**
1) Set a hotkey for `schematicRebuildReplaceAll`.
2) Hold that hotkey and right click on one of the blocks you want to replace, while holding the new block in your hand (also see tips at the bottom).

**- Change or remove or add individual blocks:**
1) To remove blocks, just punch them out like in creative mode.
2) To add blocks, just place them against other existing schematic blocks.
3) To change individual blocks or blocks in continuous lines, set a hotkey for `schematicRebuildReplaceDirection`, and then hold that key while right clicking on the old block with the new block.

**- Remove all identical blocks or fill all air spaces in the schematic with a given block:**
1) Set a hotkey for `schematicRebuildBreakPlaceAll`.
2) **To remove**: Hold that hotkey while punching out one of the blocks you want to remove all of.
3) **To fill**: Place the new block against an existing schematic block while holding that hotkey.
4) Similarly if you want to break or place blocks in continuous lines (along a single continuous line of identical blocks), then use the `schematicRebuildBreakPlaceDirection` hotkey while punching or placing the block.

**- Tips:**
* You can use the Render Layers to limit the range in which the blocks get added/removed/replaced.
* The block state that is used when right clicking is the state that would be normally placed in vanilla to the position where you click (in other words, the point at which you are looking at the existing schematic block matters for slabs and stairs, the side matters for logs etc.).
* You can also "store" block states from the world, by default by left Alt + middle clicking, and then you can do the Rebuild operation with an empty main hand to use that "stored" state. This allows using things like open trap doors or water logged blocks etc. (basically anything) that you can't do when just directly "placing" a block.
* The replacement currently always uses the exact full block state. There will be a "fuzzy replace" option later that allows you to replace a block type in any state with an (equivalent?) other block while keeping the properties (like stair orientations and connections when changing the stair type).
* If you want to keep the changes, save the schematic again from the Loaded Schematics list.
* **Don't override the original file** when saving, as there is a bug currently in the block handling that can corrupt the rebuilt schematic in certain cases when it's reloaded from file (depends on the number of unique block states before and after the Rebuild operation).
