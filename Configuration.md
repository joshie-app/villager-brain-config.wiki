# Configuration

Villager Brain Config uses a **single JSON file** to define how villagers interact with the world
You can fully customize **block penalties**, **actions**, **profession-specific behavior**, and **avoidance zones**

The default config is already **heavily tuned** for both realism and performance

The config supports any modded blocks, tags, or villager professions

---

## File Location
- The config file is generated at:  
  `config/villager-brain-config.json`  
- Modify it with any text editor and reload/restart the server to apply changes

---
```yaml
villager-brain-config.json
├── walk_on_block_penalties
│   └── default
├── walk_through_block_penalties
│   └── default
├── actions_penalties
│   └── jump
├── professions
│   ├── minecraft:fisherman
│   │   ├── walk_on_block_penalties
│   │   └── walk_through_block_penalties
├── avoids
│   └── [ { block, radius, penalty } ]
```
---

## Key Sections

### 1. walk_on_block_penalties
Controls how costly it is for villagers to **step on** specific blocks

**Example from the default config:**
```json
"walk_on_block_penalties": {
  "minecraft:magma_block": -1.0,
  "minecraft:water": 32.0,
  "minecraft:farmland": 16.0,
  "minecraft:dirt_path": 0.0,
  "default": 4.0
}
```

**How it works**:
- `-1.0` → Block is completely avoided.  
- `0.0` → No penalty, preferred path.  
- `>0.0` → Higher cost, less likely to be chosen.  
- `"default"` → Fallback cost if block is not listed.

---

### 2. walk_through_block_penalties
Controls penalties for **moving through** blocks (e.g., grass, water, cobwebs)
Keep in mind, this only applies to the block that the villager's feet would walk through, or the one block above the floor

**Example:**
```json
"walk_through_block_penalties": {
  "minecraft:cobweb": 20.0,
  "minecraft:tall_grass": 8.0,
  "minecraft:water": 32.0,
  "minecraft:air": 0.0,
  "default": 0.0
}
```
---

### 3. actions_penalties
Defines costs for specific **actions**, such as jumping
As of right now, the only penalty is jumping. This is meant to make villagers prioritize stairs, but sometimes they just jump on the stairs anyway 

```json
"actions_penalties": {
  "jump": 10.0
}
```
---

### 4. professions
Each villager profession can **override** penalties and define **avoidance zones**

**Example (farmer):**
```json
{
  "minecraft:farmer": {
    "walk_on_block_penalties": {
      "minecraft:farmland": 0.0,
      "minecraft:water": 24.0
    },
    "avoids": [
      { "block": "minecraft:farmland", "radius": 1, "penalty": 32.0 }
    ]
  }
}
```

**Features per profession**:
- Own `walk_on_block_penalties` and `walk_through_block_penalties`
- Custom `actions_penalties`
- Nested `professions` for more overrides
- `avoids` arrays defining radius-based penalties for blocks

---

### 5. avoids
Defines **global avoidance zones** (applies to all villagers).

**Example:**
```json
{
  "avoids": [
    { 
      "block": "minecraft:lava",
      "radius": 5, 
      "penalty": -1.0 
    }
  ]
}
```

**How it works**:
- `block` → Target block to avoid
- `radius` → Distance around the block
- `penalty` → Cost when inside this zone (negative blocks paths completely)
Aim to avoid any radius above 4, because while it's optimized, the growth of the blocks that must be checked is quadratic, because it's the volume of a cylinder
---

## Tags and Defaults
- Supports **tags** (e.g., `#minecraft:wool`) to apply penalties to groups of blocks
  - Block tags or item tags
- Any block not listed uses the `"default"` value

---

## Summary of Default Behavior
- **Dangerous blocks** (`lava`, `fire`, `magma_block`) are **completely avoided**
- **Water** is very costly unless overridden by a profession (e.g., fisherman)
- **Paths and planks** are treated as neutral, preferred for movement
- **Professions** add personality (farmers love farmland, librarians dislike water, etc.)
- **Global avoids** prevent villagers from wandering into hazards

---

See [Examples](Examples) for real configurations