# TK-Lib

We are still working on documentation for TK-Lib. We hope to have something ready in the next few weeks. For the moment please check the function annotations.

***

## Importing TK-Lib

**JS**
```js
const Lib = global.exports["tk-lib"].GetLib();
```

**LUA**
```lua
local Lib = exports["tk-lib"]:GetLib();
```

***

## Logger

**JS**
```js
const Logger = Lib.Functions.Logger("TK-Test", "Demo");
Logger.log("Hello World with TK-Lib");
Logger.warn("Warning with TK-Lib");
Logger.error("Error Message with TK-Lib");
Logger.success("Success Message with TK-Lib");
Logger.alert("Alert with TK-Lib");
Logger.debug("Debug Only Mode with TK-Lib");
Logger.trace("Stack Trace with TK-Lib");
```

**LUA**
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

***

## Time

**JS**
```js
const Second = Lib.Time.Second; // 1 Second in MS
const Minute = Lib.Time.Minute; // 1 Minute in MS
const Hour = Lib.Time.Hour; // 1 Hour in MS
const Day = Lib.Time.Day; // 1 Day in MS
const Week = Lib.Time.Week; // 1 Week in MS
const Month = Lib.Time.Month; // 1 Month in MS
const Year = Lib.Time.Year; // 1 Year in MS

const CurrentEpoch = Lib.Time.GetEpoch(); // Current Epoch Time in MS
const FullReadableTime = Lib.Time.EpochToReadableDateString(CurrentEpoch); // Readable Date String (Full)
const ShortReadableTime = Lib.Time.EpochToShortDateString(CurrentEpoch); // DD/MM/YYYY Readable Date String (Short)
const ReadableDateTimeString = Lib.Time.EpochToReadableDateTimeString(CurrentEpoch); // Full Date + Time

const ReadableTimeString = Lib.Time.MSToReadableTimeString(Hour * 3); // 3h 0m 0s
```

**LUA**
```lua
local Second = Lib.Time.Second -- 1 Second in MS
local Minute = Lib.Time.Minute -- 1 Minute in MS
local Hour = Lib.Time.Hour -- 1 Hour in MS
local Day = Lib.Time.Day -- 1 Day in MS
local Week = Lib.Time.Week -- 1 Week in MS
local Month = Lib.Time.Month -- 1 Month in MS
local Year = Lib.Time.Year -- 1 Year in MS

local CurrentEpoch = Lib.Time.GetEpoch() -- Current Epoch Time in MS
local FullReadableTime = Lib.Time.EpochToReadableDateString(CurrentEpoch) -- Readable Date String (Full)
local ShortReadableTime = Lib.Time.EpochToShortDateString(CurrentEpoch) -- DD/MM/YYYY Readable Date String (Short)
local ReadableDateTimeString = Lib.Time.EpochToReadableDateTimeString(CurrentEpoch) -- Full Date + Time

local ReadableTimeString = Lib.Time.MSToReadableTimeString(Hour * 3) -- 3h 0m 0s
```

***

## Maths

**JS**
```js
let DummyArray = [ 1, 2, 3 ];

Lib.Maths.AverageArray(DummyArray); // 2
Lib.Maths.MinArray(DummyArray); // 1
Lib.Maths.MaxArray(DummyArray); // 3
```

**LUA**
```lua
local DummyArray = { 1, 2, 3 }

Lib.Maths.AverageArray(DummyArray) -- 2
Lib.Maths.MinArray(DummyArray) -- 1
Lib.Maths.MaxArray(DummyArray) -- 3
```

***

## Money

**JS**
```js
let source = 3;

let PlayerCash = Lib.Functions.GetMoney(3, 'cash'); // Get players 'cash'
Lib.Functions.SetMoney(3, 'cash', 100); // Set player's 'cash' to 100
Lib.Functions.AddMoney(3, 'bank', 150); // Gives player $150 'bank' money
let Success = Lib.Functions.RemoveMoney(3, 'bank', 150); // Removes $150 from player, returns false if player does not have enough money.
```

**LUA**
```lua
local source = 3

local PlayerCash = Lib.Functions.GetMoney(3, 'cash') -- Get players 'cash'
Lib.Functions.SetMoney(3, 'cash', 100) -- Set player's 'cash' to 100
Lib.Functions.AddMoney(3, 'bank', 150) -- Gives player $150 'bank' money
local Success = Lib.Functions.RemoveMoney(3, 'bank', 150) -- Removes $150 from player, returns false if player does not have enough money.
```

***

## Kicking Players

**JS**
```js
Lib.Functions.KickPlayer(3, 'Attempted Abuse'); // Kick Server ID 3 for 'Attempted Abuse'
```

**LUA**
```lua
Lib.Functions.KickPlayer(3, 'Attempted Abuse') -- Kick Server ID 3 for 'Attempted Abuse'
```