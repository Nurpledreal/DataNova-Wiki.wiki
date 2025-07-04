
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
end)

game.Players.PlayerRemoving:Connect(function(player)
    DataNova:SaveProfile(player)
end)
