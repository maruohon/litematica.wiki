## Litematica's Edit Schematic mode for replacing, adding or removing schematic blocks

**Note:** The Edit Schematic mode was previously (and still is in some versions of the mod, for 1.17.0 or older) called Schematic Rebuild mode.

To start, change to the Edit Schematic mode (either using the button in the bottom left of the Litematica main menu `M`, or Ctrl + scrolling while holding the "tool item").

When you are finished, **change out of the Edit Schematic mode**, as otherwise if you try to place or break blocks intersecting the schematic you will just keep editing the schematic instead!

### Change all identical blocks of one type to another type
1) Set a hotkey for `schematicRebuildReplaceAll`.
2) Hold that hotkey and right click on one of the blocks you want to replace, while holding the new block in your hand.
3) Also see `Getting the correct block state` below for how to use blocks that you can't directly place in the correct state.

### Remove everything except one block from the schematic
1) Set a hotkey for `schematicRebuildBreakAllExcept`.
2) Hold that hotkey and punch one of the blocks you want to keep in the schematic. All other blocks will get removed.

### Add, remove or change individual blocks or blocks in lines/rows
1) To remove blocks, just punch them out like in creative mode.
2) To add blocks, just place them **against other existing schematic blocks**.
3) To change blocks in continuous lines/rows, set a hotkey for `schematicRebuildReplaceDirection`, and then hold that key while right clicking on the old block either holding the new block or with an empty main hand (see `Getting the correct block state`).
4) To remove blocks in continuous lines/rows, set a hotkey for `schematicRebuildBreakPlaceDirection`, and then hold that key while punching or placing the block.

### Remove all identical blocks from the schematic
1) Set a hotkey for `schematicRebuildBreakPlaceAll`.
2) Hold that hotkey while punching out one of the blocks in the schematic you want to remove all of.

### Fill all air spaces in the schematic with a given block
1) Set a hotkey for `schematicRebuildBreakPlaceAll`.
2) Hold the above hotkey and place the new block against an existing block in the schematic.

### About the `schematicRebuild*Direction` hotkeys
The 5-way overlay is like an arrow indicating in which direction the blocks in the schematic will get affected. The center region "points in" perpendicular to the surface. The operations only happen along that line of blocks for as long as there are identical block states in the schematic.

### Getting the correct block state
* When you are replacing blocks by right clicking with the new block/item, the block state that will be used depends on where you click in the schematic.
* The new block will be selected using the same rules as how blocks are placed in vanilla.
* For example to get a bottom slab, you must click on the bottom half of the side of a block, or on the top surface of a block. To get a top slab or stair, you must click on the top half of the side of the block, or on the bottom surface of the block.
* The confusing part may be that instead of placing the block next to what you are clicking in the schematic, the block will replace that block (and all other identical blocks if you are using the `schematicRebuildReplaceAll` hotkey).
* It's not possible to get the correct block state of all blocks like this, if the block you get from placing it normally is not the correct state. For example you can't get opened trap doors or any waterlogged blocks or fences with the correct connections etc. like this.
* You can use *any* block state such as waterlogged blocks or open trapdoors by "preparing it in the world" first:
  * First normally place the block in the world in the correct state (with any surrounding blocks etc. if it connects to neighbor blocks).
  * Then `Alt + middle click` (using the default hotkey assignments) while looking at that block to "store" that block state in the Edit Schematic mode.
  * You can then use an empty main hand in any of the edit operations to use that stored block state
  * The name of the stored block is shown on the tool HUD in the bottom left when you have an empty main hand and a block stored.

## Saving the edited schematic
* When you do any of these schematic edit operations, they only affect the copy of the schematic that is currently loaded to memory.
* The latest versions of the mod on 1.16.5+ (and in 1.12.2) have an indicator in the `Loaded Schematics` menu for edited, unsaved schematics.
* If you want to keep the changes, save the schematic again from the `Loaded Schematics` list, using the `Save to file` button.
* **Don't override the original file** when saving! Some (older) versions of the mod have a bug in the schematic block container handling that can corrupt the edited schematic in certain cases when it's reloaded from file (it depends on the number of unique block states in a given sub-region in the schematic before and after the edit operation).

## Other tips
* You can use the Render Layers to limit the range in which the blocks get added/removed/replaced. Only currently visible blocks are affected.
* If you make a mistake or want to otherwise revert all the changes to the edited schematic, click the `Reload` button in the `Loaded Schematics` list.
* The replacement currently always uses the exact full block state. There will be a "fuzzy replace" option later that allows you to replace a block type in any state with an (equivalent?) other block while keeping the properties (like stair orientations and connections when changing the stair type).
