# Infinite Yield

The best command line script for roblox

[![Discord](https://dcbadge.limes.pink/api/server/https://discord.gg/78ZuWSq)](https://discord.gg/78ZuWSq)

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/EdgeIY/infiniteyield/master/source"))()
```

 - 450+ commands
 - Open source
 - 8+ years of development (2018)
 - The code sucks

## Developers

**Creator:** [Edge](https://github.com/EdgeIY)

**Developers:**
- [Moon](https://github.com/LorekeeperZinnia)
- [Zwolf](https://github.com/luatsuki)
- [Sleaze](https://github.com/sleaze5)
- [Toon](https://github.com/Toon-arch)
- [Peyton](https://github.com/peyton2465)
- [ATP](https://github.com/ionizedparticle)

## Usage
You can learn how to use all the features of this script in [the wiki](https://github.com/EdgeIY/infiniteyield/wiki)!

## Contributing
~~There is no specific rules on contributing (as of now) just open a [pull request](https://github.com/EdgeIY/infiniteyield/pulls) and if it checks out we will merge it!~~

### To make a pull request:
1. Click the **Fork** button at the top right of this repository to create your own copy under your GitHub account.
2. In your fork, open the `source` file, click the edit (pencil) icon, and apply your changes.
3. Click **Commit changes...**, write a short, clear description of what you fixed or added, and save it to your fork.
4. Go back to the main `EdgeIY/infiniteyield` repository, click the **Pull requests** tab, and select **New pull request**. Click **compare across forks**, choose your fork as the head repository, and click **Create pull request**.

### Contribution Guidelines
1. **Keep PRs focused**: Avoid bundling too many unrelated changes into a single pull request. Keep each PR scoped to a specific fix or feature so it is easier to review.
2. **Avoid redundant `pcall`s and defensive nil-checks in commands**:
   `execCmd()` already wraps command execution in a `pcall`, so you do not need to add extra `pcall` blocks or early-return guard clauses inside `addcmd()`:
   ```lua
   -- Avoid this:
   local humanoid = speaker.Character and speaker.Character:FindFirstChildWhichIsA("Humanoid")
   if not humanoid then return end
   ```
   Do this instead:
   ```lua
   local humanoid = speaker.Character:FindFirstChildWhichIsA("Humanoid")
   ```
   *(Note: You should still use `pcall` inside asynchronous threads like `task.spawn()`, as those run outside of `execCmd()`'s `pcall`.)*
3. **Do not wrap helper functions in `pcall` either**:
   If an `addcmd()` callback calls a helper function defined outside of it, that execution is still covered by `execCmd()`'s `pcall`. Unless the helper is run asynchronously or explicitly handles fallback logic on failure, leave `pcall` out of it.
