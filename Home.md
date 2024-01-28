# TK-Lib

We are still working on documentation for TK-Lib. We hope to have something ready in the next few weeks. For the moment please check the function annotations.

## Importing TK-Lib

**JS**
```js
const Lib = global.exports["tk-lib"].GetLib();
const Logger = Lib.Functions.Logger("TK-Test", "Main");

Logger.log("Hello World with TK-Lib")
```

**LUA**
```lua
local Lib = exports["tk-lib"]:GetLib();
```

## Logger

**Available Methods**

```js
const Logger = Lib.Functions.Logger("TK-Test", "Demo")
Logger.log("Hello World with TK-Lib")
Logger.warn("Warning with TK-Lib")
Logger.error("Error Message with TK-Lib")
Logger.success("Success Message with TK-Lib")
Logger.alert("Alert with TK-Lib")
Logger.debug("Debug Only Mode with TK-Lib")
Logger.trace("Stack Trace with TK-Lib")
```

```lua
local Logger = Lib.Functions.Logger("TK-Test", "Demo")
Logger.log("Hello World with TK-Lib")
Logger.warn("Warning with TK-Lib")
Logger.error("Error Message with TK-Lib")
Logger.success("Success Message with TK-Lib")
Logger.alert("Alert with TK-Lib")
Logger.debug("Debug Only Mode with TK-Lib")
Logger.trace("Stack Trace with TK-Lib")
```