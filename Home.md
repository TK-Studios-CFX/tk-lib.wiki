# TK-Lib

We are still working on documentation for TK-Lib. We hope to have something ready in the next few weeks. For the moment please check the function annotations.

## Importing TK-Lib

**JS**
```js
const Lib = global.exports["tk-lib"].GetLib();
const Logger = Lib.Functions.Logger("TK-Test", "Main");

Logger.success("Hello World with TK-Lib")
```

**LUA**
```lua
local Lib = exports["tk-lib"]:GetLib();
local Logger = Lib.Functions.Logger("n3-props", "Main")

Logger.success("Hello World with TK-Lib")
```