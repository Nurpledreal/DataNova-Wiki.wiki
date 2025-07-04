# 🛡 Best Practices

- Always provide full `defaultData` when calling `LoadProfile`
- Don’t directly edit nested values, use `Set()`
- Call `SaveProfile()` in `PlayerRemoving`
- Never store Instances, objects, or references in the saved table
