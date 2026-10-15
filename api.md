# APIs

Also see [[note]] for better understanding.

## Function Tags

These APIs are function tags. Add your functions into these tags.

---

The following data can be read from any function tags:

**Scoreboard:**

| Name | Explanation |
| --- | --- |
| `#max_block_count block-morph.structure` | The maximum number of blocks allowed in a structure. |
| `#center block-morph.structure` | Whether to move the structure center to the player's position. `1` = enabled, `0` = disabled. |

---

### `#block-morph:api/create/start`

Triggered when starting the creation of the structure, regardless of whether the targeted block is valid.

**Execution Context:**

| Context | Value |
| --- | --- |
| Executor | The player who creates the structure |
| Dimension | The player's current dimension |
| Position | The position of the player |
| Rotation | The rotation of the player |
| Anchor | feet |

---

### `#block-morph:api/create/loop`

Triggered during post-updates for valid blocks in the structure, immediately after processing the data, before removing the blocks. Each block update triggers this tag once. Invalid blocks will not respond.

**Execution Context:**

| Context | Value |
| --- | --- |
| Executor | Player (1st update) / Block displays or item displays (subsequent updates) |
| Dimension | The player's current dimension |
| Position | The position of the block |
| Rotation | The rotation of the player |
| Anchor | feet |

**Scoreboard:**

| Name | Explanation |
| --- | --- |
| `#block_count block-morph.structure` | The number of current blocks in the structure, including the current position. |
| `#tint block-morph.tint` | Whether the block will be an item display. |
| `#post block-morph.offset.x` | The X position, relative to the targeted block, stored as an integer scaled by 10. |
| `#post block-morph.offset.y` | The Y position, relative to the targeted block, stored as an integer scaled by 10. |
| `#post block-morph.offset.z` | The Z position, relative to the targeted block, stored as an integer scaled by 10. |

---

### `#block-morph:api/create/finish`

Triggered when finishing the creation of the structure. Will not trigger if the targeted block is invalid.

**Execution Context:**

| Context | Value |
| --- | --- |
| Executor | The player who creates the structure |
| Dimension | The player's current dimension |
| Position | The position of the player |
| Rotation | The rotation of the player |
| Anchor | feet |

**Scoreboard:**

| Name | Explanation |
| --- | --- |
| `#extent.x block-morph.structure` | The extent along the X axis, stored as an integer scaled by 10. |
| `#extent.y block-morph.structure` | The extent along the Y axis, stored as an integer scaled by 10. |
| `#extent.z block-morph.structure` | The extent along the Z axis, stored as an integer scaled by 10. |
| `#max_extent block-morph.structure` | The maximum of the X, Y, and Z extents, stored as an integer scaled by 10. |
| `#max.x block-morph.structure` | The maximum X position relative to the targeted block, stored as an integer scaled by 10. |
| `#min.x block-morph.structure` | The minimum X position relative to the targeted block, stored as an integer scaled by 10. |
| `#max.y block-morph.structure` | The maximum Y position relative to the targeted block, stored as an integer scaled by 10. |
| `#min.y block-morph.structure` | The minimum Y position relative to the targeted block, stored as an integer scaled by 10. |
| `#max.z block-morph.structure` | The maximum Z position relative to the targeted block, stored as an integer scaled by 10. |
| `#min.z block-morph.structure` | The minimum Z position relative to the targeted block, stored as an integer scaled by 10. |
| `#center.x block-morph.structure` | The X position of the structure center relative to the targeted block, stored as an integer scaled by 10. |
| `#center.y block-morph.structure` | The Y position of the structure center relative to the targeted block, stored as an integer scaled by 10. |
| `#center.z block-morph.structure` | The Z position of the structure center relative to the targeted block, stored as an integer scaled by 10. |
| `@s block-morph.align` | The horizontal alignment mode:<br> `0` — Center on both the X and Z axes.<br> `1` — Center on the Z axis only.<br> `2` — Center on the X axis only.<br> `3` — Do not center on either axis. |

---

### `#block-morph:api/blockify/start`

Triggered when starting to transform the structure into blocks.

**Execution Context:**

| Context | Value |
| --- | --- |
| Executor | The player who blockifies the structure |
| Dimension | The player's current dimension |
| Position | The position of the player |
| Rotation | The rotation of the player |
| Anchor | feet |

---

### `#block-morph:api/blockify/loop`

Triggered during blockifying the structure, before placing the blocks. Each block/item display triggers this tag once.

**Execution Context:**

| Context | Value |
| --- | --- |
| Executor | Block display or item display |
| Dimension | The root's current dimension |
| Position | The position of the root |
| Rotation | The rotation of the root |
| Anchor | feet |

**Scoreboard:**

| Name | Explanation |
| --- | --- |
| `#p block-morph.offset.x` | The X position relative to the structure center, stored as an integer scaled by 10. For item displays, add `5` to account for the `0.5` block-center offset. |
| `#p block-morph.offset.y` | The Y position relative to the structure center, stored as an integer scaled by 10. |
| `#p block-morph.offset.z` | The Z position relative to the structure center, stored as an integer scaled by 10. For item displays, add `5` to account for the `0.5` block-center offset. |

**Storage:**

`block-morph:tmp macro.block.block`: The block to be placed, in the form `block[block_state]{nbt}`.

---

### `#block-morph:api/blockify/finish`

Triggered when finishing blockifying the structure.

**Execution Context:**

| Context | Value |
| --- | --- |
| Executor | The player who creates the structure |
| Dimension | The player's current dimension |
| Position | The position of the player |
| Rotation | The rotation of the player |
| Anchor | feet |

## Block Tags

These APIs are block tags. Add new blocks into these tags.

### `#block-morph:structure_disallowed`

Blocks that are invalid in structures. Most of them are commmon in a normal world.

---

### `#block-morph:tinted`

Blocks that will transform into item displays instead of block displays.

Blocks that will use tinted models.

> Note: you still need to define an overridden item model dispatches for that block item. You can check Python scripts in the `resourcepack` branch.

## Predicates

These APIs are predicates. Call them directly as needed.

### `block-morph:is_in_morph`

Check whether the player is morphed.
