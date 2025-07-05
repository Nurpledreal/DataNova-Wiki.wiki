
# 📘 DataNova Function Reference

---

### `LoadProfile(player: Player, defaultData: table?) → table`

Loads and merges player data from DataStore. Uses a retry system and session locking to prevent cross-server conflicts.

**Parameters**
- `player` (`Player`): The player whose data is being loaded.
- `defaultData` (`table?`): Optional fallback data structure to merge with loaded data.

**Returns**
- `table`: The player's profile data.

**Example**
```lua
local profile = DataNova:LoadProfile(player, {Coins = 0, XP = 0})
```
---

### `GetProfile(player: Player) → table?`

Gets the currently loaded in-memory profile for a player.

**Parameters**
- `player` (`Player`): The player whose profile is being accessed.

**Returns**
- `table?`: The profile table if loaded, or nil.

**Example**
```lua
local profile = DataNova:GetProfile(player)
if profile then
	print(profile.Coins)
end
```
---

### `Set(player: Player, key: string, value: any)`

Sets a top-level key in the profile and triggers update callbacks.

**`⚠️ IMPORTANT: This function aswell as Add() and Subtract() must be used for changes to be saved.`**

**Parameters**
- `player` (`Player`)
- `key` (`string`): The key to update.
- `value` (`any`): The value to assign.

**Returns**
- `nil`

**Example**
```lua
DataNova:Set(player, "Coins", 100)
```
---

### `Add(player: Player, key: string, value: number)`

Increments a numeric field in the player's profile.

**Parameters**
- `player` (`Player`)
- `key` (`string`)
- `value` (`number`): Amount to add.

**Example**
```lua
DataNova:Add(player, "Coins", 10)
```
---

### `Subract(player: Player, key: string, value: number)`

Subtracts a number from a numeric field in the player's profile.

**Parameters**
- `player` (`Player`)
- `key` (`string`)
- `value` (`number`): Amount to subtract.

**Example**
```lua
DataNova:Subract(player, "Coins", 5)
```
---

### `SaveProfile(player: Player) → boolean`

Saves the player's profile to the DataStore manually.

**Parameters**
- `player` (`Player`): The player whose data should be saved.

**Returns**
- `boolean`: true if the save succeeded, false otherwise.

**Example**
```lua
if not DataNova:SaveProfile(player) then
	warn("Failed to save profile")
end
```
---

### `Wipe(userId: number) → boolean`

Permanently deletes a user’s saved data and removes session locks.

**Parameters**
- `userId` (`number`): The user's ID.

**Returns**
- `boolean`: true if wipe succeeded, false otherwise.

**Example**
```lua
DataNova:Wipe(123456789)
```