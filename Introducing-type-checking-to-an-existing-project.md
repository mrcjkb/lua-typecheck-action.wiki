Introducing type checking to an existing project can be tedious,
if the project has a lot of code that does not type check.
Especially if there exist a lot of open PRs that could become conflicted due to type check fixes.

Here are some suggested steps ([by @Amrock](https://github.com/nvim-neorg/neorg/pull/1161#issuecomment-1812089940) to make the migration easier:

- Put any code that does not type check in a global ignore file (e.g. using the [`workspace.ignoreDir` setting](https://github.com/LuaLS/lua-language-server/wiki/Settings#workspaceignoredir).
  Or, alternatively, add `---@diagnostic disable` to the top of each file.
- Fix and unignore modules/files one by one.

This way has almost no friction for finishing and merging existing PRs. 

> [!NOTE]
> If some friction is okay: the first step shouldn't put files into an ignore list if they're green initially.