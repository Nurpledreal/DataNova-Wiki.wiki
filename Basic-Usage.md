
---

#### 📁 Basic Usage


# ⚡ Basic Usage

```lua
local DataNova = require(game.ServerScriptService.DataNova)

game.Players.PlayerAdded:Connect(function(player)
    local data = DataNova:LoadProfile(player, {
        Stats = {Level = 1, XP = 0},
        Inventory = {},
        Settings = {Volume = 0.5}
    })

-- Register OnUpdate callback, its needed for the Set() function to succefully update
    DataNova:OnUpdate(player, function(updatedProfile)
        print(`[DataNova] `..player.Name..`'s profile was updated:`)
        print(updatedProfile)
    end)
end)

game.Players.PlayerRemoving:Connect(function(player)
    DataNova:SaveProfile(player)
end)
