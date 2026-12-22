[Українська](Runtime-Entry-Points) · [Русский](RU-Runtime-Entry-Points) · [English](EN-Runtime-Entry-Points) · [Deutsch](DE-Runtime-Entry-Points) · [Français](FR-Runtime-Entry-Points) · [Italiano](IT-Runtime-Entry-Points) · [Español](ES-Runtime-Entry-Points) · [繁體中文](ZH-TW-Runtime-Entry-Points) · [日本語](JA-Runtime-Entry-Points) · [한국어](KO-Runtime-Entry-Points)

# Implementierung des Einstiegspunkts

<a name="entry-uo-alwaysrun"></a>

## UO.AlwaysRun

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public int @AlwaysRun() => (int)invoke("AlwaysRun", [])!;
public void @AlwaysRun(object? @enabled) => invoke("AlwaysRun", [@enabled]);
```

<a name="entry-uo-autobuy"></a>

## UO.AutoBuy

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public void @AutoBuy(object? @itemType, object? @itemColor, object? @quantity) => invoke("AutoBuy", [@itemType, @itemColor, @quantity]);
```

<a name="entry-uo-autobuydelay"></a>

## UO.AutoBuyDelay

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public int AutoBuyDelay() => (int)invoke("AutoBuyDelay", [])!;
public void AutoBuyDelay(int value) => invoke("AutoBuyDelay", [value]);
```

<a name="entry-uo-autobuyenabled"></a>

## UO.AutoBuyEnabled

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public bool AutoBuyEnabled() => Convert.ToInt32(invoke("AutoBuyEnabled", [])) != 0;
public void AutoBuyEnabled(bool value) => invoke("AutoBuyEnabled", [value]);
```

<a name="entry-uo-autobuyex"></a>

## UO.AutoBuyEx

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public void @AutoBuyEx(object? @itemType, object? @itemColor, object? @quantity, object? @price, object? @name) => invoke("AutoBuyEx", [@itemType, @itemColor, @quantity, @price, @name]);
```

<a name="entry-uo-autobuylists"></a>

## UO.AutoBuyLists

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public GameplayRuleList[] AutoBuyLists() => System.Text.Json.JsonSerializer.Deserialize((string)invoke("AutoBuyLists", [])!, GameplaySettingsJsonContext.Default.GameplayRuleListArray) ?? [];
public void AutoBuyLists(GameplayRuleList[] value) => invoke("AutoBuyLists", [System.Text.Json.JsonSerializer.Serialize(value, GameplaySettingsJsonContext.Default.GameplayRuleListArray)]);
```

<a name="entry-uo-autobuyrules"></a>

## UO.AutoBuyRules

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public GameplayItemRule[] AutoBuyRules() => System.Text.Json.JsonSerializer.Deserialize((string)invoke("AutoBuyRules", [])!, GameplaySettingsJsonContext.Default.GameplayItemRuleArray) ?? [];
public void AutoBuyRules(GameplayItemRule[] value) => invoke("AutoBuyRules", [System.Text.Json.JsonSerializer.Serialize(value, GameplaySettingsJsonContext.Default.GameplayItemRuleArray)]);
```

<a name="entry-uo-autoclosedoordelayms"></a>

## UO.AutoCloseDoorDelayMs

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public int AutoCloseDoorDelayMs() => (int)invoke("AutoCloseDoorDelayMs", [])!;
public void AutoCloseDoorDelayMs(int value) => invoke("AutoCloseDoorDelayMs", [value]);
```

<a name="entry-uo-autoclosedoors"></a>

## UO.AutoCloseDoors

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public bool AutoCloseDoors() => Convert.ToInt32(invoke("AutoCloseDoors", [])) != 0;
public void AutoCloseDoors(bool value) => invoke("AutoCloseDoors", [value]);
```

<a name="entry-uo-autolootbagserial"></a>

## UO.AutoLootBagSerial

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public uint AutoLootBagSerial() => unchecked((uint)(int)invoke("AutoLootBagSerial", [])!);
public void AutoLootBagSerial(uint value) => invoke("AutoLootBagSerial", [value]);
```

<a name="entry-uo-autolootdelay"></a>

## UO.AutoLootDelay

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public int AutoLootDelay() => (int)invoke("AutoLootDelay", [])!;
public void AutoLootDelay(int value) => invoke("AutoLootDelay", [value]);
```

<a name="entry-uo-autolootenabled"></a>

## UO.AutoLootEnabled

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public bool AutoLootEnabled() => Convert.ToInt32(invoke("AutoLootEnabled", [])) != 0;
public void AutoLootEnabled(bool value) => invoke("AutoLootEnabled", [value]);
```

<a name="entry-uo-autolootfromground"></a>

## UO.AutoLootFromGround

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public bool AutoLootFromGround() => Convert.ToInt32(invoke("AutoLootFromGround", [])) != 0;
public void AutoLootFromGround(bool value) => invoke("AutoLootFromGround", [value]);
```

<a name="entry-uo-autolootlists"></a>

## UO.AutoLootLists

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public GameplayRuleList[] AutoLootLists() => System.Text.Json.JsonSerializer.Deserialize((string)invoke("AutoLootLists", [])!, GameplaySettingsJsonContext.Default.GameplayRuleListArray) ?? [];
public void AutoLootLists(GameplayRuleList[] value) => invoke("AutoLootLists", [System.Text.Json.JsonSerializer.Serialize(value, GameplaySettingsJsonContext.Default.GameplayRuleListArray)]);
```

<a name="entry-uo-autolootrange"></a>

## UO.AutoLootRange

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public int AutoLootRange() => (int)invoke("AutoLootRange", [])!;
public void AutoLootRange(int value) => invoke("AutoLootRange", [value]);
```

<a name="entry-uo-autolootrules"></a>

## UO.AutoLootRules

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public GameplayItemRule[] AutoLootRules() => System.Text.Json.JsonSerializer.Deserialize((string)invoke("AutoLootRules", [])!, GameplaySettingsJsonContext.Default.GameplayItemRuleArray) ?? [];
public void AutoLootRules(GameplayItemRule[] value) => invoke("AutoLootRules", [System.Text.Json.JsonSerializer.Serialize(value, GameplaySettingsJsonContext.Default.GameplayItemRuleArray)]);
```

<a name="entry-uo-autonavigatearoundobstacles"></a>

## UO.AutoNavigateAroundObstacles

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public bool AutoNavigateAroundObstacles() => Convert.ToInt32(invoke("AutoNavigateAroundObstacles", [])) != 0;
public void AutoNavigateAroundObstacles(bool value) => invoke("AutoNavigateAroundObstacles", [value]);
```

<a name="entry-uo-autosell"></a>

## UO.AutoSell

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public void @AutoSell(object? @itemType, object? @itemColor, object? @quantity) => invoke("AutoSell", [@itemType, @itemColor, @quantity]);
```

<a name="entry-uo-autoselldelay"></a>

## UO.AutoSellDelay

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public int AutoSellDelay() => (int)invoke("AutoSellDelay", [])!;
public void AutoSellDelay(int value) => invoke("AutoSellDelay", [value]);
```

<a name="entry-uo-autosellenabled"></a>

## UO.AutoSellEnabled

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public bool AutoSellEnabled() => Convert.ToInt32(invoke("AutoSellEnabled", [])) != 0;
public void AutoSellEnabled(bool value) => invoke("AutoSellEnabled", [value]);
```

<a name="entry-uo-autoselllists"></a>

## UO.AutoSellLists

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public GameplayRuleList[] AutoSellLists() => System.Text.Json.JsonSerializer.Deserialize((string)invoke("AutoSellLists", [])!, GameplaySettingsJsonContext.Default.GameplayRuleListArray) ?? [];
public void AutoSellLists(GameplayRuleList[] value) => invoke("AutoSellLists", [System.Text.Json.JsonSerializer.Serialize(value, GameplaySettingsJsonContext.Default.GameplayRuleListArray)]);
```

<a name="entry-uo-autosellrules"></a>

## UO.AutoSellRules

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public GameplayItemRule[] AutoSellRules() => System.Text.Json.JsonSerializer.Deserialize((string)invoke("AutoSellRules", [])!, GameplaySettingsJsonContext.Default.GameplayItemRuleArray) ?? [];
public void AutoSellRules(GameplayItemRule[] value) => invoke("AutoSellRules", [System.Text.Json.JsonSerializer.Serialize(value, GameplaySettingsJsonContext.Default.GameplayItemRuleArray)]);
```

<a name="entry-uo-autoloadfile"></a>

## UO.AutoloadFile

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public string AutoloadFile() => (string)invoke("AutoloadFile", [])!;
public void AutoloadFile(string path) => invoke("AutoloadFile", [path]);
```

<a name="entry-uo-buy"></a>

## UO.Buy

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public void @Buy(object? @type) => invoke("Buy", [@type]);
public void @Buy(object? @type, object? @color) => invoke("Buy", [@type, @color]);
public void @Buy(object? @type, object? @color, object? @quantity) => invoke("Buy", [@type, @color, @quantity]);
public void @Buy(object? @type, object? @color, object? @quantity, object? @maxPrice) => invoke("Buy", [@type, @color, @quantity, @maxPrice]);
public void @Buy(object? @type, object? @color, object? @quantity, object? @maxPrice, object? @name) => invoke("Buy", [@type, @color, @quantity, @maxPrice, @name]);
```

<a name="entry-uo-clearshoplist"></a>

## UO.ClearShopList

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public void @ClearShopList() => invoke("ClearShopList", []);
```

<a name="entry-uo-commandprefix"></a>

## UO.CommandPrefix

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public string CommandPrefix() => (string)invoke("CommandPrefix", [])!;
public void CommandPrefix(string value) => invoke("CommandPrefix", [value]);
```

<a name="entry-uo-followaccuracyz"></a>

## UO.FollowAccuracyZ

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public int @FollowAccuracyZ() => (int)invoke("FollowAccuracyZ", [])!;
public int @FollowAccuracyZ(int @accuracyZ) => (int)invoke("FollowAccuracyZ", [@accuracyZ])!;
```

<a name="entry-uo-getautobuydelay"></a>

## UO.GetAutoBuyDelay

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public dynamic @GetAutoBuyDelay() => (dynamic)invoke("GetAutoBuyDelay", [])!;
```

<a name="entry-uo-getautoselldelay"></a>

## UO.GetAutoSellDelay

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public dynamic @GetAutoSellDelay() => (dynamic)invoke("GetAutoSellDelay", [])!;
```

<a name="entry-uo-hide"></a>

## UO.Hide

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public void @Hide() => invoke("Hide", []);
public void @Hide(object? @serial) => invoke("Hide", [@serial]);
public string @Hide(object? @type, object? @x, object? @y) => (string)invoke("Hide", [@type, @x, @y])!;
public string @Hide(object? @type, object? @x, object? @y, object? @z) => (string)invoke("Hide", [@type, @x, @y, @z])!;
```

<a name="entry-uo-ignoredistancecheck"></a>

## UO.IgnoreDistanceCheck

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public bool IgnoreDistanceCheck() => Convert.ToInt32(invoke("IgnoreDistanceCheck", [])) != 0;
public void IgnoreDistanceCheck(bool value) => invoke("IgnoreDistanceCheck", [value]);
```

<a name="entry-uo-ignorestaminacheck"></a>

## UO.IgnoreStaminaCheck

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public bool IgnoreStaminaCheck() => Convert.ToInt32(invoke("IgnoreStaminaCheck", [])) != 0;
public void IgnoreStaminaCheck(bool value) => invoke("IgnoreStaminaCheck", [value]);
```

<a name="entry-uo-info"></a>

## UO.Info

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public string @Info() => (string)invoke("Info", [])!;
public string @Info(object? @serial) => (string)invoke("Info", [@serial])!;
public string @Info(object? @type, object? @x = null, object? @y = null) => (string)invoke("Info", [@type, @x ?? -1, @y ?? -1])!;
public string @Info(object? @type, object? @x, object? @y, object? @z) => (string)invoke("Info", [@type, @x, @y, @z])!;
```

<a name="entry-uo-infocolor"></a>

## UO.InfoColor

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public string @InfoColor() => (string)invoke("InfoColor", [])!;
public string @InfoColor(object? @serial) => (string)invoke("InfoColor", [@serial])!;
```

<a name="entry-uo-infofindlist"></a>

## UO.InfoFindList

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public string @InfoFindList() => (string)invoke("InfoFindList", [])!;
```

<a name="entry-uo-infogump"></a>

## UO.InfoGump

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public string @InfoGump() => (string)invoke("InfoGump", [])!;
public string @InfoGump(object? @gump) => (string)invoke("InfoGump", [@gump])!;
```

<a name="entry-uo-infogumps"></a>

## UO.InfoGumps

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public string @InfoGumps() => (string)invoke("InfoGumps", [])!;
public string @InfoGumps(object? @gump) => (string)invoke("InfoGumps", [@gump])!;
```

<a name="entry-uo-infotile"></a>

## UO.InfoTile

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public string @InfoTile() => (string)invoke("InfoTile", [])!;
public string @InfoTile(object? @x) => (string)invoke("InfoTile", [@x])!;
public string @InfoTile(object? @x, object? @y) => (string)invoke("InfoTile", [@x, @y])!;
public string @InfoTile(object? @x, object? @y, object? @map) => (string)invoke("InfoTile", [@x, @y, @map])!;
public string @InfoTile(object? @type, object? @x, object? @y, object? @z) => (string)invoke("InfoTile", [@type, @x, @y, @z])!;
public string @InfoTile(object? @type, object? @x, object? @y, object? @z, object? @map) => (string)invoke("InfoTile", [@type, @x, @y, @z, @map])!;
```

<a name="entry-uo-keepgumpopen"></a>

## UO.KeepGumpOpen

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public void KeepGumpOpen() => invoke("KeepGumpOpen", []);
public void KeepGumpOpen(object selector) => invoke("KeepGumpOpen", [selector]);
public void KeepGumpOpen(object selector, bool enabled) => invoke("KeepGumpOpen", [selector, enabled]);
```

<a name="entry-uo-limitmove"></a>

## UO.LimitMove

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public int @LimitMove() => (int)invoke("LimitMove", [])!;
public int @LimitMove(object? @distance) => (int)invoke("LimitMove", [@distance])!;
```

<a name="entry-uo-obstaclelookahead"></a>

## UO.ObstacleLookAhead

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public int ObstacleLookAhead() => (int)invoke("ObstacleLookAhead", [])!;
public void ObstacleLookAhead(int value) => invoke("ObstacleLookAhead", [value]);
```

<a name="entry-uo-obstaclescandistance"></a>

## UO.ObstacleScanDistance

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public int ObstacleScanDistance() => (int)invoke("ObstacleScanDistance", [])!;
public void ObstacleScanDistance(int value) => invoke("ObstacleScanDistance", [value]);
```

<a name="entry-uo-pausescriptsondisconnect"></a>

## UO.PauseScriptsOnDisconnect

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public bool PauseScriptsOnDisconnect() => Convert.ToInt32(invoke("PauseScriptsOnDisconnect", [])) != 0;
public void PauseScriptsOnDisconnect(bool value) => invoke("PauseScriptsOnDisconnect", [value]);
```

<a name="entry-uo-sell"></a>

## UO.Sell

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public void @Sell(object? @type) => invoke("Sell", [@type]);
public void @Sell(object? @type, object? @color) => invoke("Sell", [@type, @color]);
public void @Sell(object? @type, object? @color, object? @quantity) => invoke("Sell", [@type, @color, @quantity]);
```

<a name="entry-uo-setautobuydelay"></a>

## UO.SetAutoBuyDelay

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public void @SetAutoBuyDelay(object? @value) => invoke("SetAutoBuyDelay", [@value]);
```

<a name="entry-uo-setautoselldelay"></a>

## UO.SetAutoSellDelay

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public void @SetAutoSellDelay(object? @value) => invoke("SetAutoSellDelay", [@value]);
```

<a name="entry-uo-singleprocedureexecution"></a>

## UO.SingleProcedureExecution

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public bool SingleProcedureExecution() => Convert.ToInt32(invoke("SingleProcedureExecution", [])) != 0;
public void SingleProcedureExecution(bool value) => invoke("SingleProcedureExecution", [value]);
```

<a name="entry-uo-singleprocedureperfile"></a>

## UO.SingleProcedurePerFile

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public bool SingleProcedurePerFile() => Convert.ToInt32(invoke("SingleProcedurePerFile", [])) != 0;
public void SingleProcedurePerFile(bool value) => invoke("SingleProcedurePerFile", [value]);
```

<a name="entry-uo-viewrange"></a>

## UO.ViewRange

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public int ViewRange() => (int)invoke("ViewRange", [])!;
public void ViewRange(int value) => invoke("ViewRange", [value]);
```

<a name="entry-uo-movecheckstamina"></a>

## UO.moveCheckStamina

Der Aufruf übergibt die Argumente an den registrierten Engine-Befehl.

`src/ClassicUO.CSharp/CSharpGameApi.Generated.cs`

```csharp
public dynamic @moveCheckStamina() => (dynamic)invoke("moveCheckStamina", [])!;
public dynamic @moveCheckStamina(object? @value) => (dynamic)invoke("moveCheckStamina", [@value])!;
```
