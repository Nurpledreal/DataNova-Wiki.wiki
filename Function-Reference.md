
---

#### 📁 Function Reference


# 📘 Function Reference

### LoadProfile(player, defaultData)
Loads and merges player data. Uses retry and session lock.

### GetProfile(player)
Returns the loaded data table.

### Set(player, key, value)
Sets a top-level field in the profile.

**Notice:** The `Set()` function is **required** to mark the data as changed.  
Without calling `Set()`, changes will **not** be saved!


### OnUpdate(player, callback)
Triggers when data is updated via Set.

### SaveProfile(player)
Manually saves the profile.

### Wipe(userId)
Removes all saved data for testing/dev resets.
