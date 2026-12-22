# UO commands 2

<a name="entry-api-uo-autobuy"></a>

<a name="entry-api-uo-autobuy-uo-autobuy"></a>
<a name="entry-api-uo-autobuy-uoautobuy"></a>
## UO.AutoBuy

[Entry-point implementation](EN-Runtime-Entry-Points#entry-uo-autobuy)

[Українська](UO-Topic-shops-vendors#uo-autobuy) · [English](EN-UO-Topic-shops-vendors#uo-autobuy) · [Русский](RU-UO-Topic-shops-vendors#uo-autobuy) · [Deutsch](DE-UO-Topic-shops-vendors#uo-autobuy) · [Français](FR-UO-Topic-shops-vendors#uo-autobuy) · [Italiano](IT-UO-Topic-shops-vendors#uo-autobuy) · [Español](ES-UO-Topic-shops-vendors#uo-autobuy) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-autobuy) · [日本語](JA-UO-Topic-shops-vendors#uo-autobuy) · [한국어](KO-UO-Topic-shops-vendors#uo-autobuy)

<a name="entry-api-uo-autobuy-c-signatures"></a>
### C# signatures

```csharp
void UO.AutoBuy(object? itemType, object? itemColor, object? quantity);
```

<a name="entry-api-uo-autobuy-purpose"></a>
### Purpose

Creates, updates or removes a rule in this execution’s default list. A new rule is enabled, but a disabled list is not automatically enabled. Graphical profile settings do not change.

<a name="entry-api-uo-autobuy-parameters"></a>
### Parameters

- `type` / `itemType` — Exact item graphic/type, 0…65535, not a serial.
- `color` / `itemColor` — -1 or 65535 means any color; 0 means uncolored. Use 0…65534 for an exact hue.
- `quantity` — A positive unit limit per offer, capped at 65535. Zero or a negative value removes the rule, unlike Amount=0 in the typed DTO. This is not a target backpack balance.

<a name="entry-api-uo-autobuy-return-value"></a>
### Return value

`void`. it does not confirm a server outcome.

<a name="entry-api-uo-autobuy-ownership"></a>
### Ownership

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

<a name="entry-api-uo-autobuy-actual-behavior"></a>
### Actual behavior

The controller processes an actual vendor offer received from the server, applies quantity/price limits and sends a buy/sell request. A getter does not open trading. Delay is scheduled after a request; it is not Wait and does not reschedule an existing deadline. Script automation ends when its run completes or is stopped. Keep the run active for the intended actions; a script that only configures rules and returns does not leave a background controller.

Script automation runs while its execution is active; completion or Stop removes its controller. In the example, 5000 is a wait in milliseconds during which you manually open the desired NPC offer. Configuring a rule neither opens trading nor confirms a transaction.

Rules from every enabled list (`Enabled=true`) are processed, independently of which list the GUI editor displays. The `default` list is preserved; orphaned list references are recovered as disabled lists.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="entry-api-uo-autobuy-standalone-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
UO.AutoBuy(0x0E21, -1, 10);
UO.Wait(5000);
```

```csharp
UO.AutoBuy(0x0E21, -1, 10);
UO.Wait(5000);
UO.AutoBuy(0x0E21, -1, 0);
```

<a name="entry-api-uo-autobuy-through-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,AutoBuy 0x0E21 -1 10
```

[Buying and selling: rule owners and vendor offers](EN-Shop-Lists)


<a name="entry-api-uo-autobuydelay"></a>

<a name="entry-api-uo-autobuydelay-uo-autobuydelay"></a>
<a name="entry-api-uo-autobuydelay-uoautobuydelay"></a>
## UO.AutoBuyDelay

[Entry-point implementation](EN-Runtime-Entry-Points#entry-uo-autobuydelay)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay)

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-signatures"></a>
<a name="entry-api-uo-autobuydelay-c-signatures"></a>
### C# signatures

```csharp
int UO.AutoBuyDelay();
void UO.AutoBuyDelay(int value);
```

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-purpose"></a>
<a name="entry-api-uo-autobuydelay-purpose"></a>
### Purpose

Read without arguments; change with one argument — automatic-buy delay.

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-parameters"></a>
<a name="entry-api-uo-autobuydelay-parameters"></a>
### Parameters

| Parameter | Type | Meaning |
| --- | --- | --- |
| `value` | `int` | automatic-buy delay. milliseconds. The value is clamped to 0…65535. |

No parameters. → getter.

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-returns"></a>
<a name="entry-api-uo-autobuydelay-return-value"></a>
### Return value

`int` — The current value; reading does not start an action. The setter returns void.

Default: `3`.

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-ownership"></a>
<a name="entry-api-uo-autobuydelay-ownership"></a>
### Ownership

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-behavior"></a>
<a name="entry-api-uo-autobuydelay-actual-behavior"></a>
### Actual behavior

The controller processes an actual vendor offer received from the server, applies quantity/price limits and sends a buy/sell request. A getter does not open trading. Delay is scheduled after a request; it is not Wait and does not reschedule an existing deadline. Script automation ends when its run completes or is stopped. Keep the run active for the intended actions; a script that only configures rules and returns does not leave a background controller.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-examples"></a>
<a name="entry-api-uo-autobuydelay-standalone-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
int current = UO.AutoBuyDelay();
UO.Print("AutoBuyDelay: " + current);
```

```csharp
UO.AutoBuyDelay(70000);
UO.Print("Effective buy delay: " + UO.GetAutoBuyDelay());
```

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-chat"></a>
<a name="entry-api-uo-autobuydelay-through-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,AutoBuyDelay
,AutoBuyDelay 250
```

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-related"></a>
<a name="entry-api-uo-autobuydelay-related-commands"></a>
### Related commands

[Execution state and gameplay settings](EN-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyRules](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [UO.AutoBuyLists](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuylists)


<a name="entry-api-uo-autobuyenabled"></a>

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled"></a>
<a name="entry-api-uo-autobuyenabled-uoautobuyenabled"></a>
## UO.AutoBuyEnabled

[Entry-point implementation](EN-Runtime-Entry-Points#entry-uo-autobuyenabled)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled)

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-signatures"></a>
<a name="entry-api-uo-autobuyenabled-c-signatures"></a>
### C# signatures

```csharp
bool UO.AutoBuyEnabled();
void UO.AutoBuyEnabled(bool value);
```

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-purpose"></a>
<a name="entry-api-uo-autobuyenabled-purpose"></a>
### Purpose

Read without arguments; change with one argument — automatic buying.

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-parameters"></a>
<a name="entry-api-uo-autobuyenabled-parameters"></a>
### Parameters

| Parameter | Type | Meaning |
| --- | --- | --- |
| `value` | `bool` | `true` enables the named policy; `false` disables it. |

No parameters. → getter.

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-returns"></a>
<a name="entry-api-uo-autobuyenabled-return-value"></a>
### Return value

`bool` — The current value; reading does not start an action. The setter returns void.

Default: `false`.

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-ownership"></a>
<a name="entry-api-uo-autobuyenabled-ownership"></a>
### Ownership

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-behavior"></a>
<a name="entry-api-uo-autobuyenabled-actual-behavior"></a>
### Actual behavior

The controller processes an actual vendor offer received from the server, applies quantity/price limits and sends a buy/sell request. A getter does not open trading. Delay is scheduled after a request; it is not Wait and does not reschedule an existing deadline. Script automation ends when its run completes or is stopped. Keep the run active for the intended actions; a script that only configures rules and returns does not leave a background controller.

`BadNewbieGameplayContexts → BackNewbieAutomationManager.TryAutoBuy`.

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-examples"></a>
<a name="entry-api-uo-autobuyenabled-standalone-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
bool current = UO.AutoBuyEnabled();
UO.Print("AutoBuyEnabled: " + current);
```

```csharp
UO.AutoBuyRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10, MaxPrice = 4 } });
UO.AutoBuyEnabled(true);
UO.Print("Buy automation is active for this run.");
UO.Wait(5000);
```

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-chat"></a>
<a name="entry-api-uo-autobuyenabled-through-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,AutoBuyEnabled
,AutoBuyEnabled true
```

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-related"></a>
<a name="entry-api-uo-autobuyenabled-related-commands"></a>
### Related commands

[Execution state and gameplay settings](EN-Script-Gameplay-Settings) · [UO.AutoBuyDelay](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [UO.AutoBuyLists](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuylists)


<a name="entry-api-uo-autobuyex"></a>

<a name="entry-api-uo-autobuyex-uo-autobuyex"></a>
<a name="entry-api-uo-autobuyex-uoautobuyex"></a>
## UO.AutoBuyEx

[Entry-point implementation](EN-Runtime-Entry-Points#entry-uo-autobuyex)

[Українська](UO-Topic-shops-vendors#uo-autobuyex) · [English](EN-UO-Topic-shops-vendors#uo-autobuyex) · [Русский](RU-UO-Topic-shops-vendors#uo-autobuyex) · [Deutsch](DE-UO-Topic-shops-vendors#uo-autobuyex) · [Français](FR-UO-Topic-shops-vendors#uo-autobuyex) · [Italiano](IT-UO-Topic-shops-vendors#uo-autobuyex) · [Español](ES-UO-Topic-shops-vendors#uo-autobuyex) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-autobuyex) · [日本語](JA-UO-Topic-shops-vendors#uo-autobuyex) · [한국어](KO-UO-Topic-shops-vendors#uo-autobuyex)

<a name="entry-api-uo-autobuyex-c-signatures"></a>
### C# signatures

```csharp
void UO.AutoBuyEx(object? itemType, object? itemColor, object? quantity, object? price, object? name);
```

<a name="entry-api-uo-autobuyex-purpose"></a>
### Purpose

Creates, updates or removes a rule in this execution’s default list. A new rule is enabled, but a disabled list is not automatically enabled. Graphical profile settings do not change.

<a name="entry-api-uo-autobuyex-parameters"></a>
### Parameters

- `type` / `itemType` — Exact item graphic/type, 0…65535, not a serial.
- `color` / `itemColor` — -1 or 65535 means any color; 0 means uncolored. Use 0…65534 for an exact hue.
- `quantity` — A positive unit limit per offer, capped at 65535. Zero or a negative value removes the rule, unlike Amount=0 in the typed DTO. This is not a target backpack balance.
- `maxPrice` / `price` — Maximum unit price in a vendor offer; 0 is unlimited. Unused for looting.
- `name` — Optional case-insensitive name substring; empty matches any name.

<a name="entry-api-uo-autobuyex-return-value"></a>
### Return value

`void`. it does not confirm a server outcome.

<a name="entry-api-uo-autobuyex-ownership"></a>
### Ownership

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

<a name="entry-api-uo-autobuyex-actual-behavior"></a>
### Actual behavior

The controller processes an actual vendor offer received from the server, applies quantity/price limits and sends a buy/sell request. A getter does not open trading. Delay is scheduled after a request; it is not Wait and does not reschedule an existing deadline. Script automation ends when its run completes or is stopped. Keep the run active for the intended actions; a script that only configures rules and returns does not leave a background controller.

Script automation runs while its execution is active; completion or Stop removes its controller. In the example, 5000 is a wait in milliseconds during which you manually open the desired NPC offer. Configuring a rule neither opens trading nor confirms a transaction.

Rules from every enabled list (`Enabled=true`) are processed, independently of which list the GUI editor displays. The `default` list is preserved; orphaned list references are recovered as disabled lists.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="entry-api-uo-autobuyex-standalone-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
UO.AutoBuyEx(0x0E21, -1, 10, 4, "");
UO.Wait(5000);
```

```csharp
UO.AutoBuyEx(0x0E21, 0, 5, 4, "bandage");
UO.Wait(5000);
UO.AutoBuyEx(0x0E21, 0, 0, 0, "");
```

<a name="entry-api-uo-autobuyex-through-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,AutoBuyEx 0x0E21 -1 10 4 ""
```

[Buying and selling: rule owners and vendor offers](EN-Shop-Lists)


<a name="entry-api-uo-autobuylists"></a>

<a name="entry-api-uo-autobuylists-uo-autobuylists"></a>
<a name="entry-api-uo-autobuylists-uoautobuylists"></a>
## UO.AutoBuyLists

[Entry-point implementation](EN-Runtime-Entry-Points#entry-uo-autobuylists)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuylists)

<a name="entry-api-uo-autobuylists-uo-autobuylists-signatures"></a>
<a name="entry-api-uo-autobuylists-c-signatures"></a>
### C# signatures

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.AutoBuyLists();
void UO.AutoBuyLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="entry-api-uo-autobuylists-uo-autobuylists-purpose"></a>
<a name="entry-api-uo-autobuylists-purpose"></a>
### Purpose

Read without arguments; change with one argument — buy-rule lists.

<a name="entry-api-uo-autobuylists-uo-autobuylists-parameters"></a>
<a name="entry-api-uo-autobuylists-parameters"></a>
### Parameters

| Parameter | Type | Meaning |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# uses a typed array: the getter returns a separate copy and the setter replaces the entire array. Editing a returned object alone does not change automation. Chat passes JSON with snake_case field names. |

No parameters. → getter.

<a name="entry-api-uo-autobuylists-uo-autobuylists-returns"></a>
<a name="entry-api-uo-autobuylists-return-value"></a>
### Return value

`GameplayRuleList[]` — C# uses a typed array: the getter returns a separate copy and the setter replaces the entire array. Editing a returned object alone does not change automation. Chat passes JSON with snake_case field names.

Default: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="entry-api-uo-autobuylists-uo-autobuylists-ownership"></a>
<a name="entry-api-uo-autobuylists-ownership"></a>
### Ownership

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="entry-api-uo-autobuylists-uo-autobuylists-behavior"></a>
<a name="entry-api-uo-autobuylists-actual-behavior"></a>
### Actual behavior

The controller processes an actual vendor offer received from the server, applies quantity/price limits and sends a buy/sell request. A getter does not open trading. Delay is scheduled after a request; it is not Wait and does not reschedule an existing deadline. Script automation ends when its run completes or is stopped. Keep the run active for the intended actions; a script that only configures rules and returns does not leave a background controller.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

Rules from every enabled list (`Enabled=true`) are processed, independently of which list the GUI editor displays. The `default` list is preserved; orphaned list references are recovered as disabled lists.

<a name="entry-api-uo-autobuylists-uo-autobuylists-fields"></a>
<a name="entry-api-uo-autobuylists-element-fields"></a>
### Element fields

| C# / JSON | Type | Meaning |
| --- | --- | --- |
| `Id` / `id` | `string` | List ID; initially default. |
| `Name` / `name` | `string` | Display label; this is not a name filter. |
| `Enabled` / `enabled` | `bool` | `true` enables the named policy; `false` disables it. |


<a name="entry-api-uo-autobuylists-uo-autobuylists-examples"></a>
<a name="entry-api-uo-autobuylists-standalone-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
foreach (var list in UO.AutoBuyLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.AutoBuyLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.AutoBuyLists().Length);
```

<a name="entry-api-uo-autobuylists-uo-autobuylists-chat"></a>
<a name="entry-api-uo-autobuylists-through-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,AutoBuyLists
,AutoBuyLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="entry-api-uo-autobuylists-uo-autobuylists-related"></a>
<a name="entry-api-uo-autobuylists-related-commands"></a>
### Related commands

[Execution state and gameplay settings](EN-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)


<a name="entry-api-uo-autobuyrules"></a>

<a name="entry-api-uo-autobuyrules-uo-autobuyrules"></a>
<a name="entry-api-uo-autobuyrules-uoautobuyrules"></a>
## UO.AutoBuyRules

[Entry-point implementation](EN-Runtime-Entry-Points#entry-uo-autobuyrules)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-signatures"></a>
<a name="entry-api-uo-autobuyrules-c-signatures"></a>
### C# signatures

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.AutoBuyRules();
void UO.AutoBuyRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-purpose"></a>
<a name="entry-api-uo-autobuyrules-purpose"></a>
### Purpose

Read without arguments; change with one argument — buy rules.

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-parameters"></a>
<a name="entry-api-uo-autobuyrules-parameters"></a>
### Parameters

| Parameter | Type | Meaning |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# uses a typed array: the getter returns a separate copy and the setter replaces the entire array. Editing a returned object alone does not change automation. Chat passes JSON with snake_case field names. |

No parameters. → getter.

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-returns"></a>
<a name="entry-api-uo-autobuyrules-return-value"></a>
### Return value

`GameplayItemRule[]` — C# uses a typed array: the getter returns a separate copy and the setter replaces the entire array. Editing a returned object alone does not change automation. Chat passes JSON with snake_case field names.

Default: `[]`.

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-ownership"></a>
<a name="entry-api-uo-autobuyrules-ownership"></a>
### Ownership

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-behavior"></a>
<a name="entry-api-uo-autobuyrules-actual-behavior"></a>
### Actual behavior

The controller processes an actual vendor offer received from the server, applies quantity/price limits and sends a buy/sell request. A getter does not open trading. Delay is scheduled after a request; it is not Wait and does not reschedule an existing deadline. Script automation ends when its run completes or is stopped. Keep the run active for the intended actions; a script that only configures rules and returns does not leave a background controller.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

Rules from every enabled list (`Enabled=true`) are processed, independently of which list the GUI editor displays. The `default` list is preserved; orphaned list references are recovered as disabled lists.

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-fields"></a>
<a name="entry-api-uo-autobuyrules-element-fields"></a>
### Element fields

| C# / JSON | Type | Meaning |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | List ID; initially default. |
| `Name` / `name` | `string` | Display label; this is not a name filter. |
| `Graphic` / `graphic` | `ushort` | Exact item graphic/type, 0…65535, not a serial. |
| `Hue` / `hue` | `ushort` | Exact color 0…65535 when AnyHue=false. |
| `AnyHue` / `any_hue` | `bool` | true accepts every color. |
| `Amount` / `amount` | `ushort` | 0 means the available full stack; otherwise a quantity limit. Vendor limits apply across matching lines of one rule in one offer. |
| `MaxPrice` / `max_price` | `uint` | Maximum unit price in a vendor offer; 0 is unlimited. Unused for looting. |
| `MatchName` / `match_name` | `string` | Optional case-insensitive name substring; empty matches any name. |
| `Enabled` / `enabled` | `bool` | The rule applies only when true and its list also has Enabled=true. |


<a name="entry-api-uo-autobuyrules-uo-autobuyrules-examples"></a>
<a name="entry-api-uo-autobuyrules-standalone-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.AutoBuyRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.AutoBuyRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10, MaxPrice = 4 }
});
UO.Print("Rules: " + UO.AutoBuyRules().Length);
```

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-chat"></a>
<a name="entry-api-uo-autobuyrules-through-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,AutoBuyRules
,AutoBuyRules '[{"list_id":"default","name":"Bandages","graphic":3617,"hue":0,"any_hue":true,"amount":10,"max_price":4,"match_name":"","enabled":true}]'
```

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-related"></a>
<a name="entry-api-uo-autobuyrules-related-commands"></a>
### Related commands

[Execution state and gameplay settings](EN-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyLists](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuylists)


<a name="entry-api-uo-autoclosedoordelayms"></a>

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms"></a>
<a name="entry-api-uo-autoclosedoordelayms-uoautoclosedoordelayms"></a>
## UO.AutoCloseDoorDelayMs

[Entry-point implementation](EN-Runtime-Entry-Points#entry-uo-autoclosedoordelayms)

[Українська](UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [English](EN-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Русский](RU-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Français](FR-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Italiano](IT-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Español](ES-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [日本語](JA-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [한국어](KO-UO-Topic-gameplay-settings#uo-autoclosedoordelayms)

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-signatures"></a>
<a name="entry-api-uo-autoclosedoordelayms-c-signatures"></a>
### C# signatures

```csharp
int UO.AutoCloseDoorDelayMs();
void UO.AutoCloseDoorDelayMs(int value);
```

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-purpose"></a>
<a name="entry-api-uo-autoclosedoordelayms-purpose"></a>
### Purpose

Read without arguments; change with one argument — door-close delay.

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-parameters"></a>
<a name="entry-api-uo-autoclosedoordelayms-parameters"></a>
### Parameters

| Parameter | Type | Meaning |
| --- | --- | --- |
| `value` | `int` | door-close delay. milliseconds. The value is clamped to 0…5000. |

No parameters. → getter.

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-returns"></a>
<a name="entry-api-uo-autoclosedoordelayms-return-value"></a>
### Return value

`int` — The current value; reading does not start an action. The setter returns void.

Default: `0`.

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-ownership"></a>
<a name="entry-api-uo-autoclosedoordelayms-ownership"></a>
### Ownership

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-behavior"></a>
<a name="entry-api-uo-autoclosedoordelayms-actual-behavior"></a>
### Actual behavior

The controller records a traversed door and its owner’s settings. Closing targets only an observed open door from a reachable position; Stop cancels pending actions. The delay does not change server rules.

`InjectionRuntimeState.AutoCloseDoorDelayMs → PendingAutoCloseDoor owner → PlayerMobile.TryCloseTrackedDoor`.

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-examples"></a>
<a name="entry-api-uo-autoclosedoordelayms-standalone-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
int current = UO.AutoCloseDoorDelayMs();
UO.Print("AutoCloseDoorDelayMs: " + current);
```

```csharp
UO.AutoCloseDoorDelayMs(7000);
int applied = UO.AutoCloseDoorDelayMs();
UO.Print("Clamped delay: " + applied);
```

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-chat"></a>
<a name="entry-api-uo-autoclosedoordelayms-through-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,AutoCloseDoorDelayMs
,AutoCloseDoorDelayMs 250
```

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-related"></a>
<a name="entry-api-uo-autoclosedoordelayms-related-commands"></a>
### Related commands

[Execution state and gameplay settings](EN-Script-Gameplay-Settings) · [UO.AutoCloseDoors](EN-UO-Topic-gameplay-settings#uo-autoclosedoors)


<a name="entry-api-uo-autoclosedoors"></a>

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors"></a>
<a name="entry-api-uo-autoclosedoors-uoautoclosedoors"></a>
## UO.AutoCloseDoors

[Entry-point implementation](EN-Runtime-Entry-Points#entry-uo-autoclosedoors)

[Українська](UO-Topic-gameplay-settings#uo-autoclosedoors) · [English](EN-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Русский](RU-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Français](FR-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Italiano](IT-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Español](ES-UO-Topic-gameplay-settings#uo-autoclosedoors) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-autoclosedoors) · [日本語](JA-UO-Topic-gameplay-settings#uo-autoclosedoors) · [한국어](KO-UO-Topic-gameplay-settings#uo-autoclosedoors)

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-signatures"></a>
<a name="entry-api-uo-autoclosedoors-c-signatures"></a>
### C# signatures

```csharp
bool UO.AutoCloseDoors();
void UO.AutoCloseDoors(bool value);
```

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-purpose"></a>
<a name="entry-api-uo-autoclosedoors-purpose"></a>
### Purpose

Read without arguments; change with one argument — closing doors behind the player.

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-parameters"></a>
<a name="entry-api-uo-autoclosedoors-parameters"></a>
### Parameters

| Parameter | Type | Meaning |
| --- | --- | --- |
| `value` | `bool` | `true` enables the named policy; `false` disables it. |

No parameters. → getter.

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-returns"></a>
<a name="entry-api-uo-autoclosedoors-return-value"></a>
### Return value

`bool` — The current value; reading does not start an action. The setter returns void.

Default: `false`.

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-ownership"></a>
<a name="entry-api-uo-autoclosedoors-ownership"></a>
### Ownership

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-behavior"></a>
<a name="entry-api-uo-autoclosedoors-actual-behavior"></a>
### Actual behavior

The controller records a traversed door and its owner’s settings. Closing targets only an observed open door from a reachable position; Stop cancels pending actions. The delay does not change server rules.

`PlayerMobile.TrackDoorForAutoClose / UpdateTrackedDoorMovement / TryCloseTrackedDoor`.

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-examples"></a>
<a name="entry-api-uo-autoclosedoors-standalone-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
bool current = UO.AutoCloseDoors();
UO.Print("AutoCloseDoors: " + current);
```

```csharp
UO.AutoCloseDoors(true);
UO.AutoCloseDoorDelayMs(250);
UO.Print("Doors close behind this script after " + UO.AutoCloseDoorDelayMs() + " ms.");
```

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-chat"></a>
<a name="entry-api-uo-autoclosedoors-through-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,AutoCloseDoors
,AutoCloseDoors true
```

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-related"></a>
<a name="entry-api-uo-autoclosedoors-related-commands"></a>
### Related commands

[Execution state and gameplay settings](EN-Script-Gameplay-Settings) · [UO.AutoCloseDoorDelayMs](EN-UO-Topic-gameplay-settings#uo-autoclosedoordelayms)


<a name="entry-api-uo-autolootbagserial"></a>

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial"></a>
<a name="entry-api-uo-autolootbagserial-uoautolootbagserial"></a>
## UO.AutoLootBagSerial

[Entry-point implementation](EN-Runtime-Entry-Points#entry-uo-autolootbagserial)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial)

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-signatures"></a>
<a name="entry-api-uo-autolootbagserial-c-signatures"></a>
### C# signatures

```csharp
uint UO.AutoLootBagSerial();
void UO.AutoLootBagSerial(uint value);
```

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-purpose"></a>
<a name="entry-api-uo-autolootbagserial-purpose"></a>
### Purpose

Read without arguments; change with one argument — loot destination bag.

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-parameters"></a>
<a name="entry-api-uo-autolootbagserial-parameters"></a>
### Parameters

| Parameter | Type | Meaning |
| --- | --- | --- |
| `value` | `uint` | A loaded container serial; `0` means the current backpack. Setting an unknown or unsuitable bag does not make it accessible. |

No parameters. → getter.

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-returns"></a>
<a name="entry-api-uo-autolootbagserial-return-value"></a>
### Return value

`uint` — The current value; reading does not start an action. The setter returns void.

Default: `0`.

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-ownership"></a>
<a name="entry-api-uo-autolootbagserial-ownership"></a>
### Ownership

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-behavior"></a>
<a name="entry-api-uo-autolootbagserial-actual-behavior"></a>
### Actual behavior

A separate session-tick controller checks already loaded items and enabled rules. It needs an accessible container/corpse or permitted ground looting and a suitable backpack. A getter does not fetch hidden contents; the server confirms movement. Script automation ends when its run completes or is stopped. Keep the run active for the intended actions; a script that only configures rules and returns does not leave a background controller.

`BackNewbieAutomationManager.ResolveLootBag → script pickup/drop request`.

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-examples"></a>
<a name="entry-api-uo-autolootbagserial-standalone-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
uint current = UO.AutoLootBagSerial();
UO.Print("AutoLootBagSerial: " + current);
```

```csharp
UO.AutoLootBagSerial(0u);
uint configuredBag = UO.AutoLootBagSerial();
UO.Print(configuredBag == 0 ? "Destination: current backpack" : "Bag: 0x" + configuredBag.ToString("X8"));
```

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-chat"></a>
<a name="entry-api-uo-autolootbagserial-through-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,AutoLootBagSerial
,AutoLootBagSerial 0u
```

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-related"></a>
<a name="entry-api-uo-autolootbagserial-related-commands"></a>
### Related commands

[Execution state and gameplay settings](EN-Script-Gameplay-Settings) · [UO.AutoLootEnabled](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)


<a name="entry-api-uo-autolootdelay"></a>

<a name="entry-api-uo-autolootdelay-uo-autolootdelay"></a>
<a name="entry-api-uo-autolootdelay-uoautolootdelay"></a>
## UO.AutoLootDelay

[Entry-point implementation](EN-Runtime-Entry-Points#entry-uo-autolootdelay)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay)

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-signatures"></a>
<a name="entry-api-uo-autolootdelay-c-signatures"></a>
### C# signatures

```csharp
int UO.AutoLootDelay();
void UO.AutoLootDelay(int value);
```

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-purpose"></a>
<a name="entry-api-uo-autolootdelay-purpose"></a>
### Purpose

Read without arguments; change with one argument — loot delay.

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-parameters"></a>
<a name="entry-api-uo-autolootdelay-parameters"></a>
### Parameters

| Parameter | Type | Meaning |
| --- | --- | --- |
| `value` | `int` | loot delay. milliseconds. The value is clamped to 0…10000. |

No parameters. → getter.

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-returns"></a>
<a name="entry-api-uo-autolootdelay-return-value"></a>
### Return value

`int` — The current value; reading does not start an action. The setter returns void.

Default: `600`.

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-ownership"></a>
<a name="entry-api-uo-autolootdelay-ownership"></a>
### Ownership

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-behavior"></a>
<a name="entry-api-uo-autolootdelay-actual-behavior"></a>
### Actual behavior

A separate session-tick controller checks already loaded items and enabled rules. It needs an accessible container/corpse or permitted ground looting and a suitable backpack. A getter does not fetch hidden contents; the server confirms movement. Script automation ends when its run completes or is stopped. Keep the run active for the intended actions; a script that only configures rules and returns does not leave a background controller.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-examples"></a>
<a name="entry-api-uo-autolootdelay-standalone-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
int current = UO.AutoLootDelay();
UO.Print("AutoLootDelay: " + current);
```

```csharp
UO.AutoLootDelay(750);
UO.Print("Applied: " + UO.AutoLootDelay());
```

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-chat"></a>
<a name="entry-api-uo-autolootdelay-through-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,AutoLootDelay
,AutoLootDelay 750
```

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-related"></a>
<a name="entry-api-uo-autolootdelay-related-commands"></a>
### Related commands

[Execution state and gameplay settings](EN-Script-Gameplay-Settings) · [UO.AutoLootEnabled](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootRules](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [UO.AutoLootLists](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootlists)


<a name="entry-api-uo-autolootenabled"></a>

<a name="entry-api-uo-autolootenabled-uo-autolootenabled"></a>
<a name="entry-api-uo-autolootenabled-uoautolootenabled"></a>
## UO.AutoLootEnabled

[Entry-point implementation](EN-Runtime-Entry-Points#entry-uo-autolootenabled)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled)

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-signatures"></a>
<a name="entry-api-uo-autolootenabled-c-signatures"></a>
### C# signatures

```csharp
bool UO.AutoLootEnabled();
void UO.AutoLootEnabled(bool value);
```

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-purpose"></a>
<a name="entry-api-uo-autolootenabled-purpose"></a>
### Purpose

Read without arguments; change with one argument — automatic looting.

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-parameters"></a>
<a name="entry-api-uo-autolootenabled-parameters"></a>
### Parameters

| Parameter | Type | Meaning |
| --- | --- | --- |
| `value` | `bool` | `true` enables the named policy; `false` disables it. |

No parameters. → getter.

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-returns"></a>
<a name="entry-api-uo-autolootenabled-return-value"></a>
### Return value

`bool` — The current value; reading does not start an action. The setter returns void.

Default: `false`.

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-ownership"></a>
<a name="entry-api-uo-autolootenabled-ownership"></a>
### Ownership

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-behavior"></a>
<a name="entry-api-uo-autolootenabled-actual-behavior"></a>
### Actual behavior

A separate session-tick controller checks already loaded items and enabled rules. It needs an accessible container/corpse or permitted ground looting and a suitable backpack. A getter does not fetch hidden contents; the server confirms movement. Script automation ends when its run completes or is stopped. Keep the run active for the intended actions; a script that only configures rules and returns does not leave a background controller.

`BadNewbieGameplayContexts → BackNewbieAutomationManager.Update`.

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-examples"></a>
<a name="entry-api-uo-autolootenabled-standalone-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
bool current = UO.AutoLootEnabled();
UO.Print("AutoLootEnabled: " + current);
```

```csharp
UO.AutoLootRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Gold", Graphic = 0x0EED, AnyHue = true, Amount = 0 } });
UO.AutoLootEnabled(true);
UO.Print("Loot automation is active for this run.");
UO.Wait(5000);
```

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-chat"></a>
<a name="entry-api-uo-autolootenabled-through-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,AutoLootEnabled
,AutoLootEnabled true
```

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-related"></a>
<a name="entry-api-uo-autolootenabled-related-commands"></a>
### Related commands

[Execution state and gameplay settings](EN-Script-Gameplay-Settings) · [UO.AutoLootDelay](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [UO.AutoLootLists](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootlists)


<a name="entry-api-uo-autolootfromground"></a>

<a name="entry-api-uo-autolootfromground-uo-autolootfromground"></a>
<a name="entry-api-uo-autolootfromground-uoautolootfromground"></a>
## UO.AutoLootFromGround

[Entry-point implementation](EN-Runtime-Entry-Points#entry-uo-autolootfromground)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground)

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-signatures"></a>
<a name="entry-api-uo-autolootfromground-c-signatures"></a>
### C# signatures

```csharp
bool UO.AutoLootFromGround();
void UO.AutoLootFromGround(bool value);
```

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-purpose"></a>
<a name="entry-api-uo-autolootfromground-purpose"></a>
### Purpose

Read without arguments; change with one argument — looting from the ground.

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-parameters"></a>
<a name="entry-api-uo-autolootfromground-parameters"></a>
### Parameters

| Parameter | Type | Meaning |
| --- | --- | --- |
| `value` | `bool` | `true` enables the named policy; `false` disables it. |

No parameters. → getter.

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-returns"></a>
<a name="entry-api-uo-autolootfromground-return-value"></a>
### Return value

`bool` — The current value; reading does not start an action. The setter returns void.

Default: `false`.

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-ownership"></a>
<a name="entry-api-uo-autolootfromground-ownership"></a>
### Ownership

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-behavior"></a>
<a name="entry-api-uo-autolootfromground-actual-behavior"></a>
### Actual behavior

A separate session-tick controller checks already loaded items and enabled rules. It needs an accessible container/corpse or permitted ground looting and a suitable backpack. A getter does not fetch hidden contents; the server confirms movement. Script automation ends when its run completes or is stopped. Keep the run active for the intended actions; a script that only configures rules and returns does not leave a background controller.

`BackNewbieAutomationManager.IsLootSourceAllowed`.

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-examples"></a>
<a name="entry-api-uo-autolootfromground-standalone-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
bool current = UO.AutoLootFromGround();
UO.Print("AutoLootFromGround: " + current);
```

```csharp
UO.AutoLootFromGround(true);
UO.AutoLootRange(2);
UO.Print("Ground sources: " + UO.AutoLootFromGround());
```

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-chat"></a>
<a name="entry-api-uo-autolootfromground-through-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,AutoLootFromGround
,AutoLootFromGround true
```

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-related"></a>
<a name="entry-api-uo-autolootfromground-related-commands"></a>
### Related commands

[Execution state and gameplay settings](EN-Script-Gameplay-Settings) · [UO.AutoLootEnabled](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)


<a name="entry-api-uo-autolootlists"></a>

<a name="entry-api-uo-autolootlists-uo-autolootlists"></a>
<a name="entry-api-uo-autolootlists-uoautolootlists"></a>
## UO.AutoLootLists

[Entry-point implementation](EN-Runtime-Entry-Points#entry-uo-autolootlists)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootlists)

<a name="entry-api-uo-autolootlists-uo-autolootlists-signatures"></a>
<a name="entry-api-uo-autolootlists-c-signatures"></a>
### C# signatures

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.AutoLootLists();
void UO.AutoLootLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="entry-api-uo-autolootlists-uo-autolootlists-purpose"></a>
<a name="entry-api-uo-autolootlists-purpose"></a>
### Purpose

Read without arguments; change with one argument — loot-rule lists.

<a name="entry-api-uo-autolootlists-uo-autolootlists-parameters"></a>
<a name="entry-api-uo-autolootlists-parameters"></a>
### Parameters

| Parameter | Type | Meaning |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# uses a typed array: the getter returns a separate copy and the setter replaces the entire array. Editing a returned object alone does not change automation. Chat passes JSON with snake_case field names. |

No parameters. → getter.

<a name="entry-api-uo-autolootlists-uo-autolootlists-returns"></a>
<a name="entry-api-uo-autolootlists-return-value"></a>
### Return value

`GameplayRuleList[]` — C# uses a typed array: the getter returns a separate copy and the setter replaces the entire array. Editing a returned object alone does not change automation. Chat passes JSON with snake_case field names.

Default: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="entry-api-uo-autolootlists-uo-autolootlists-ownership"></a>
<a name="entry-api-uo-autolootlists-ownership"></a>
### Ownership

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="entry-api-uo-autolootlists-uo-autolootlists-behavior"></a>
<a name="entry-api-uo-autolootlists-actual-behavior"></a>
### Actual behavior

A separate session-tick controller checks already loaded items and enabled rules. It needs an accessible container/corpse or permitted ground looting and a suitable backpack. A getter does not fetch hidden contents; the server confirms movement. Script automation ends when its run completes or is stopped. Keep the run active for the intended actions; a script that only configures rules and returns does not leave a background controller.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

Rules from every enabled list (`Enabled=true`) are processed, independently of which list the GUI editor displays. The `default` list is preserved; orphaned list references are recovered as disabled lists.

<a name="entry-api-uo-autolootlists-uo-autolootlists-fields"></a>
<a name="entry-api-uo-autolootlists-element-fields"></a>
### Element fields

| C# / JSON | Type | Meaning |
| --- | --- | --- |
| `Id` / `id` | `string` | List ID; initially default. |
| `Name` / `name` | `string` | Display label; this is not a name filter. |
| `Enabled` / `enabled` | `bool` | `true` enables the named policy; `false` disables it. |


<a name="entry-api-uo-autolootlists-uo-autolootlists-examples"></a>
<a name="entry-api-uo-autolootlists-standalone-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
foreach (var list in UO.AutoLootLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.AutoLootLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.AutoLootLists().Length);
```

<a name="entry-api-uo-autolootlists-uo-autolootlists-chat"></a>
<a name="entry-api-uo-autolootlists-through-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,AutoLootLists
,AutoLootLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="entry-api-uo-autolootlists-uo-autolootlists-related"></a>
<a name="entry-api-uo-autolootlists-related-commands"></a>
### Related commands

[Execution state and gameplay settings](EN-Script-Gameplay-Settings) · [UO.AutoLootEnabled](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)


<a name="entry-api-uo-autolootrange"></a>

<a name="entry-api-uo-autolootrange-uo-autolootrange"></a>
<a name="entry-api-uo-autolootrange-uoautolootrange"></a>
## UO.AutoLootRange

[Entry-point implementation](EN-Runtime-Entry-Points#entry-uo-autolootrange)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootrange)

<a name="entry-api-uo-autolootrange-uo-autolootrange-signatures"></a>
<a name="entry-api-uo-autolootrange-c-signatures"></a>
### C# signatures

```csharp
int UO.AutoLootRange();
void UO.AutoLootRange(int value);
```

<a name="entry-api-uo-autolootrange-uo-autolootrange-purpose"></a>
<a name="entry-api-uo-autolootrange-purpose"></a>
### Purpose

Read without arguments; change with one argument — loot radius.

<a name="entry-api-uo-autolootrange-uo-autolootrange-parameters"></a>
<a name="entry-api-uo-autolootrange-parameters"></a>
### Parameters

| Parameter | Type | Meaning |
| --- | --- | --- |
| `value` | `int` | loot radius. world tiles. The value is clamped to 0…30. |

No parameters. → getter.

<a name="entry-api-uo-autolootrange-uo-autolootrange-returns"></a>
<a name="entry-api-uo-autolootrange-return-value"></a>
### Return value

`int` — The current value; reading does not start an action. The setter returns void.

Default: `2`.

<a name="entry-api-uo-autolootrange-uo-autolootrange-ownership"></a>
<a name="entry-api-uo-autolootrange-ownership"></a>
### Ownership

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="entry-api-uo-autolootrange-uo-autolootrange-behavior"></a>
<a name="entry-api-uo-autolootrange-actual-behavior"></a>
### Actual behavior

A separate session-tick controller checks already loaded items and enabled rules. It needs an accessible container/corpse or permitted ground looting and a suitable backpack. A getter does not fetch hidden contents; the server confirms movement. Script automation ends when its run completes or is stopped. Keep the run active for the intended actions; a script that only configures rules and returns does not leave a background controller.

`BackNewbieAutomationManager.IsLootSourceAllowed`.

<a name="entry-api-uo-autolootrange-uo-autolootrange-examples"></a>
<a name="entry-api-uo-autolootrange-standalone-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
int current = UO.AutoLootRange();
UO.Print("AutoLootRange: " + current);
```

```csharp
UO.AutoLootRange(3);
UO.Print("Applied: " + UO.AutoLootRange());
```

<a name="entry-api-uo-autolootrange-uo-autolootrange-chat"></a>
<a name="entry-api-uo-autolootrange-through-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,AutoLootRange
,AutoLootRange 3
```

<a name="entry-api-uo-autolootrange-uo-autolootrange-related"></a>
<a name="entry-api-uo-autolootrange-related-commands"></a>
### Related commands

[Execution state and gameplay settings](EN-Script-Gameplay-Settings) · [UO.AutoLootEnabled](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)


<a name="entry-api-uo-autolootrules"></a>

<a name="entry-api-uo-autolootrules-uo-autolootrules"></a>
<a name="entry-api-uo-autolootrules-uoautolootrules"></a>
## UO.AutoLootRules

[Entry-point implementation](EN-Runtime-Entry-Points#entry-uo-autolootrules)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)

<a name="entry-api-uo-autolootrules-uo-autolootrules-signatures"></a>
<a name="entry-api-uo-autolootrules-c-signatures"></a>
### C# signatures

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.AutoLootRules();
void UO.AutoLootRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="entry-api-uo-autolootrules-uo-autolootrules-purpose"></a>
<a name="entry-api-uo-autolootrules-purpose"></a>
### Purpose

Read without arguments; change with one argument — loot rules.

<a name="entry-api-uo-autolootrules-uo-autolootrules-parameters"></a>
<a name="entry-api-uo-autolootrules-parameters"></a>
### Parameters

| Parameter | Type | Meaning |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# uses a typed array: the getter returns a separate copy and the setter replaces the entire array. Editing a returned object alone does not change automation. Chat passes JSON with snake_case field names. |

No parameters. → getter.

<a name="entry-api-uo-autolootrules-uo-autolootrules-returns"></a>
<a name="entry-api-uo-autolootrules-return-value"></a>
### Return value

`GameplayItemRule[]` — C# uses a typed array: the getter returns a separate copy and the setter replaces the entire array. Editing a returned object alone does not change automation. Chat passes JSON with snake_case field names.

Default: `[]`.

<a name="entry-api-uo-autolootrules-uo-autolootrules-ownership"></a>
<a name="entry-api-uo-autolootrules-ownership"></a>
### Ownership

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="entry-api-uo-autolootrules-uo-autolootrules-behavior"></a>
<a name="entry-api-uo-autolootrules-actual-behavior"></a>
### Actual behavior

A separate session-tick controller checks already loaded items and enabled rules. It needs an accessible container/corpse or permitted ground looting and a suitable backpack. A getter does not fetch hidden contents; the server confirms movement. Script automation ends when its run completes or is stopped. Keep the run active for the intended actions; a script that only configures rules and returns does not leave a background controller.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

Rules from every enabled list (`Enabled=true`) are processed, independently of which list the GUI editor displays. The `default` list is preserved; orphaned list references are recovered as disabled lists.

<a name="entry-api-uo-autolootrules-uo-autolootrules-fields"></a>
<a name="entry-api-uo-autolootrules-element-fields"></a>
### Element fields

| C# / JSON | Type | Meaning |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | List ID; initially default. |
| `Name` / `name` | `string` | Display label; this is not a name filter. |
| `Graphic` / `graphic` | `ushort` | Exact item graphic/type, 0…65535, not a serial. |
| `Hue` / `hue` | `ushort` | Exact color 0…65535 when AnyHue=false. |
| `AnyHue` / `any_hue` | `bool` | true accepts every color. |
| `Amount` / `amount` | `ushort` | 0 means the available full stack; otherwise a quantity limit. Vendor limits apply across matching lines of one rule in one offer. |
| `MaxPrice` / `max_price` | `uint` | Maximum unit price in a vendor offer; 0 is unlimited. Unused for looting. |
| `MatchName` / `match_name` | `string` | Optional case-insensitive name substring; empty matches any name. |
| `Enabled` / `enabled` | `bool` | The rule applies only when true and its list also has Enabled=true. |


<a name="entry-api-uo-autolootrules-uo-autolootrules-examples"></a>
<a name="entry-api-uo-autolootrules-standalone-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.AutoLootRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.AutoLootRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Gold", Graphic = 0x0EED, AnyHue = true, Amount = 0 }
});
UO.Print("Rules: " + UO.AutoLootRules().Length);
```

<a name="entry-api-uo-autolootrules-uo-autolootrules-chat"></a>
<a name="entry-api-uo-autolootrules-through-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,AutoLootRules
,AutoLootRules '[{"list_id":"default","name":"Gold","graphic":3821,"hue":0,"any_hue":true,"amount":0,"max_price":0,"match_name":"","enabled":true}]'
```

<a name="entry-api-uo-autolootrules-uo-autolootrules-related"></a>
<a name="entry-api-uo-autolootrules-related-commands"></a>
### Related commands

[Execution state and gameplay settings](EN-Script-Gameplay-Settings) · [UO.AutoLootEnabled](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootLists](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootlists)


<a name="entry-api-uo-automenu"></a>

[Українська](UO-Commands-02#entry-api-uo-automenu) · [Русский](RU-UO-Commands-02#entry-api-uo-automenu) · [English](EN-UO-Commands-02#entry-api-uo-automenu) · [Deutsch](DE-UO-Commands-02#entry-api-uo-automenu) · [Français](FR-UO-Commands-02#entry-api-uo-automenu) · [Italiano](IT-UO-Commands-02#entry-api-uo-automenu) · [Español](ES-UO-Commands-02#entry-api-uo-automenu) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-automenu) · [日本語](JA-UO-Commands-02#entry-api-uo-automenu) · [한국어](KO-UO-Commands-02#entry-api-uo-automenu)

<a name="entry-api-uo-automenu-uoautomenu"></a>
## UO.AutoMenu

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-automenu-c-signatures"></a>
### C# signatures

```csharp
void UO.AutoMenu(object? prompt, object? choice);
```

On update, the client looks for an open menu containing `prompt` in its title and an item containing `choice`, ignoring case. After replying, the rule can match again while its owner remains active or until explicit cancellation.

<a name="entry-api-uo-automenu-parameters"></a>
### Parameters

- `prompt` — substring of the server menu title.
- `choice` — substring of the menu item signature.

<a name="entry-api-uo-automenu-return-value"></a>
### Return value

`void`. The call only registers a hook and does not report whether the menu was found or whether the item was successfully selected.

<a name="entry-api-uo-automenu-behavior"></a>
### Behavior

- On update, the client looks for an open menu containing `prompt` in its title and an item containing `choice`, ignoring case. After replying, the rule can match again while its owner remains active or until explicit cancellation.


<!-- MENU-HOOK-OWNER-LIFETIME -->
<a name="entry-api-uo-automenu-autoanswer-lifetime"></a>
### Autoanswer lifetime

A script-created rule belongs to that execution and the current named background invocation. Stop, normal completion or an unhandled exception of its owner automatically expires that owner’s rules.

`UO.WaitMenu` consumes each rule after a successful selection. `UO.AutoMenu` and the two-argument `UO.VendorMenu` can reply repeatedly only while their owner is active. “Persistent” means repeatable within that lifetime.

Stopping a background invocation preserves the main procedure’s rules, other scripts’ rules and manual console settings. `UO.CancelMenu()` remains an explicit clear of all autoanswers in this client; do not add it to `finally` for owner cleanup.

`UO.MenuHookPresent()` removes expired registrations and returns `1` if this client has any active rule from any owner, otherwise `0`.

In examples that register a rule, `UO.Wait(10000)` keeps its owner active during a 10-second wait. This does not open a menu: open the appropriate game object during that time. Any unused rule expires when its owner finishes.

<!-- END-MENU-HOOK-OWNER-LIFETIME -->

<a name="entry-api-uo-automenu-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-automenu-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.AutoMenu");
UO.AutoMenu("Choose material", "Copper");
// Keep the owner active while waiting for the menu.
UO.Wait(10000);
```

<a name="entry-api-uo-automenu-1-wait-for-a-menu-with-the-title-choose-material-and-select-the-item-with-the-text-copper---direct-script"></a>
#### 1. Wait for a menu with the title "Choose material" and select the item with the text "Copper". - direct script

**Parameters and execution flow:**

- Wait for a menu with the title "Choose material" and select the item with the text "Copper".

```csharp
UO.AutoMenu("Choose material", "Copper");
// Keep the owner active while waiting for the menu.
UO.Wait(10000);
```

<a name="entry-api-uo-automenu-2-substrings-are-compared-case-insensitively-hook-also-affects-subsequent-matched-menus---script-function"></a>
#### 2. Substrings are compared case-insensitively; hook also affects subsequent matched menus. - script function

**Parameters and execution flow:**

- Substrings are compared case-insensitively; hook also affects subsequent matched menus.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var menuCaption = "choose color";
    var itemCaption = "blue";
    UO.AutoMenu(menuCaption, itemCaption);
    // Keep the owner active while waiting for the menu.
    UO.Wait(10000);
    return null;
}
```

<a name="entry-api-uo-automenu-3-the-rule-belongs-to-this-execution--scenario-class"></a>
#### 3. The rule belongs to this execution — scenario class

**Parameters and execution flow:**

- This rule expires automatically when its owner finishes; other owners’ rules remain active.
- Other script actions can be performed before the menu appears.


```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.AutoMenu("Choose material", "Iron");
        // Keep the owner active while waiting for the menu.
        UO.Wait(10000);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-automenu-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-automenu-uoautomenuprompt-choice--uoautomenuanyany"></a>
#### `UO.AutoMenu(prompt, choice)` — `UO.AutoMenu(Any,Any)`

**Parameters:** `prompt` (Any), `choice` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-B#helper-b5a1aaeac4db1917).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](EN-Runtime-Helpers-6#helper-62800ff204dc86e1): `bridge.AddMenuHook(arguments[0].ToString(), arguments[1].ToString(), true)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](EN-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "automenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(arguments[0].ToString(), arguments[1].ToString(), true);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-autonavigatearoundobstacles"></a>

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-uoautonavigatearoundobstacles"></a>
## UO.AutoNavigateAroundObstacles

[Entry-point implementation](EN-Runtime-Entry-Points#entry-uo-autonavigatearoundobstacles)

[Українська](UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [English](EN-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Русский](RU-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Français](FR-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Italiano](IT-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Español](ES-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [日本語](JA-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [한국어](KO-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles)

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-signatures"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-c-signatures"></a>
### C# signatures

```csharp
bool UO.AutoNavigateAroundObstacles();
void UO.AutoNavigateAroundObstacles(bool value);
```

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-purpose"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-purpose"></a>
### Purpose

Read without arguments; change with one argument — obstacle avoidance for Step commands.

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-parameters"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-parameters"></a>
### Parameters

| Parameter | Type | Meaning |
| --- | --- | --- |
| `value` | `bool` | `true` enables the named policy; `false` disables it. |

No parameters. → getter.

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-returns"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-return-value"></a>
### Return value

`bool` — The current value; reading does not start an action. The setter returns void.

Default: `false`.

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-ownership"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-ownership"></a>
### Ownership

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-behavior"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-actual-behavior"></a>
### Actual behavior

Step commands use the local settings of the bounded obstacle planner. Searches run in small slices; budget 0 disables detour search. The next tile is checked even with look-ahead=0. Existing MoveTo routes have their own explicit parameters.

`ClassicUOInjectionApiBridge.SelectScriptStep → BackNewbieObstaclePlanner.BeginAhead / Advance`.

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-examples"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-standalone-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
bool current = UO.AutoNavigateAroundObstacles();
UO.Print("AutoNavigateAroundObstacles: " + current);
```

```csharp
UO.AutoNavigateAroundObstacles(true);
UO.ObstacleScanDistance(3);
UO.ObstacleLookAhead(4);
UO.Print("Step result: " + UO.Step(0, false));
```

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-chat"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-through-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,AutoNavigateAroundObstacles
,AutoNavigateAroundObstacles true
```

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-related"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-related-commands"></a>
### Related commands

[Execution state and gameplay settings](EN-Script-Gameplay-Settings) · [UO.ObstacleScanDistance](EN-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [UO.ObstacleLookAhead](EN-UO-Topic-gameplay-settings#uo-obstaclelookahead)


<a name="entry-api-uo-autosell"></a>

<a name="entry-api-uo-autosell-uo-autosell"></a>
<a name="entry-api-uo-autosell-uoautosell"></a>
## UO.AutoSell

[Entry-point implementation](EN-Runtime-Entry-Points#entry-uo-autosell)

[Українська](UO-Topic-shops-vendors#uo-autosell) · [English](EN-UO-Topic-shops-vendors#uo-autosell) · [Русский](RU-UO-Topic-shops-vendors#uo-autosell) · [Deutsch](DE-UO-Topic-shops-vendors#uo-autosell) · [Français](FR-UO-Topic-shops-vendors#uo-autosell) · [Italiano](IT-UO-Topic-shops-vendors#uo-autosell) · [Español](ES-UO-Topic-shops-vendors#uo-autosell) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-autosell) · [日本語](JA-UO-Topic-shops-vendors#uo-autosell) · [한국어](KO-UO-Topic-shops-vendors#uo-autosell)

<a name="entry-api-uo-autosell-c-signatures"></a>
### C# signatures

```csharp
void UO.AutoSell(object? itemType, object? itemColor, object? quantity);
```

<a name="entry-api-uo-autosell-purpose"></a>
### Purpose

Creates, updates or removes a rule in this execution’s default list. A new rule is enabled, but a disabled list is not automatically enabled. Graphical profile settings do not change.

<a name="entry-api-uo-autosell-parameters"></a>
### Parameters

- `type` / `itemType` — Exact item graphic/type, 0…65535, not a serial.
- `color` / `itemColor` — -1 or 65535 means any color; 0 means uncolored. Use 0…65534 for an exact hue.
- `quantity` — A positive unit limit per offer, capped at 65535. Zero or a negative value removes the rule, unlike Amount=0 in the typed DTO. This is not a target backpack balance.

<a name="entry-api-uo-autosell-return-value"></a>
### Return value

`void`. it does not confirm a server outcome.

<a name="entry-api-uo-autosell-ownership"></a>
### Ownership

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

<a name="entry-api-uo-autosell-actual-behavior"></a>
### Actual behavior

The controller processes an actual vendor offer received from the server, applies quantity/price limits and sends a buy/sell request. A getter does not open trading. Delay is scheduled after a request; it is not Wait and does not reschedule an existing deadline. Script automation ends when its run completes or is stopped. Keep the run active for the intended actions; a script that only configures rules and returns does not leave a background controller.

Script automation runs while its execution is active; completion or Stop removes its controller. In the example, 5000 is a wait in milliseconds during which you manually open the desired NPC offer. Configuring a rule neither opens trading nor confirms a transaction.

Rules from every enabled list (`Enabled=true`) are processed, independently of which list the GUI editor displays. The `default` list is preserved; orphaned list references are recovered as disabled lists.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="entry-api-uo-autosell-standalone-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
UO.AutoSell(0x0F51, -1, 3);
UO.Wait(5000);
```

```csharp
UO.AutoSell(0x0F51, -1, 3);
UO.Wait(5000);
UO.AutoSell(0x0F51, -1, 0);
```

<a name="entry-api-uo-autosell-through-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,AutoSell 0x0F51 -1 3
```

[Buying and selling: rule owners and vendor offers](EN-Shop-Lists)


<a name="entry-api-uo-autoselldelay"></a>

<a name="entry-api-uo-autoselldelay-uo-autoselldelay"></a>
<a name="entry-api-uo-autoselldelay-uoautoselldelay"></a>
## UO.AutoSellDelay

[Entry-point implementation](EN-Runtime-Entry-Points#entry-uo-autoselldelay)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay)

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-signatures"></a>
<a name="entry-api-uo-autoselldelay-c-signatures"></a>
### C# signatures

```csharp
int UO.AutoSellDelay();
void UO.AutoSellDelay(int value);
```

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-purpose"></a>
<a name="entry-api-uo-autoselldelay-purpose"></a>
### Purpose

Read without arguments; change with one argument — automatic-sell delay.

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-parameters"></a>
<a name="entry-api-uo-autoselldelay-parameters"></a>
### Parameters

| Parameter | Type | Meaning |
| --- | --- | --- |
| `value` | `int` | automatic-sell delay. milliseconds. The value is clamped to 0…65535. |

No parameters. → getter.

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-returns"></a>
<a name="entry-api-uo-autoselldelay-return-value"></a>
### Return value

`int` — The current value; reading does not start an action. The setter returns void.

Default: `3`.

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-ownership"></a>
<a name="entry-api-uo-autoselldelay-ownership"></a>
### Ownership

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-behavior"></a>
<a name="entry-api-uo-autoselldelay-actual-behavior"></a>
### Actual behavior

The controller processes an actual vendor offer received from the server, applies quantity/price limits and sends a buy/sell request. A getter does not open trading. Delay is scheduled after a request; it is not Wait and does not reschedule an existing deadline. Script automation ends when its run completes or is stopped. Keep the run active for the intended actions; a script that only configures rules and returns does not leave a background controller.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-examples"></a>
<a name="entry-api-uo-autoselldelay-standalone-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
int current = UO.AutoSellDelay();
UO.Print("AutoSellDelay: " + current);
```

```csharp
UO.AutoSellDelay(0);
UO.Print("No additional sell delay: " + UO.GetAutoSellDelay());
```

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-chat"></a>
<a name="entry-api-uo-autoselldelay-through-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,AutoSellDelay
,AutoSellDelay 250
```

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-related"></a>
<a name="entry-api-uo-autoselldelay-related-commands"></a>
### Related commands

[Execution state and gameplay settings](EN-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)


<a name="entry-api-uo-autosellenabled"></a>

<a name="entry-api-uo-autosellenabled-uo-autosellenabled"></a>
<a name="entry-api-uo-autosellenabled-uoautosellenabled"></a>
## UO.AutoSellEnabled

[Entry-point implementation](EN-Runtime-Entry-Points#entry-uo-autosellenabled)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled)

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-signatures"></a>
<a name="entry-api-uo-autosellenabled-c-signatures"></a>
### C# signatures

```csharp
bool UO.AutoSellEnabled();
void UO.AutoSellEnabled(bool value);
```

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-purpose"></a>
<a name="entry-api-uo-autosellenabled-purpose"></a>
### Purpose

Read without arguments; change with one argument — automatic selling.

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-parameters"></a>
<a name="entry-api-uo-autosellenabled-parameters"></a>
### Parameters

| Parameter | Type | Meaning |
| --- | --- | --- |
| `value` | `bool` | `true` enables the named policy; `false` disables it. |

No parameters. → getter.

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-returns"></a>
<a name="entry-api-uo-autosellenabled-return-value"></a>
### Return value

`bool` — The current value; reading does not start an action. The setter returns void.

Default: `false`.

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-ownership"></a>
<a name="entry-api-uo-autosellenabled-ownership"></a>
### Ownership

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-behavior"></a>
<a name="entry-api-uo-autosellenabled-actual-behavior"></a>
### Actual behavior

The controller processes an actual vendor offer received from the server, applies quantity/price limits and sends a buy/sell request. A getter does not open trading. Delay is scheduled after a request; it is not Wait and does not reschedule an existing deadline. Script automation ends when its run completes or is stopped. Keep the run active for the intended actions; a script that only configures rules and returns does not leave a background controller.

`BadNewbieGameplayContexts → BackNewbieAutomationManager.TryAutoSell`.

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-examples"></a>
<a name="entry-api-uo-autosellenabled-standalone-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
bool current = UO.AutoSellEnabled();
UO.Print("AutoSellEnabled: " + current);
```

```csharp
UO.AutoSellRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10 } });
UO.AutoSellEnabled(true);
UO.Print("Sell automation is active for this run.");
UO.Wait(5000);
```

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-chat"></a>
<a name="entry-api-uo-autosellenabled-through-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,AutoSellEnabled
,AutoSellEnabled true
```

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-related"></a>
<a name="entry-api-uo-autosellenabled-related-commands"></a>
### Related commands

[Execution state and gameplay settings](EN-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)


<a name="entry-api-uo-autoselllists"></a>

<a name="entry-api-uo-autoselllists-uo-autoselllists"></a>
<a name="entry-api-uo-autoselllists-uoautoselllists"></a>
## UO.AutoSellLists

[Entry-point implementation](EN-Runtime-Entry-Points#entry-uo-autoselllists)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autoselllists)

<a name="entry-api-uo-autoselllists-uo-autoselllists-signatures"></a>
<a name="entry-api-uo-autoselllists-c-signatures"></a>
### C# signatures

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.AutoSellLists();
void UO.AutoSellLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="entry-api-uo-autoselllists-uo-autoselllists-purpose"></a>
<a name="entry-api-uo-autoselllists-purpose"></a>
### Purpose

Read without arguments; change with one argument — sell-rule lists.

<a name="entry-api-uo-autoselllists-uo-autoselllists-parameters"></a>
<a name="entry-api-uo-autoselllists-parameters"></a>
### Parameters

| Parameter | Type | Meaning |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# uses a typed array: the getter returns a separate copy and the setter replaces the entire array. Editing a returned object alone does not change automation. Chat passes JSON with snake_case field names. |

No parameters. → getter.

<a name="entry-api-uo-autoselllists-uo-autoselllists-returns"></a>
<a name="entry-api-uo-autoselllists-return-value"></a>
### Return value

`GameplayRuleList[]` — C# uses a typed array: the getter returns a separate copy and the setter replaces the entire array. Editing a returned object alone does not change automation. Chat passes JSON with snake_case field names.

Default: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="entry-api-uo-autoselllists-uo-autoselllists-ownership"></a>
<a name="entry-api-uo-autoselllists-ownership"></a>
### Ownership

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="entry-api-uo-autoselllists-uo-autoselllists-behavior"></a>
<a name="entry-api-uo-autoselllists-actual-behavior"></a>
### Actual behavior

The controller processes an actual vendor offer received from the server, applies quantity/price limits and sends a buy/sell request. A getter does not open trading. Delay is scheduled after a request; it is not Wait and does not reschedule an existing deadline. Script automation ends when its run completes or is stopped. Keep the run active for the intended actions; a script that only configures rules and returns does not leave a background controller.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

Rules from every enabled list (`Enabled=true`) are processed, independently of which list the GUI editor displays. The `default` list is preserved; orphaned list references are recovered as disabled lists.

<a name="entry-api-uo-autoselllists-uo-autoselllists-fields"></a>
<a name="entry-api-uo-autoselllists-element-fields"></a>
### Element fields

| C# / JSON | Type | Meaning |
| --- | --- | --- |
| `Id` / `id` | `string` | List ID; initially default. |
| `Name` / `name` | `string` | Display label; this is not a name filter. |
| `Enabled` / `enabled` | `bool` | `true` enables the named policy; `false` disables it. |


<a name="entry-api-uo-autoselllists-uo-autoselllists-examples"></a>
<a name="entry-api-uo-autoselllists-standalone-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
foreach (var list in UO.AutoSellLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.AutoSellLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.AutoSellLists().Length);
```

<a name="entry-api-uo-autoselllists-uo-autoselllists-chat"></a>
<a name="entry-api-uo-autoselllists-through-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,AutoSellLists
,AutoSellLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="entry-api-uo-autoselllists-uo-autoselllists-related"></a>
<a name="entry-api-uo-autoselllists-related-commands"></a>
### Related commands

[Execution state and gameplay settings](EN-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)


<a name="entry-api-uo-autosellrules"></a>

<a name="entry-api-uo-autosellrules-uo-autosellrules"></a>
<a name="entry-api-uo-autosellrules-uoautosellrules"></a>
## UO.AutoSellRules

[Entry-point implementation](EN-Runtime-Entry-Points#entry-uo-autosellrules)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autosellrules)

<a name="entry-api-uo-autosellrules-uo-autosellrules-signatures"></a>
<a name="entry-api-uo-autosellrules-c-signatures"></a>
### C# signatures

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.AutoSellRules();
void UO.AutoSellRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="entry-api-uo-autosellrules-uo-autosellrules-purpose"></a>
<a name="entry-api-uo-autosellrules-purpose"></a>
### Purpose

Read without arguments; change with one argument — sell rules.

<a name="entry-api-uo-autosellrules-uo-autosellrules-parameters"></a>
<a name="entry-api-uo-autosellrules-parameters"></a>
### Parameters

| Parameter | Type | Meaning |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# uses a typed array: the getter returns a separate copy and the setter replaces the entire array. Editing a returned object alone does not change automation. Chat passes JSON with snake_case field names. |

No parameters. → getter.

<a name="entry-api-uo-autosellrules-uo-autosellrules-returns"></a>
<a name="entry-api-uo-autosellrules-return-value"></a>
### Return value

`GameplayItemRule[]` — C# uses a typed array: the getter returns a separate copy and the setter replaces the entire array. Editing a returned object alone does not change automation. Chat passes JSON with snake_case field names.

Default: `[]`.

<a name="entry-api-uo-autosellrules-uo-autosellrules-ownership"></a>
<a name="entry-api-uo-autosellrules-ownership"></a>
### Ownership

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="entry-api-uo-autosellrules-uo-autosellrules-behavior"></a>
<a name="entry-api-uo-autosellrules-actual-behavior"></a>
### Actual behavior

The controller processes an actual vendor offer received from the server, applies quantity/price limits and sends a buy/sell request. A getter does not open trading. Delay is scheduled after a request; it is not Wait and does not reschedule an existing deadline. Script automation ends when its run completes or is stopped. Keep the run active for the intended actions; a script that only configures rules and returns does not leave a background controller.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

Rules from every enabled list (`Enabled=true`) are processed, independently of which list the GUI editor displays. The `default` list is preserved; orphaned list references are recovered as disabled lists.

<a name="entry-api-uo-autosellrules-uo-autosellrules-fields"></a>
<a name="entry-api-uo-autosellrules-element-fields"></a>
### Element fields

| C# / JSON | Type | Meaning |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | List ID; initially default. |
| `Name` / `name` | `string` | Display label; this is not a name filter. |
| `Graphic` / `graphic` | `ushort` | Exact item graphic/type, 0…65535, not a serial. |
| `Hue` / `hue` | `ushort` | Exact color 0…65535 when AnyHue=false. |
| `AnyHue` / `any_hue` | `bool` | true accepts every color. |
| `Amount` / `amount` | `ushort` | 0 means the available full stack; otherwise a quantity limit. Vendor limits apply across matching lines of one rule in one offer. |
| `MaxPrice` / `max_price` | `uint` | Maximum unit price in a vendor offer; 0 is unlimited. Unused for looting. |
| `MatchName` / `match_name` | `string` | Optional case-insensitive name substring; empty matches any name. |
| `Enabled` / `enabled` | `bool` | The rule applies only when true and its list also has Enabled=true. |


<a name="entry-api-uo-autosellrules-uo-autosellrules-examples"></a>
<a name="entry-api-uo-autosellrules-standalone-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.AutoSellRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.AutoSellRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10 }
});
UO.Print("Rules: " + UO.AutoSellRules().Length);
```

<a name="entry-api-uo-autosellrules-uo-autosellrules-chat"></a>
<a name="entry-api-uo-autosellrules-through-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,AutoSellRules
,AutoSellRules '[{"list_id":"default","name":"Bandages","graphic":3617,"hue":0,"any_hue":true,"amount":10,"max_price":0,"match_name":"","enabled":true}]'
```

<a name="entry-api-uo-autosellrules-uo-autosellrules-related"></a>
<a name="entry-api-uo-autosellrules-related-commands"></a>
### Related commands

[Execution state and gameplay settings](EN-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)


<a name="entry-api-uo-autoloadfile"></a>

<a name="entry-api-uo-autoloadfile-uo-autoloadfile"></a>
<a name="entry-api-uo-autoloadfile-uoautoloadfile"></a>
## UO.AutoloadFile

[Entry-point implementation](EN-Runtime-Entry-Points#entry-uo-autoloadfile)

[Українська](UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [English](EN-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile)

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-signatures"></a>
<a name="entry-api-uo-autoloadfile-c-signatures"></a>
### C# signatures

```csharp
string UO.AutoloadFile();
void UO.AutoloadFile(string path);
```

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-purpose"></a>
<a name="entry-api-uo-autoloadfile-purpose"></a>
### Purpose

Read without arguments; change with one argument — startup-file selection.

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-parameters"></a>
<a name="entry-api-uo-autoloadfile-parameters"></a>
### Parameters

| Parameter | Type | Meaning |
| --- | --- | --- |
| `path` | `string` | The name of an existing supported file in this session’s Autoload directory; validation and persistence use the existing manager selector. Selection does not execute or restart anything. |

No parameters. → getter.

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-returns"></a>
<a name="entry-api-uo-autoloadfile-return-value"></a>
### Return value

`string` — The current value; reading does not start an action. The setter returns void.

Default: `"autoload.csx"`.

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-ownership"></a>
<a name="entry-api-uo-autoloadfile-ownership"></a>
### Ownership

This is a shared host setting for the current character/session. It is an explicit exception to execution-local settings; the script setter and chat command update the same validated host configuration.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-behavior"></a>
<a name="entry-api-uo-autoloadfile-actual-behavior"></a>
### Actual behavior

Existing `.csx`, `.cs`, `.csproj`, `.cse`, `.dll` and `.exe` files in the manager’s Autoload namespace are supported. Selection persists startup configuration and never restarts current runs. A missing file raises an error.

`BadNewbieInjectionManager.SelectAutoloadFileName → SetSelectedAutoloadFile`.

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-examples"></a>
<a name="entry-api-uo-autoloadfile-standalone-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
string selected = UO.AutoloadFile();
UO.Print(string.IsNullOrEmpty(selected) ? "No available startup file is selected." : selected);
```

```csharp
string existing = UO.AutoloadFile();
if (!string.IsNullOrEmpty(existing))
{
    UO.AutoloadFile(existing);
    UO.Print("Selection saved without running: " + UO.AutoloadFile());
}
```

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-chat"></a>
<a name="entry-api-uo-autoloadfile-through-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,AutoloadFile
,AutoloadFile "Autoload.csx"
```

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-related"></a>
<a name="entry-api-uo-autoloadfile-related-commands"></a>
### Related commands

[Execution state and gameplay settings](EN-Script-Gameplay-Settings) · [UO.AutoloadFile](EN-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile)


<a name="entry-api-uo-backpack"></a>

[Українська](UO-Commands-03#entry-api-uo-backpack) · [Русский](RU-UO-Commands-03#entry-api-uo-backpack) · [English](EN-UO-Commands-02#entry-api-uo-backpack) · [Deutsch](DE-UO-Commands-02#entry-api-uo-backpack) · [Français](FR-UO-Commands-02#entry-api-uo-backpack) · [Italiano](IT-UO-Commands-02#entry-api-uo-backpack) · [Español](ES-UO-Commands-02#entry-api-uo-backpack) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-backpack) · [日本語](JA-UO-Commands-02#entry-api-uo-backpack) · [한국어](KO-UO-Commands-02#entry-api-uo-backpack)

<a name="entry-api-uo-backpack-uobackpack"></a>
## UO.Backpack

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-backpack-c-signatures"></a>
### C# signatures

```csharp
int UO.Backpack();
```

Returns the ID of the current character's equipped backpack.

<a name="entry-api-uo-backpack-parameters"></a>
### Parameters

There are no parameters.

<a name="entry-api-uo-backpack-return-value"></a>
### Return value

int - serial/ID, not graphic/type, layer, number of items or bool. 0—there is no current object. All 32 bits serial are saved; check != 0, not == true or > 0. The saved result is not updated itself. Searches for an undeleted item on layer Backpack of the current Player. No/destroyed Player, no backpack or bag removed - 0. Returns the container, not the contents; does not create a new bag.

<a name="entry-api-uo-backpack-behavior"></a>
### Behavior

- There are no parameters. Reads local data via Invoke on the game thread; canceling the script interrupts the wait for that thread. Does not send the package, does not open the container/target, and does not transfer the item.
- The built-in self/backpack without parentheses is read again unless overridden by a script variable. String names are processed by the receiving command. In the carry destination, "self" means the backpack, and UO.Self() returns the character's serial. For the ID container, use UO.Backpack() explicitly.
- World.Clear removes Player; subsequent readings yield 0. Entering the world or changing the equipped bag can change ID. Individual reads are not atomic. A nonzero ID does not prove connection, server resolution, or content loading.

<a name="entry-api-uo-backpack-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-backpack-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.Backpack();
UO.Print("Backpack: " + Convert.ToString(result));
```

<a name="entry-api-uo-backpack-1-read-and-output-id---direct-script"></a>
#### 1. Read and output ID - direct script

**Parameters and execution flow:**

- id stores the result of one call; HEX formats serial for log. The example doesn't select or use anything.

```csharp
var id = UO.Backpack();
UO.Print("ID: " + Hex(id));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-backpack-2-detect-change-id---script-function"></a>
#### 2. Detect Change ID - Script Function

**Parameters and execution flow:**

- before/after are read at intervals of 250 ms. UO.Wait added for example only. Equality means identical final ID; intermediate changes may be missed.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Backpack();
    await Delay(250);
    var after = UO.Backpack();
    if (Truth(before != after))
    {
        UO.Print("ID changed: " + Hex(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-backpack-3-full-function-isownserial---script-class"></a>
#### 3. Full function IsOwnSerial - script class

**Parameters and execution flow:**

- candidate - saved ID LastTarget. IsOwnSerial(candidate) takes one serial and returns bool: true for the current non-zero own ID, otherwise false. The function definition is given in full; target does not change.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var candidate = UO.LastTarget();
        if (Truth(Truth(IsOwnSerial(candidate)) == true))
        {
            UO.Print("Own object selected");
        }
        else
        {
            UO.Print("Different object or no own object");
        }

        return null;
    }

    dynamic IsOwnSerial(dynamic candidate)
    {
        var current = UO.Backpack();
        return Truth(current != 0) && Truth(current == candidate);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-backpack-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-backpack-uobackpack--uobackpack"></a>
#### `UO.Backpack()` — `UO.Backpack()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-A#helper-a66c65e9431dafe7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](EN-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "backpack": return new InjectionValue(bridge.Backpack);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-bandageself"></a>

[Українська](UO-Commands-03#entry-api-uo-bandageself) · [Русский](RU-UO-Commands-03#entry-api-uo-bandageself) · [English](EN-UO-Commands-02#entry-api-uo-bandageself) · [Deutsch](DE-UO-Commands-02#entry-api-uo-bandageself) · [Français](FR-UO-Commands-02#entry-api-uo-bandageself) · [Italiano](IT-UO-Commands-02#entry-api-uo-bandageself) · [Español](ES-UO-Commands-02#entry-api-uo-bandageself) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-bandageself) · [日本語](JA-UO-Commands-02#entry-api-uo-bandageself) · [한국어](KO-UO-Commands-02#entry-api-uo-bandageself)

<a name="entry-api-uo-bandageself-uobandageself"></a>
## UO.BandageSelf

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-bandageself-c-signatures"></a>
### C# signatures

```csharp
void UO.BandageSelf();
```

Places the character as UO.Wait-target and uses a bandage of type `0x0E21` selected from the backpack. The operation is sent by the client and executed asynchronously by the server.

<a name="entry-api-uo-bandageself-parameters"></a>
### Parameters

There are no parameters.

<a name="entry-api-uo-bandageself-return-value"></a>
### Return value

`void`. The method does not return the treatment status and does not wait for bandaging to complete.

<a name="entry-api-uo-bandageself-behavior"></a>
### Behavior

- Runtime sets the target `Self`, then searches the backpack for the closest matching item of type `0x0E21` with any hue and uses it. If the bandage is not found, the search reports this to the system log; the search result is not returned to the calling script. The possibility and result of treatment depend on the server state of the character.

<a name="entry-api-uo-bandageself-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-bandageself-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.BandageSelf");
UO.BandageSelf();
```

<a name="entry-api-uo-bandageself-1-use-the-bandage-found-in-the-backpack-on-yourself-once---direct-script"></a>
#### 1. Use the bandage found in the backpack on yourself once. - direct script

**Parameters and execution flow:**

- Use the bandage found in the backpack on yourself once.

```csharp
UO.BandageSelf();
```

<a name="entry-api-uo-bandageself-2-first-check-the-connection-then-dispatch-the-action-the-call-does-not-wait-for-the-end-of-treatment---script-function"></a>
#### 2. First check the connection, then dispatch the action; the call does not wait for the end of treatment. - script function

**Parameters and execution flow:**

- First check the connection, then dispatch the action; the call does not wait for the end of treatment.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        UO.BandageSelf();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-bandageself-3-the-procedure-only-reports-the-use-of-the-bandage-and-does-not-report-the-success-of-the-treatment---script-class"></a>
#### 3. The procedure only reports the use of the bandage and does not report the success of the treatment. - script class

**Parameters and execution flow:**

- The procedure only reports the use of the bandage and does not report the success of the treatment.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        ApplyBandage();
        return null;
    }

    void ApplyBandage()
    {
        UO.BandageSelf();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-bandageself-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-bandageself-uobandageself--uobandageself"></a>
#### `UO.BandageSelf()` — `UO.BandageSelf()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.BandageSelf`](EN-Runtime-Helpers-2#helper-257a7a7130e3fa8e).
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](EN-Runtime-Helpers-8#helper-8060738c230a8785): `FindType(new InjectionValue(0x0e21), new InjectionValue(0), new InjectionValue("my"))`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetSelf`](EN-Runtime-Helpers-D#helper-d4c5fc651b84da08): `WaitTargetSelf()`.
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](EN-Runtime-Helpers-6#helper-61f77dc98822ac2d): `UseObject(foundBandages)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](EN-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No bandages found.")`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void BandageSelf()

        {

            var foundBandages = FindType(new InjectionValue(0x0e21), new InjectionValue(0), new InjectionValue("my"));

            if (foundBandages != string.Empty)

            {

                WaitTargetSelf();

                UseObject(foundBandages);

            }

            else

                SystemMessage("No bandages found.");

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-bookcleartext"></a>

[Українська](UO-Commands-03#entry-api-uo-bookcleartext) · [Русский](RU-UO-Commands-03#entry-api-uo-bookcleartext) · [English](EN-UO-Commands-02#entry-api-uo-bookcleartext) · [Deutsch](DE-UO-Commands-02#entry-api-uo-bookcleartext) · [Français](FR-UO-Commands-02#entry-api-uo-bookcleartext) · [Italiano](IT-UO-Commands-02#entry-api-uo-bookcleartext) · [Español](ES-UO-Commands-02#entry-api-uo-bookcleartext) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-bookcleartext) · [日本語](JA-UO-Commands-02#entry-api-uo-bookcleartext) · [한국어](KO-UO-Commands-02#entry-api-uo-bookcleartext)

<a name="entry-api-uo-bookcleartext-uobookcleartext"></a>
## UO.BookClearText

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-bookcleartext-c-signatures"></a>
### C# signatures

```csharp
void UO.BookClearText();
```

Removes text from all pages of an open editable book, preserving the title and author.

<a name="entry-api-uo-bookcleartext-parameters"></a>
### Parameters

There are no parameters.

<a name="entry-api-uo-bookcleartext-return-value"></a>
### Return value

void - no value. This is a write request, not true/false or a server confirmation. The server may prohibit editing.

<a name="entry-api-uo-bookcleartext-behavior"></a>
### Behavior

- First, open the desired book using a game action. The commands use the last opened book: ID book is not accepted. If you have multiple books, make sure you select the right one. Get reads already loaded pages and does not itself request the missing page.
- In the manager, the contents of the book are stored in the session and are available without graphics. Closing the game window saves the book and draft, opening it again restores them. Closing a workbook itself removes it from open workbooks; breaking the connection resets the server books.
- Changes are only available for the book you are editing. Invalid page or text that is too long is rejected. BookSetText checks all pages before first submission: an erroneous late page does not cause a partial write.
- BookClearText sends empty text for each page. This destroys the previous text of the book; use on your edited copy. The title and author remain the same.

<a name="entry-api-uo-bookcleartext-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-bookcleartext-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.BookClearText");
UO.BookClearText();
```

<a name="entry-api-uo-bookcleartext-1-direct-application---direct-script"></a>
#### 1. Direct application - direct script

**Parameters and execution flow:**

- All examples assume that the required book is already open, the required pages have been received, and the book is being edited for recording. The numbers 1, 2 and 3 are page numbers; make sure they exist. Text/names are for demonstration purposes.

```csharp
UO.BookClearText();
```

<a name="entry-api-uo-bookcleartext-2-practice-scenario---scenario-function"></a>
#### 2. Practice Scenario - Scenario Function

**Parameters and execution flow:**

- All examples assume that the required book is already open, the required pages have been received, and the book is being edited for recording. The numbers 1, 2 and 3 are page numbers; make sure they exist. Text/names are for demonstration purposes.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.BookClearText();
    UO.BookSetHeader("New expedition", "Alice");
    UO.BookSetPageText(1, "Bring bandages");
    return null;
}
```

<a name="entry-api-uo-bookcleartext-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- All examples assume that the required book is already open, the required pages have been received, and the book is being edited for recording. The numbers 1, 2 and 3 are page numbers; make sure they exist. Text/names are for demonstration purposes.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        ResetNotebook("Supply list", "Alice", "Bandages" + Chr(10) + "Food");
        return null;
    }

    void ResetNotebook(dynamic title, dynamic author, dynamic firstPage)
    {
        UO.BookClearText();
        UO.BookSetHeader(title, author);
        UO.BookSetPageText(1, firstPage);
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-bookcleartext-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-bookcleartext-uobookcleartext--uobookcleartext"></a>
#### `UO.BookClearText()` — `UO.BookClearText()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-E#helper-e3eab5e7c1bde597).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookClearText`](EN-Runtime-Helpers-4#helper-4db928076a593dac): `bridge.BookClearText()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "bookcleartext":

                    state.BookPages.Clear();

                    bridge.BookClearText();

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-bookgetpagetext"></a>

[Українська](UO-Commands-03#entry-api-uo-bookgetpagetext) · [Русский](RU-UO-Commands-03#entry-api-uo-bookgetpagetext) · [English](EN-UO-Commands-02#entry-api-uo-bookgetpagetext) · [Deutsch](DE-UO-Commands-02#entry-api-uo-bookgetpagetext) · [Français](FR-UO-Commands-02#entry-api-uo-bookgetpagetext) · [Italiano](IT-UO-Commands-02#entry-api-uo-bookgetpagetext) · [Español](ES-UO-Commands-02#entry-api-uo-bookgetpagetext) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-bookgetpagetext) · [日本語](JA-UO-Commands-02#entry-api-uo-bookgetpagetext) · [한국어](KO-UO-Commands-02#entry-api-uo-bookgetpagetext)

<a name="entry-api-uo-bookgetpagetext-uobookgetpagetext"></a>
## UO.BookGetPageText

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-bookgetpagetext-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.BookGetPageText(object? page);
```

Reads the text of one page of the last opened book.

<a name="entry-api-uo-bookgetpagetext-parameters"></a>
### Parameters

- `page` — Page number from 1, not a serial book. The upper limit is the number of pages reported by the server.

<a name="entry-api-uo-bookgetpagetext-return-value"></a>
### Return value

string — page lines separated by a newline character, without empty lines at the end. An empty string is also returned if the workbook is not open, the page has not yet been received, or the number is incorrect. This is not an indication that the page exists or is writable.

<a name="entry-api-uo-bookgetpagetext-behavior"></a>
### Behavior

- First, open the desired book using a game action. The commands use the last opened book: ID book is not accepted. If you have multiple books, make sure you select the right one. Get reads already loaded pages and does not itself request the missing page.
- In the manager, the contents of the book are stored in the session and are available without graphics. Closing the game window saves the book and draft, opening it again restores them. Closing a workbook itself removes it from open workbooks; breaking the connection resets the server books.
- Changes are only available for the book you are editing. Invalid page or text that is too long is rejected. BookSetText checks all pages before first submission: an erroneous late page does not cause a partial write.

<a name="entry-api-uo-bookgetpagetext-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-bookgetpagetext-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.BookGetPageText(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-bookgetpagetext-1-direct-application---direct-script"></a>
#### 1. Direct application - direct script

**Parameters and execution flow:**

- All examples assume that the required book is already open, the required pages have been received, and the book is being edited for recording. The numbers 1, 2 and 3 are page numbers; make sure they exist. Text/names are for demonstration purposes.

```csharp
var text = UO.BookGetPageText(1);
if (Truth(text != ""))
{
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-bookgetpagetext-2-practice-scenario---scenario-function"></a>
#### 2. Practice Scenario - Scenario Function

**Parameters and execution flow:**

- All examples assume that the required book is already open, the required pages have been received, and the book is being edited for recording. The numbers 1, 2 and 3 are page numbers; make sure they exist. Text/names are for demonstration purposes.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var firstPage = UO.BookGetPageText(1);
    if (Truth(firstPage != ""))
    {
        UO.BookSetPageText(3, firstPage);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-bookgetpagetext-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- All examples assume that the required book is already open, the required pages have been received, and the book is being edited for recording. The numbers 1, 2 and 3 are page numbers; make sure they exist. Text/names are for demonstration purposes.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        ReplaceCampNote(2);
        return null;
    }

    void ReplaceCampNote(dynamic page)
    {
        var text = UO.BookGetPageText(page);
        if (Truth(text == "Camp A"))
        {
            UO.BookSetPageText(page, "Camp B");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-bookgetpagetext-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-bookgetpagetext-uobookgetpagetextpage--uobookgetpagetextany"></a>
#### `UO.BookGetPageText(page)` — `UO.BookGetPageText(Any)`

**Parameters:** `page` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-4#helper-465000504b0a8abf).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookGetPageText`](EN-Runtime-Helpers-B#helper-b3e14f363e684ee9): `bridge.BookGetPageText(pageNumber)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "bookgetpagetext":

                {

                    int pageNumber = Math.Max(1, Arg(0));

                    string liveText = bridge.BookGetPageText(pageNumber);

                    if (!string.IsNullOrEmpty(liveText))

                        return new InjectionValue(liveText);

                    int page = pageNumber - 1;

                    return new InjectionValue(page < state.BookPages.Count ? state.BookPages[page] : string.Empty);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-booksetheader"></a>

[Українська](UO-Commands-03#entry-api-uo-booksetheader) · [Русский](RU-UO-Commands-03#entry-api-uo-booksetheader) · [English](EN-UO-Commands-02#entry-api-uo-booksetheader) · [Deutsch](DE-UO-Commands-02#entry-api-uo-booksetheader) · [Français](FR-UO-Commands-02#entry-api-uo-booksetheader) · [Italiano](IT-UO-Commands-02#entry-api-uo-booksetheader) · [Español](ES-UO-Commands-02#entry-api-uo-booksetheader) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-booksetheader) · [日本語](JA-UO-Commands-02#entry-api-uo-booksetheader) · [한국어](KO-UO-Commands-02#entry-api-uo-booksetheader)

<a name="entry-api-uo-booksetheader-uobooksetheader"></a>
## UO.BookSetHeader

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-booksetheader-c-signatures"></a>
### C# signatures

```csharp
void UO.BookSetHeader(object? title, object? author);
```

Specifies the title and author of the open editable book.

<a name="entry-api-uo-booksetheader-parameters"></a>
### Parameters

- `title` — Title; The graphic editor and command save the first 47 characters.
- `author` — Author; The first 29 characters are saved.

<a name="entry-api-uo-booksetheader-return-value"></a>
### Return value

void - no value. This is a write request, not true/false or a server confirmation. The server may prohibit editing.

<a name="entry-api-uo-booksetheader-behavior"></a>
### Behavior

- First, open the desired book using a game action. The commands use the last opened book: ID book is not accepted. If you have multiple books, make sure you select the right one. Get reads already loaded pages and does not itself request the missing page.
- In the manager, the contents of the book are stored in the session and are available without graphics. Closing the game window saves the book and draft, opening it again restores them. Closing a workbook itself removes it from open workbooks; breaking the connection resets the server books.
- Changes are only available for the book you are editing. Invalid page or text that is too long is rejected. BookSetText checks all pages before first submission: an erroneous late page does not cause a partial write.

<a name="entry-api-uo-booksetheader-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-booksetheader-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.BookSetHeader");
UO.BookSetHeader("Mining route", "Alice");
```

<a name="entry-api-uo-booksetheader-1-direct-application---direct-script"></a>
#### 1. Direct application - direct script

**Parameters and execution flow:**

- All examples assume that the required book is already open, the required pages have been received, and the book is being edited for recording. The numbers 1, 2 and 3 are page numbers; make sure they exist. Text/names are for demonstration purposes.

```csharp
UO.BookSetHeader("Mining route", "Alice");
```

<a name="entry-api-uo-booksetheader-2-practice-scenario---scenario-function"></a>
#### 2. Practice Scenario - Scenario Function

**Parameters and execution flow:**

- All examples assume that the required book is already open, the required pages have been received, and the book is being edited for recording. The numbers 1, 2 and 3 are page numbers; make sure they exist. Text/names are for demonstration purposes.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var route = "Northern mine";
    var author = "Alice";
    UO.BookSetHeader("Route: " + route, author);
    return null;
}
```

<a name="entry-api-uo-booksetheader-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- All examples assume that the required book is already open, the required pages have been received, and the book is being edited for recording. The numbers 1, 2 and 3 are page numbers; make sure they exist. Text/names are for demonstration purposes.
- The auxiliary function is shown in its entirety. Its true means only performing a local check and call; it does not return confirmation of the recording by the server.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var requested = SetNotebookHeader("Supply list", "Alice");
        return null;
    }

    dynamic SetNotebookHeader(dynamic title, dynamic author)
    {
        if (Truth(Len(title) > 47) || Truth(Len(author) > 29))
        {
            return false;
        }

        UO.BookSetHeader(title, author);
        return true;
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-booksetheader-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-booksetheader-uobooksetheadertitle-author--uobooksetheaderanyany"></a>
#### `UO.BookSetHeader(title, author)` — `UO.BookSetHeader(Any,Any)`

**Parameters:** `title` (Any), `author` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-5#helper-579aec939d22a9b8).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetHeader`](EN-Runtime-Helpers-4#helper-49eba810446d32e3): `bridge.BookSetHeader(state.BookTitle, state.BookAuthor)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "booksetheader":

                    state.BookTitle = Text(0);

                    state.BookAuthor = Text(1);

                    bridge.BookSetHeader(state.BookTitle, state.BookAuthor);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-booksetpagetext"></a>

[Українська](UO-Commands-03#entry-api-uo-booksetpagetext) · [Русский](RU-UO-Commands-03#entry-api-uo-booksetpagetext) · [English](EN-UO-Commands-02#entry-api-uo-booksetpagetext) · [Deutsch](DE-UO-Commands-02#entry-api-uo-booksetpagetext) · [Français](FR-UO-Commands-02#entry-api-uo-booksetpagetext) · [Italiano](IT-UO-Commands-02#entry-api-uo-booksetpagetext) · [Español](ES-UO-Commands-02#entry-api-uo-booksetpagetext) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-booksetpagetext) · [日本語](JA-UO-Commands-02#entry-api-uo-booksetpagetext) · [한국어](KO-UO-Commands-02#entry-api-uo-booksetpagetext)

<a name="entry-api-uo-booksetpagetext-uobooksetpagetext"></a>
## UO.BookSetPageText

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-booksetpagetext-c-signatures"></a>
### C# signatures

```csharp
void UO.BookSetPageText(object? page, object? text);
```

Replaces the text of one page of an open editable book.

<a name="entry-api-uo-booksetpagetext-parameters"></a>
### Parameters

- `page` — Page number from 1, not a serial book. The upper limit is the number of pages reported by the server.
- `text` — Text. The lines are separated by Chr(10); Chr(13) is removed. Up to 10 lines per page and 53 characters per line. The null character is prohibited.

<a name="entry-api-uo-booksetpagetext-return-value"></a>
### Return value

void - no value. This is a write request, not true/false or a server confirmation. The server may prohibit editing.

<a name="entry-api-uo-booksetpagetext-behavior"></a>
### Behavior

- First, open the desired book using a game action. The commands use the last opened book: ID book is not accepted. If you have multiple books, make sure you select the right one. Get reads already loaded pages and does not itself request the missing page.
- In the manager, the contents of the book are stored in the session and are available without graphics. Closing the game window saves the book and draft, opening it again restores them. Closing a workbook itself removes it from open workbooks; breaking the connection resets the server books.
- Changes are only available for the book you are editing. Invalid page or text that is too long is rejected. BookSetText checks all pages before first submission: an erroneous late page does not cause a partial write.

<a name="entry-api-uo-booksetpagetext-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-booksetpagetext-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.BookSetPageText");
UO.BookSetPageText(2, "Camp A");
```

<a name="entry-api-uo-booksetpagetext-1-direct-application---direct-script"></a>
#### 1. Direct application - direct script

**Parameters and execution flow:**

- All examples assume that the required book is already open, the required pages have been received, and the book is being edited for recording. The numbers 1, 2 and 3 are page numbers; make sure they exist. Text/names are for demonstration purposes.

```csharp
UO.BookSetPageText(2, "Camp A");
```

<a name="entry-api-uo-booksetpagetext-2-practice-scenario---scenario-function"></a>
#### 2. Practice Scenario - Scenario Function

**Parameters and execution flow:**

- All examples assume that the required book is already open, the required pages have been received, and the book is being edited for recording. The numbers 1, 2 and 3 are page numbers; make sure they exist. Text/names are for demonstration purposes.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.BookSetPageText(1, "Supplies" + Chr(10) + "Bandages" + Chr(10) + "Food");
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

<a name="entry-api-uo-booksetpagetext-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- All examples assume that the required book is already open, the required pages have been received, and the book is being edited for recording. The numbers 1, 2 and 3 are page numbers; make sure they exist. Text/names are for demonstration purposes.
- The auxiliary function is shown in its entirety. Its true means only performing a local check and call; it does not return confirmation of the recording by the server.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var requested = AppendNote(1, "Return before night");
        return null;
    }

    dynamic AppendNote(dynamic page, dynamic line)
    {
        if (Truth(Len(line) > 53))
        {
            return false;
        }

        var previous = UO.BookGetPageText(page);
        if (Truth(previous == ""))
        {
            UO.BookSetPageText(page, line);
            return true;
        }

        var lineCount = 1;
        for (int index = (int)(1); index <= Len(previous); index += (int)(1))
        {
            if (Truth(Mid(previous, index, 1) == Chr(10)))
            {
                lineCount = lineCount + 1;
            }
        }

        if (Truth(lineCount >= 10))
        {
            return false;
        }

        UO.BookSetPageText(page, previous + Chr(10) + line);
        return true;
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    string Mid(object? value, int start, int length = int.MaxValue)
    {
        string text = Convert.ToString(value) ?? "";
        int offset = Math.Clamp(start - 1, 0, text.Length);
        return text.Substring(offset, Math.Min(Math.Max(0, length), text.Length - offset));
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-booksetpagetext-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-booksetpagetext-uobooksetpagetextpage-text--uobooksetpagetextanyany"></a>
#### `UO.BookSetPageText(page, text)` — `UO.BookSetPageText(Any,Any)`

**Parameters:** `page` (Any), `text` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-1#helper-1e19e43953f9ca87).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetPageText`](EN-Runtime-Helpers-7#helper-73460fb3f74c0e45): `bridge.BookSetPageText(page + 1, state.BookPages[page])`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "booksetpagetext":

                {

                    int page = Math.Max(0, Arg(0) - 1);

                    while (state.BookPages.Count <= page) state.BookPages.Add(string.Empty);

                    state.BookPages[page] = Text(1);

                    bridge.BookSetPageText(page + 1, state.BookPages[page]);

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-booksettext"></a>

[Українська](UO-Commands-03#entry-api-uo-booksettext) · [Русский](RU-UO-Commands-03#entry-api-uo-booksettext) · [English](EN-UO-Commands-02#entry-api-uo-booksettext) · [Deutsch](DE-UO-Commands-02#entry-api-uo-booksettext) · [Français](FR-UO-Commands-02#entry-api-uo-booksettext) · [Italiano](IT-UO-Commands-02#entry-api-uo-booksettext) · [Español](ES-UO-Commands-02#entry-api-uo-booksettext) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-booksettext) · [日本語](JA-UO-Commands-03#entry-api-uo-booksettext) · [한국어](KO-UO-Commands-02#entry-api-uo-booksettext)

<a name="entry-api-uo-booksettext-uobooksettext"></a>
## UO.BookSetText

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-booksettext-c-signatures"></a>
### C# signatures

```csharp
void UO.BookSetText(object? text);
```

Writes text from the first page of an open editable book.

<a name="entry-api-uo-booksettext-parameters"></a>
### Parameters

- `text` — Text. The lines are separated by Chr(10); Chr(13) is removed. Up to 10 lines per page and 53 characters per line. The null character is prohibited.

<a name="entry-api-uo-booksettext-return-value"></a>
### Return value

void - no value. This is a write request, not true/false or a server confirmation. The server may prohibit editing.

<a name="entry-api-uo-booksettext-behavior"></a>
### Behavior

- First, open the desired book using a game action. The commands use the last opened book: ID book is not accepted. If you have multiple books, make sure you select the right one. Get reads already loaded pages and does not itself request the missing page.
- In the manager, the contents of the book are stored in the session and are available without graphics. Closing the game window saves the book and draft, opening it again restores them. Closing a workbook itself removes it from open workbooks; breaking the connection resets the server books.
- Changes are only available for the book you are editing. Invalid page or text that is too long is rejected. BookSetText checks all pages before first submission: an erroneous late page does not cause a partial write.
- BookSetText: Chr(12) explicitly separates pages. If Chr(12) is not present, every 10 lines form a page. The remaining old pages are not cleared: to completely replace them, first call BookClearText separately. Blank text replaces only the first page.

<a name="entry-api-uo-booksettext-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-booksettext-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.BookSetText");
UO.BookSetText("Camp A\nReturn home");
```

<a name="entry-api-uo-booksettext-1-direct-application---direct-script"></a>
#### 1. Direct application - direct script

**Parameters and execution flow:**

- All examples assume that the required book is already open, the required pages have been received, and the book is being edited for recording. The numbers 1, 2 and 3 are page numbers; make sure they exist. Text/names are for demonstration purposes.

```csharp
UO.BookSetText("Mining route" + Chr(10) + "Start at camp");

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

<a name="entry-api-uo-booksettext-2-practice-scenario---scenario-function"></a>
#### 2. Practice Scenario - Scenario Function

**Parameters and execution flow:**

- All examples assume that the required book is already open, the required pages have been received, and the book is being edited for recording. The numbers 1, 2 and 3 are page numbers; make sure they exist. Text/names are for demonstration purposes.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.BookSetText("Camp A" + Chr(12) + "Camp B" + Chr(12) + "Return home");
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

<a name="entry-api-uo-booksettext-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- All examples assume that the required book is already open, the required pages have been received, and the book is being edited for recording. The numbers 1, 2 and 3 are page numbers; make sure they exist. Text/names are for demonstration purposes.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        WriteRoute("Northern mine", "Bring bandages");
        return null;
    }

    void WriteRoute(dynamic destination, dynamic supplies)
    {
        var firstPage = "Destination" + Chr(10) + destination;
        var secondPage = "Supplies" + Chr(10) + supplies;
        UO.BookSetText(firstPage + Chr(12) + secondPage);
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-booksettext-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-booksettext-uobooksettexttext--uobooksettextany"></a>
#### `UO.BookSetText(text)` — `UO.BookSetText(Any)`

**Parameters:** `text` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-B#helper-b2e2c2aba8883238).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetText`](EN-Runtime-Helpers-0#helper-0c15188c1ae2b350): `bridge.BookSetText(bookText)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "booksettext":

                {

                    string bookText = Text(0) ?? string.Empty;

                    state.BookPages.Clear();

                    state.BookPages.AddRange(bookText.Split(new[] { '\f' }, StringSplitOptions.None));

                    bridge.BookSetText(bookText);

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-bow"></a>

[Українська](UO-Commands-03#entry-api-uo-bow) · [Русский](RU-UO-Commands-03#entry-api-uo-bow) · [English](EN-UO-Commands-02#entry-api-uo-bow) · [Deutsch](DE-UO-Commands-02#entry-api-uo-bow) · [Français](FR-UO-Commands-02#entry-api-uo-bow) · [Italiano](IT-UO-Commands-02#entry-api-uo-bow) · [Español](ES-UO-Commands-02#entry-api-uo-bow) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-bow) · [日本語](JA-UO-Commands-03#entry-api-uo-bow) · [한국어](KO-UO-Commands-02#entry-api-uo-bow)

<a name="entry-api-uo-bow-uobow"></a>
## UO.Bow

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-bow-c-signatures"></a>
### C# signatures

```csharp
void UO.Bow();
```

Sends the bow character's action via GameActions.EmoteAction.

<a name="entry-api-uo-bow-parameters"></a>
### Parameters

There are no parameters.

<a name="entry-api-uo-bow-return-value"></a>
### Return value

void - no return value.

<a name="entry-api-uo-bow-behavior"></a>
### Behavior

- This is the character's animation/action. The command does not return a server confirmation and does not wait for the animation to finish.

<a name="entry-api-uo-bow-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-bow-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.Bow");
UO.Bow();
```

<a name="entry-api-uo-bow-1-bow---direct-script"></a>
#### 1. Bow - direct script

**Parameters and execution flow:**

- Send one bow.

```csharp
UO.Bow();
```

<a name="entry-api-uo-bow-2-bow-when-connecting---script-function"></a>
#### 2. Bow when connecting - script function

**Parameters and execution flow:**

- Checking the connection precedes sending the action.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        UO.Bow();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-bow-3-hello-procedure---script-class"></a>
#### 3. Hello Procedure - Script Class

**Parameters and execution flow:**

- The fully declared procedure dispatches the same action.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        Greet();
        return null;
    }

    void Greet()
    {
        UO.Bow();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-bow-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-bow-uobow--uobow"></a>
#### `UO.Bow()` — `UO.Bow()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-B#helper-b5c49ece93be294e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Bow`](EN-Runtime-Helpers-7#helper-7e1c42317e683b25): `bridge.Bow()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "bow": bridge.Bow(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-buy"></a>

<a name="entry-api-uo-buy-uo-buy"></a>
<a name="entry-api-uo-buy-uobuy"></a>
## UO.Buy

[Entry-point implementation](EN-Runtime-Entry-Points#entry-uo-buy)

[Українська](UO-Topic-shops-vendors#uo-buy) · [English](EN-UO-Topic-shops-vendors#uo-buy) · [Русский](RU-UO-Topic-shops-vendors#uo-buy) · [Deutsch](DE-UO-Topic-shops-vendors#uo-buy) · [Français](FR-UO-Topic-shops-vendors#uo-buy) · [Italiano](IT-UO-Topic-shops-vendors#uo-buy) · [Español](ES-UO-Topic-shops-vendors#uo-buy) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-buy) · [日本語](JA-UO-Topic-shops-vendors#uo-buy) · [한국어](KO-UO-Topic-shops-vendors#uo-buy)

<a name="entry-api-uo-buy-c-signatures"></a>
### C# signatures

```csharp
void UO.Buy(object? type);
void UO.Buy(object? type, object? color);
void UO.Buy(object? type, object? color, object? quantity);
void UO.Buy(object? type, object? color, object? quantity, object? maxPrice);
void UO.Buy(object? type, object? color, object? quantity, object? maxPrice, object? name);
```

<a name="entry-api-uo-buy-purpose"></a>
### Purpose

Creates, updates or removes a rule in this execution’s default list. A new rule is enabled, but a disabled list is not automatically enabled. Graphical profile settings do not change.

<a name="entry-api-uo-buy-parameters"></a>
### Parameters

- `type` / `itemType` — Exact item graphic/type, 0…65535, not a serial.
- `color` / `itemColor` — -1 or 65535 means any color; 0 means uncolored. Use 0…65534 for an exact hue.
- `quantity` — A positive unit limit per offer, capped at 65535. Zero or a negative value removes the rule, unlike Amount=0 in the typed DTO. This is not a target backpack balance.
- `maxPrice` / `price` — Maximum unit price in a vendor offer; 0 is unlimited. Unused for looting.
- `name` — Optional case-insensitive name substring; empty matches any name.

Default: `color=-1`, `quantity=1`, `maxPrice=0`, `name=""`.

<a name="entry-api-uo-buy-return-value"></a>
### Return value

`void`. it does not confirm a server outcome.

<a name="entry-api-uo-buy-ownership"></a>
### Ownership

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

<a name="entry-api-uo-buy-actual-behavior"></a>
### Actual behavior

The controller processes an actual vendor offer received from the server, applies quantity/price limits and sends a buy/sell request. A getter does not open trading. Delay is scheduled after a request; it is not Wait and does not reschedule an existing deadline. Script automation ends when its run completes or is stopped. Keep the run active for the intended actions; a script that only configures rules and returns does not leave a background controller.

Script automation runs while its execution is active; completion or Stop removes its controller. In the example, 5000 is a wait in milliseconds during which you manually open the desired NPC offer. Configuring a rule neither opens trading nor confirms a transaction.

Rules from every enabled list (`Enabled=true`) are processed, independently of which list the GUI editor displays. The `default` list is preserved; orphaned list references are recovered as disabled lists.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="entry-api-uo-buy-standalone-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
UO.Buy(0x0E21);
UO.Wait(5000);
```

```csharp
UO.Buy(0x0E21, -1, 10, 4, "");
UO.Wait(5000);
UO.Buy(0x0E21, -1, 0);
```

<a name="entry-api-uo-buy-through-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,Buy 0x0E21 -1 10 4 ""
```

[Buying and selling: rule owners and vendor offers](EN-Shop-Lists)


<a name="entry-api-uo-calcdir"></a>

<a name="entry-api-uo-calcdir-uocalcdir"></a>
## UO.CalcDir

[Українська](UO-Topic-movement#uo-calcdir) · [Русский](RU-UO-Topic-movement#uo-calcdir) · [English](EN-UO-Topic-movement#uo-calcdir) · [Deutsch](DE-UO-Topic-movement#uo-calcdir) · [Français](FR-UO-Topic-movement#uo-calcdir) · [Italiano](IT-UO-Topic-movement#uo-calcdir) · [Español](ES-UO-Topic-movement#uo-calcdir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-calcdir) · [日本語](JA-UO-Topic-movement#uo-calcdir) · [한국어](KO-UO-Topic-movement#uo-calcdir)

<a name="entry-api-uo-calcdir-uo-calcdir-c-signatures"></a>
<a name="entry-api-uo-calcdir-c-signatures"></a>
### C# signatures

```csharp
int UO.CalcDir(object? xfrom, object? yfrom, object? xto, object? yto);
```

Calculates the direction from one world point to another. The character does not move.

<a name="entry-api-uo-calcdir-uo-calcdir-parameters"></a>
<a name="entry-api-uo-calcdir-parameters"></a>
### Parameters

- `xfrom` — X coordinate of the starting point.
- `yfrom` — Y coordinate of the starting point.
- `xto` — X coordinate of destination.
- `yto` — Y coordinate of destination.

<a name="entry-api-uo-calcdir-uo-calcdir-return-value"></a>
<a name="entry-api-uo-calcdir-return-value"></a>
### Return value

int — direction code: 0=north, 1=northeast, 2=east, 3=southeast, 4=south, 5=southwest, 6=west, 7=northwest. Matching points give 100. This is not a bool: 0 means north, not failure; 1 means northeast, not success. Do not pass 100 to the step command as a direction.

<a name="entry-api-uo-calcdir-uo-calcdir-behavior"></a>
<a name="entry-api-uo-calcdir-behavior"></a>
### Behavior

- Calculate coordinates only: no batches, no waiting, no map loading, no obstacle checking, no Z, no world map. The team does not search for a passable route and does not guarantee the achievement of the goal. The points must belong to the same coordinate system; avoiding obstacles can lengthen the path.
- All four parameters are needed. Send world coordinates int in the documented range 0..65535. object? in the signature indicates a universal adapter, not the item's ID. These commands do not have default values, coordinates inside the chest, fifth Z and overload with one object.
- The original coordinates are subtracted from the destination coordinates, then the signs of the differences are checked. Decreasing Y is north, increasing X is east. If both coordinates change, the diagonal is chosen regardless of the magnitude of the differences. If both differences are zero - 100.

<a name="entry-api-uo-calcdir-uo-calcdir-standalone-c-scripts"></a>
<a name="entry-api-uo-calcdir-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-calcdir-uo-calcdir-simple-example"></a>
<a name="entry-api-uo-calcdir-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.CalcDir(100, 100, 101, 100);
UO.Print("CalcDir: " + Convert.ToString(result));
```

<a name="entry-api-uo-calcdir-uo-calcdir-1-direct-calculation---direct-script"></a>
<a name="entry-api-uo-calcdir-1-direct-calculation---direct-script"></a>
#### 1. Direct calculation - direct script

**Parameters and execution flow:**

- Origin (100,100), destination (101,100): X increases, Y does not change. Main returns int 2 - east. The move command is not called.
- int — direction code: 0=north, 1=northeast, 2=east, 3=southeast, 4=south, 5=southwest, 6=west, 7=northwest. Matching points give 100. This is not a bool: 0 means north, not failure; 1 means northeast, not success. Do not pass 100 to the step command as a direction.
- The original coordinates are subtracted from the destination coordinates, then the signs of the differences are checked. Decreasing Y is north, increasing X is east. If both coordinates change, the diagonal is chosen regardless of the magnitude of the differences. If both differences are zero - 100.

```csharp
return UO.CalcDir(100,100,101,100);
```

<a name="entry-api-uo-calcdir-uo-calcdir-2-correctly-checking-the-result-is-a-function-of-the-script"></a>
<a name="entry-api-uo-calcdir-2-correctly-checking-the-result-is-a-function-of-the-script"></a>
#### 2. Correctly checking the result is a function of the script

**Parameters and execution flow:**

- Both points are equal (100,100). direction=100 means a match, so Main returns string "already there". At different points, another branch will work. It is 100 that is checked, not true.
- int — direction code: 0=north, 1=northeast, 2=east, 3=southeast, 4=south, 5=southwest, 6=west, 7=northwest. Matching points give 100. This is not a bool: 0 means north, not failure; 1 means northeast, not success. Do not pass 100 to the step command as a direction.
- The original coordinates are subtracted from the destination coordinates, then the signs of the differences are checked. Decreasing Y is north, increasing X is east. If both coordinates change, the diagonal is chosen regardless of the magnitude of the differences. If both differences are zero - 100.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var direction = UO.CalcDir(100, 100, 100, 100);
    if (Truth(direction == 100))
    {
        return "already there";
    }

    return "different point";
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-calcdir-uo-calcdir-3-full-script-parsing---script-class"></a>
<a name="entry-api-uo-calcdir-3-full-script-parsing---script-class"></a>
#### 3. Full script parsing - script class

**Parameters and execution flow:**

- When going from (20,20) to (19,21), X decreases, Y increases: UO.CalcDir returns 5. RebuildDirection shows all branches of this algorithm and also gives 5. Main returns "5:5". All four assistant parameters have the same coordinate meaning.
- int — direction code: 0=north, 1=northeast, 2=east, 3=southeast, 4=south, 5=southwest, 6=west, 7=northwest. Matching points give 100. This is not a bool: 0 means north, not failure; 1 means northeast, not success. Do not pass 100 to the step command as a direction.
- The original coordinates are subtracted from the destination coordinates, then the signs of the differences are checked. Decreasing Y is north, increasing X is east. If both coordinates change, the diagonal is chosen regardless of the magnitude of the differences. If both differences are zero - 100.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var actual = UO.CalcDir(20, 20, 19, 21);
        var rebuilt = RebuildDirection(20, 20, 19, 21);
        return Convert.ToString(actual) + ":" + Convert.ToString(rebuilt);
        return null;
    }

    dynamic RebuildDirection(dynamic Xfrom, dynamic Yfrom, dynamic Xto, dynamic Yto)
    {
        var dx = Xto - Xfrom;
        var dy = Yto - Yfrom;
        if (Truth(dx == 0) && Truth(dy == 0))
        {
            return 100;
        }

        if (Truth(dx == 0))
        {
            if (Truth(dy < 0))
            {
                return 0;
            }

            return 4;
        }

        if (Truth(dy == 0))
        {
            if (Truth(dx > 0))
            {
                return 2;
            }

            return 6;
        }

        if (Truth(dx > 0))
        {
            if (Truth(dy < 0))
            {
                return 1;
            }

            return 3;
        }

        if (Truth(dy > 0))
        {
            return 5;
        }

        return 7;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-calcdir-uo-calcdir-command-implementation"></a>
<a name="entry-api-uo-calcdir-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-calcdir-uo-calcdir-uocalcdirxfrom-yfrom-xto-yto--uocalcdiranyanyanyany"></a>
<a name="entry-api-uo-calcdir-uocalcdirxfrom-yfrom-xto-yto--uocalcdiranyanyanyany"></a>
#### `UO.CalcDir(xfrom, yfrom, xto, yto)` — `UO.CalcDir(Any,Any,Any,Any)`

**Parameters:** `xfrom` (Any), `yfrom` (Any), `xto` (Any), `yto` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-3#helper-32ffd4a835a5d606).
- [`InjectionScript.Runtime.InjectionApiUO.CalculateDirection`](EN-Runtime-Helpers-6#helper-6ae8d30e9c9f4c69): `CalculateDirection(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "calcdir": return new InjectionValue(CalculateDirection(Arg(0), Arg(1), Arg(2), Arg(3)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-calcdir-uo-cancelmove"></a>


<a name="entry-api-uo-callsub"></a>

[Українська](UO-Commands-03#entry-api-uo-callsub) · [Русский](RU-UO-Commands-03#entry-api-uo-callsub) · [English](EN-UO-Commands-02#entry-api-uo-callsub) · [Deutsch](DE-UO-Commands-03#entry-api-uo-callsub) · [Français](FR-UO-Commands-03#entry-api-uo-callsub) · [Italiano](IT-UO-Commands-03#entry-api-uo-callsub) · [Español](ES-UO-Commands-03#entry-api-uo-callsub) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-callsub) · [日本語](JA-UO-Commands-03#entry-api-uo-callsub) · [한국어](KO-UO-Commands-03#entry-api-uo-callsub)

<a name="entry-api-uo-callsub-uocallsub"></a>
## UO.CallSub

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-callsub-c-signatures"></a>
### C# signatures

```csharp
void UO.CallSub(object? subrutineName);
```

Launches the C# delegate previously registered in the current execution via RegisterRoutine(name, handler). The call returns control before the helper completes; One registered task cannot be imposed on itself.

<a name="entry-api-uo-callsub-parameters"></a>
### Parameters

- `subrutineName` is the string name given by RegisterRoutine. Whitespace around the edges is removed; Registered name searches are not case sensitive.

<a name="entry-api-uo-callsub-return-value"></a>
### Return value

void - no result; an unknown name CallSub causes an error, and re-running an already active name is skipped.

<a name="entry-api-uo-callsub-behavior"></a>
### Behavior

`UO.FunRunning(name) == 0` can also occur immediately after cancellation is requested. It does not mean the previous callback has finished its `finally` block. Another `CallSub` or `Exec` for the same local name is skipped until the previous worker actually exits.

- Registration and tasks belong to the same execution. Another character, profile or subsequent run has its own registry.
- RegisterRoutine accepts `Action`, `Func<Task>`, or a delegate with an array of string arguments to Exec. Removing the registration does not run the code and prevents further searches for the name.
- The main script must remain active while its helpers are needed: after its completion, tasks are canceled and registrations and subscriptions are released.
- FunRunning is not a manager index. GetScriptsList and GetScriptState describe independent file launches; the local callback does not receive a separate index.
- The callback error is passed to the main script at the next check. WaitAsync, UO.Wait and instrumented C# loops support pause, cancel and event queue processing.

<a name="entry-api-uo-callsub-uploaded-c-files"></a>
### Uploaded C#-files

In addition to local delegates, the current manager supports explicitly loaded C#-entries with a key like Child.csx::Main. SubExists and FunRunning accept such a key; CallSub runs the file without Args, and Exec("exec Child.csx::Main 'north gate' 42") passes Args. The key with spaces is enclosed in quotes inside Exec. A unique short name is acceptable, an ambiguous name does not pick a random file. Local registration takes precedence. A file launch gets its own context and lifetime in the current world/manager; local delegates belong to the execution that registered them.

<a name="entry-api-uo-callsub-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-callsub-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

```csharp
RegisterRoutine("Hello", () => UO.Print("Hello from a routine"));
UO.CallSub("Hello");
while (UO.FunRunning("Hello") != 0) await WaitAsync(25);
```

<a name="entry-api-uo-callsub-1-start-observer-and-continue-main---direct-script"></a>
#### 1. Start observer and continue Main - direct script

**Parameters and execution flow:**

- WeightWatch is the name of the procedure below. Main returns 77 without waiting for three samples; 77 is the result of Main, not CallSub.
- Save the example as a separate file, load it into IDE/manager and run Main so that the rest of the procedures end up in the directory. WeightWatch/ManaWatch - training procedures fully defined here: three weight/mana measurements with an interval of UO.Wait(1000), that is, 1000 ms, output only when entering the world. This is not continuous monitoring; a pause can prolong time. For the example with two tasks, simultaneous launch of procedures must be allowed.

```csharp
var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
UO.CallSub("WeightWatch");
while (UO.FunRunning("WeightWatch") != 0) await WaitAsync(25);
return 77;

void WeightWatch()
{
    dynamic sample = 0;
    for (sample = (int)(1); sample <= 3; sample += (int)(1))
    {
        if (Truth(UO.Connected()))
        {
            UO.Print("Weight: " + Convert.ToString(UO.Weight()));
        }
        UO.Wait(1000);
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-callsub-2-do-not-restart-an-active-or-suspended-task---script-function"></a>
#### 2. Do not restart an active or suspended task - script function

**Parameters and execution flow:**

- StartIfIdle checks the definition first, then the activity. false means the request was not sent. true means only the request CallSub was sent, not confirmation of start or completion.
- Save the example as a separate file, load it into IDE/manager and run Main so that the rest of the procedures end up in the directory. WeightWatch/ManaWatch - training procedures fully defined here: three weight/mana measurements with an interval of UO.Wait(1000), that is, 1000 ms, output only when entering the world. This is not continuous monitoring; a pause can prolong time. For the example with two tasks, simultaneous launch of procedures must be allowed.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
    var launched = StartIfIdle("WeightWatch");
    while (UO.FunRunning("WeightWatch") != 0)
        await WaitAsync(25);
    return launched;
    return null;
}

dynamic StartIfIdle(dynamic name)
{
    if (!(Truth(UO.SubExists(name))))
    {
        return false;
    }

    if (Truth(UO.FunRunning(name)))
    {
        return false;
    }

    UO.CallSub(name);
    return true;
}

void WeightWatch()
{
    dynamic sample = 0;
    for (sample = (int)(1); sample <= 3; sample += (int)(1))
    {
        if (Truth(UO.Connected()))
        {
            UO.Print("Weight: " + Convert.ToString(UO.Weight()));
        }

        UO.Wait(1000);
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-callsub-3-two-independent-observers---scenario-class"></a>
#### 3. Two Independent Observers - Scenario Class

**Parameters and execution flow:**

- The first CallSub starts WeightWatch, the second - ManaWatch. The runs are independent and do not exchange local variables; the order of their output is not guaranteed.
- Save the example as a separate file, load it into IDE/manager and run Main so that the rest of the procedures end up in the directory. WeightWatch/ManaWatch - training procedures fully defined here: three weight/mana measurements with an interval of UO.Wait(1000), that is, 1000 ms, output only when entering the world. This is not continuous monitoring; a pause can prolong time. For the example with two tasks, simultaneous launch of procedures must be allowed.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
        var registrationManaWatch = RegisterRoutine("ManaWatch", ManaWatch);
        UO.CallSub("WeightWatch");
        UO.CallSub("ManaWatch");
        while (UO.FunRunning("WeightWatch") != 0 || UO.FunRunning("ManaWatch") != 0)
            await WaitAsync(25);
        return null;
    }

    void WeightWatch()
    {
        dynamic sample = 0;
        for (sample = (int)(1); sample <= 3; sample += (int)(1))
        {
            if (Truth(UO.Connected()))
            {
                UO.Print("Weight: " + Convert.ToString(UO.Weight()));
            }

            UO.Wait(1000);
        }
    }

    void ManaWatch()
    {
        dynamic sample = 0;
        for (sample = (int)(1); sample <= 3; sample += (int)(1))
        {
            if (Truth(UO.Connected()))
            {
                UO.Print("Mana: " + Convert.ToString(UO.Mana()));
            }

            UO.Wait(1000);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-callsub-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-callsub-uocallsubsubrutinename--uocallsubstring"></a>
#### `UO.CallSub(subrutineName)` — `UO.CallSub(String)`

**Parameters:** `subrutineName` (String)

**Result:** `void` / `Unit`.

**During a call:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](EN-Runtime-Helpers-C#helper-caa7d4eeab0ee40d).
- [`InjectionScript.Runtime.InjectionApiUO.CallSub`](EN-Runtime-Helpers-B#helper-b956df90f4c1f5ef).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exec`](EN-Runtime-Helpers-6#helper-69fd37d20bf83ac7): `bridge.Exec(subrutineName)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "CallSub":
                string called = Convert.ToString(arguments[0]) ?? "";
                if (Exists(called)) Start(called);
                else if (events is ICSharpScriptHost host && host.HasCSharpScript(called)) host.ExecuteCSharpScript("exec \"" + called + "\"");
                else throw new ArgumentException($"Register the C# routine or load a C# script entry named '{called}' before calling it.");
                return true;
```

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void CallSub(string subrutineName) => bridge.Exec(subrutineName);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-canchangename"></a>

[Українська](UO-Commands-03#entry-api-uo-canchangename) · [Русский](RU-UO-Commands-03#entry-api-uo-canchangename) · [English](EN-UO-Commands-02#entry-api-uo-canchangename) · [Deutsch](DE-UO-Commands-03#entry-api-uo-canchangename) · [Français](FR-UO-Commands-03#entry-api-uo-canchangename) · [Italiano](IT-UO-Commands-03#entry-api-uo-canchangename) · [Español](ES-UO-Commands-03#entry-api-uo-canchangename) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-canchangename) · [日本語](JA-UO-Commands-03#entry-api-uo-canchangename) · [한국어](KO-UO-Commands-03#entry-api-uo-canchangename)

<a name="entry-api-uo-canchangename-uocanchangename"></a>
## UO.CanChangeName

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-canchangename-c-signatures"></a>
### C# signatures

```csharp
int UO.CanChangeName(object? id);
```

Checks the client's known sign of the ability to rename mobile.

<a name="entry-api-uo-canchangename-parameters"></a>
### Parameters

- `id` — Mandatory serial/ID of a specific object: int, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not a graphic/type. Unspecified name resolves to 0; the command does not open any new target. The argument is required; for yourself, pass self.

<a name="entry-api-uo-canchangename-return-value"></a>
### Return value

int 1 — the loaded mobile has the attribute IsRenamable. int 0 - the attribute is missing, the object is not mobile, unknown or deleted. This is the last server permission, for example for a pet. The command does not rename the object and does not guarantee that a subsequent request will be accepted by the server.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="entry-api-uo-canchangename-behavior"></a>
### Behavior

- The local client model is read; There are no requests to the server, no waiting or moving.
- The result refers to the moment of reading. After UO.Wait or other action, the object and its flags may change.
- This is the last server permission, for example for a pet. The command does not rename the object and does not guarantee that a subsequent request will be accepted by the server.

<a name="entry-api-uo-canchangename-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-canchangename-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.CanChangeName("self");
UO.Print("CanChangeName: " + Convert.ToString(result));
```

<a name="entry-api-uo-canchangename-1-check-your-own-state---direct-script"></a>
#### 1. Check your own state - direct script

**Parameters and execution flow:**

- The self argument explicitly selects its character. state - 1/0 only.
- This is the last server permission, for example for a pet. The command does not rename the object and does not guarantee that a subsequent request will be accepted by the server.

```csharp
var state = UO.CanChangeName("self");
if (Truth(state))
{
    UO.Print("Rename permission flag is present");
}
else
{
    UO.Print("Rename permission flag is absent");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-canchangename-2-check-selected-mobile---script-function"></a>
#### 2. Check selected mobile - script function

**Parameters and execution flow:**

- IsNpc excludes subject and unknown object. target stores one serial, not a live link to a changing lasttarget.
- The result refers to the field IsRenamable. The data is updated only after the client receives the appropriate state.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.CanChangeName(target);
        UO.Print("Selected mobile state 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-canchangename-3-compare-state-before-and-after-pause---script-class"></a>
#### 3. Compare state before and after pause - script class

**Parameters and execution flow:**

- UO.Wait(500) — pause in milliseconds. After it, it is separately checked that mobile still exists.
- Two photographs are compared. Intermediate changes may be missed, and this is not a continuous subscription to server events.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.IsNPC(target)))
        {
            var before = UO.CanChangeName(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.CanChangeName(target);
                if (Truth(before != after))
                {
                    UO.Print("Flag changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
                }
            }
            else
            {
                UO.Print("Mobile left the local world");
            }
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-canchangename-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-canchangename-uocanchangenameid--uocanchangenameany"></a>
#### `UO.CanChangeName(id)` — `UO.CanChangeName(Any)`

**Parameters:** `id` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.CanChangeName`](EN-Runtime-Helpers-E#helper-ef0b888b7853bffc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CanChangeName`](EN-Runtime-Helpers-4#helper-44335a6fff696da5): `bridge.CanChangeName(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int CanChangeName(InjectionValue id) => bridge.CanChangeName(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-cancelallmenuhooks"></a>

[Українська](UO-Commands-03#entry-api-uo-cancelallmenuhooks) · [Русский](RU-UO-Commands-03#entry-api-uo-cancelallmenuhooks) · [English](EN-UO-Commands-02#entry-api-uo-cancelallmenuhooks) · [Deutsch](DE-UO-Commands-03#entry-api-uo-cancelallmenuhooks) · [Français](FR-UO-Commands-03#entry-api-uo-cancelallmenuhooks) · [Italiano](IT-UO-Commands-03#entry-api-uo-cancelallmenuhooks) · [Español](ES-UO-Commands-03#entry-api-uo-cancelallmenuhooks) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-cancelallmenuhooks) · [日本語](JA-UO-Commands-03#entry-api-uo-cancelallmenuhooks) · [한국어](KO-UO-Commands-03#entry-api-uo-cancelallmenuhooks)

<a name="entry-api-uo-cancelallmenuhooks-uocancelallmenuhooks"></a>
## UO.CancelAllMenuHooks

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-cancelallmenuhooks-c-signatures"></a>
### C# signatures

```csharp
void UO.CancelAllMenuHooks();
```

Removes all registered automatic hooks from old client server menus.

<a name="entry-api-uo-cancelallmenuhooks-parameters"></a>
### Parameters

There are no parameters.

<a name="entry-api-uo-cancelallmenuhooks-return-value"></a>
### Return value

void - no return value.

<a name="entry-api-uo-cancelallmenuhooks-behavior"></a>
### Behavior

- Calls ClearMenuHooks manager. Single and persistent selection rules are removed, including AutoMenu and WaitMenu. This command does not close already open menus; CloseMenu is used for this.

<a name="entry-api-uo-cancelallmenuhooks-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-cancelallmenuhooks-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.CancelAllMenuHooks");
UO.CancelAllMenuHooks();
```

<a name="entry-api-uo-cancelallmenuhooks-1-remove-all-hooks---direct-script"></a>
#### 1. Remove all hooks - direct script

**Parameters and execution flow:**

- Removal applies to the entire set of client menu hooks.

```csharp
UO.CancelAllMenuHooks();
```

<a name="entry-api-uo-cancelallmenuhooks-2-restrict-action-automenu---script-function"></a>
#### 2. Restrict action AutoMenu - script function

**Parameters and execution flow:**

- The hook is immediately removed; future matched menus are no longer automatically selected.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AutoMenu("Choose material", "Iron");
    UO.CancelAllMenuHooks();
    return null;
}
```

<a name="entry-api-uo-cancelallmenuhooks-3-stop-automatic-selection-and-close-menu---script-class"></a>
#### 3. Stop automatic selection and close menu - script class

**Parameters and execution flow:**

- The first command removes hooks; the second separately cancels open old menus.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.CancelAllMenuHooks();
        UO.CloseMenu();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-cancelallmenuhooks-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-cancelallmenuhooks-uocancelallmenuhooks--uocancelallmenuhooks"></a>
#### `UO.CancelAllMenuHooks()` — `UO.CancelAllMenuHooks()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-5#helper-5d0fb477b04eb64e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMenuHooks`](EN-Runtime-Helpers-4#helper-4093f957f4a9f620): `bridge.ClearMenuHooks()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "cancelallmenuhooks": bridge.ClearMenuHooks(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-cancelmove"></a>

<a name="entry-api-uo-cancelmove-uocancelmove"></a>
## UO.CancelMove

[Українська](UO-Topic-movement#uo-cancelmove) · [Русский](RU-UO-Topic-movement#uo-cancelmove) · [English](EN-UO-Topic-movement#uo-cancelmove) · [Deutsch](DE-UO-Topic-movement#uo-cancelmove) · [Français](FR-UO-Topic-movement#uo-cancelmove) · [Italiano](IT-UO-Topic-movement#uo-cancelmove) · [Español](ES-UO-Topic-movement#uo-cancelmove) · [繁體中文](ZH-TW-UO-Topic-movement#uo-cancelmove) · [日本語](JA-UO-Topic-movement#uo-cancelmove) · [한국어](KO-UO-Topic-movement#uo-cancelmove)

<a name="entry-api-uo-cancelmove-uo-cancelmove-c-signatures"></a>
<a name="entry-api-uo-cancelmove-c-signatures"></a>
### C# signatures

```csharp
void UO.CancelMove();
```

Calls `UO.MoveOff()` to set the current execution’s legacy `MoveEnabled` flag to `false`.

<a name="entry-api-uo-cancelmove-uo-cancelmove-parameters"></a>
<a name="entry-api-uo-cancelmove-parameters"></a>
### Parameters

There are no parameters.

<a name="entry-api-uo-cancelmove-uo-cancelmove-return-value"></a>
<a name="entry-api-uo-cancelmove-return-value"></a>
### Return value

void - no return value.

<a name="entry-api-uo-cancelmove-uo-cancelmove-behavior"></a>
<a name="entry-api-uo-cancelmove-behavior"></a>
### Behavior

- Calls `UO.MoveOff()` to set the current execution’s legacy `MoveEnabled` flag to `false`. `UO.MoveOn()` sets the flag back to `true`. Call `UO.MoverStop()` to stop an active `Follow` or route.

<a name="entry-api-uo-cancelmove-uo-cancelmove-standalone-c-scripts"></a>
<a name="entry-api-uo-cancelmove-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-cancelmove-uo-cancelmove-simple-example"></a>
<a name="entry-api-uo-cancelmove-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.CancelMove");
UO.CancelMove();
```

<a name="entry-api-uo-cancelmove-uo-cancelmove-1-deny-movement---direct-script"></a>
<a name="entry-api-uo-cancelmove-1-set-moveenabled-to-false--direct-script"></a>
#### 1. Set MoveEnabled to false — direct script

**Parameters and execution flow:**

- `UO.CancelMove()` → `MoveEnabled=false`.

```csharp
UO.CancelMove();
```

<a name="entry-api-uo-cancelmove-uo-cancelmove-2-allow-movement-again---script-function"></a>
<a name="entry-api-uo-cancelmove-2-restore-moveenabled--script-function"></a>
#### 2. Restore MoveEnabled — script function

**Parameters and execution flow:**

- `UO.MoveOn()` sets the flag back to `true`.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CancelMove();
    UO.MoveOn();
    return null;
}
```

<a name="entry-api-uo-cancelmove-uo-cancelmove-3-protective-stop-on-no-connection---script-class"></a>
<a name="entry-api-uo-cancelmove-3-protective-stop-on-no-connection---script-class"></a>
#### 3. Protective Stop on No Connection - Script Class

**Parameters and execution flow:**

- Call `UO.MoverStop()` to stop an active `Follow` or route.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (!(Truth(UO.Connected())))
        {
            UO.CancelMove();
            UO.MoverStop();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-cancelmove-uo-cancelmove-command-implementation"></a>
<a name="entry-api-uo-cancelmove-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-cancelmove-uo-cancelmove-uocancelmove--uocancelmove"></a>
<a name="entry-api-uo-cancelmove-uocancelmove--uocancelmove"></a>
#### `UO.CancelMove()` — `UO.CancelMove()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-0#helper-0b81f3e8d845601e).
- [`InjectionScript.Runtime.InjectionApiUO.MoveOff`](EN-Runtime-Helpers-E#helper-ea8c1cf03da978bf): `MoveOff()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "cancelmove": MoveOff(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-cancelmove-uo-dir"></a>


<a name="entry-api-uo-canceltrade"></a>

[Українська](UO-Commands-03#entry-api-uo-canceltrade) · [Русский](RU-UO-Commands-03#entry-api-uo-canceltrade) · [English](EN-UO-Commands-02#entry-api-uo-canceltrade) · [Deutsch](DE-UO-Commands-03#entry-api-uo-canceltrade) · [Français](FR-UO-Commands-03#entry-api-uo-canceltrade) · [Italiano](IT-UO-Commands-03#entry-api-uo-canceltrade) · [Español](ES-UO-Commands-03#entry-api-uo-canceltrade) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-canceltrade) · [日本語](JA-UO-Commands-03#entry-api-uo-canceltrade) · [한국어](KO-UO-Commands-03#entry-api-uo-canceltrade)

<a name="entry-api-uo-canceltrade-uocanceltrade"></a>
## UO.CancelTrade

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-canceltrade-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.CancelTrade(object? tradeNum);
```

Cancels the selected exchange and closes its window.

<a name="entry-api-uo-canceltrade-parameters"></a>
### Parameters

- `tradeNum` — Integer: current window number from 1 to TradeCount(). 0 and negative values ​​are not allowed. This is not serial.

<a name="entry-api-uo-canceltrade-return-value"></a>
### Return value

int: 1 (condition met) - the window is found, closed and a cancellation request is sent via closing; 0 (condition not met) - no window. This is not waiting for a server response. Canceling the closed window again does not send the second packet.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="entry-api-uo-canceltrade-behavior"></a>
### Behavior

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade number windows with 1; TradeContainer/TradeOpponent/TradeName and all forms of TradeCheck - from 0. This is an obvious compatibility of this client: external reference books for different engines use different reference points.
- Reading is performed on the game thread using live windows of the current world. Closed windows do not count. Read calls do not send packets and do not wait for a response. The order of UI can change when opening, closing and moving the window to the top; the number is not a permanent identifier.
- ConfirmTrade and its TradeCheck record send the packet only when consent changes. Someone else's consent is determined by the server. CancelTrade sends the cancellation once. 1/true is local state/processing and not a guarantee of completion of the exchange. Names and both agreements do not prove that the composition of the items has not changed.

<a name="entry-api-uo-canceltrade-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-canceltrade-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.CancelTrade(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-canceltrade-1-direct-reading-or-action---direct-script"></a>
#### 1. Direct reading or action - direct script

**Parameters and execution flow:**

- The call is made once, the result is stored in value/result. 0 is the first index, 1 is the first number (see the syntax of this command). HEX shows numeric serial; Convert.ToString — number or string.

```csharp
var result = UO.CancelTrade(1);
if (Truth(Truth(result) == true))
{
    UO.Print("Local request processed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-canceltrade-2-other-script-and-options---script-function"></a>
#### 2. Other Script and Options - Script Function

**Parameters and execution flow:**

- ConfirmTrade and its TradeCheck record send the packet only when consent changes. Someone else's consent is determined by the server. CancelTrade sends the cancellation once. 1/true is local state/processing and not a guarantee of completion of the exchange. Names and both agreements do not prove that the composition of the items has not changed.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var tradeNumber = 2;
    if (Truth(UO.TradeCount() >= tradeNumber))
    {
        var result = UO.CancelTrade(tradeNumber);
        UO.Print(Convert.ToString(result));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-canceltrade-3-complete-helper-with-all-features---script-class"></a>
#### 3. Complete Helper with All Features - Script Class

**Parameters and execution flow:**

- The helper is given in full and is actually called from Main. Range/ID checks reduce the risk of error, but multiple calls are not atomic: the window can change between them. For action expectedPartner — saved serial character; this is not a review of the price or content of the exchange.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var expectedPartner = UO.GetTradeOpponent(1);
        var result = ApplyToPartner(1, expectedPartner);
        UO.Print(Convert.ToString(result));
        return null;
    }

    dynamic ApplyToPartner(dynamic tradeNumber, dynamic expectedPartner)
    {
        if (Truth(expectedPartner == 0))
        {
            return false;
        }

        if (Truth(UO.GetTradeOpponent(tradeNumber) != expectedPartner))
        {
            return false;
        }

        return UO.CancelTrade(tradeNumber);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-canceltrade-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-canceltrade-uocanceltradetradenum--uocanceltradeany"></a>
#### `UO.CancelTrade(tradeNum)` — `UO.CancelTrade(Any)`

**Parameters:** `tradeNum` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-6#helper-6adf0f3d34b02c99).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTrade`](EN-Runtime-Helpers-4#helper-475068583e9a6c9f): `bridge.CancelTrade(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "canceltrade": return new InjectionValue(bridge.CancelTrade(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-cancelwaittarget"></a>

[Українська](UO-Commands-03#entry-api-uo-cancelwaittarget) · [Русский](RU-UO-Commands-03#entry-api-uo-cancelwaittarget) · [English](EN-UO-Commands-02#entry-api-uo-cancelwaittarget) · [Deutsch](DE-UO-Commands-03#entry-api-uo-cancelwaittarget) · [Français](FR-UO-Commands-03#entry-api-uo-cancelwaittarget) · [Italiano](IT-UO-Commands-03#entry-api-uo-cancelwaittarget) · [Español](ES-UO-Commands-03#entry-api-uo-cancelwaittarget) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-cancelwaittarget) · [日本語](JA-UO-Commands-03#entry-api-uo-cancelwaittarget) · [한국어](KO-UO-Commands-03#entry-api-uo-cancelwaittarget)

<a name="entry-api-uo-cancelwaittarget-uocancelwaittarget"></a>
## UO.CancelWaitTarget

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-cancelwaittarget-c-signatures"></a>
### C# signatures

```csharp
void UO.CancelWaitTarget();
```

Clears prepared crosshair responses.

<a name="entry-api-uo-cancelwaittarget-parameters"></a>
### Parameters

There are no parameters.

<a name="entry-api-uo-cancelwaittarget-return-value"></a>
### Return value

void - no return value. Call on a separate line; do not use as true/false, serial or type. Metadata object? for compatible forms does not change the actual result of void.

<a name="entry-api-uo-cancelwaittarget-behavior"></a>
### Behavior

- Replies already sent to the server are not recalled.
- The open cursor remains active; it can be processed manually later.
- The queue is common to the client: its clearing applies to the prepared responses of all procedures.

<a name="entry-api-uo-cancelwaittarget-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-cancelwaittarget-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.CancelWaitTarget");
UO.CancelWaitTarget();
```

<a name="entry-api-uo-cancelwaittarget-1-unprepare---direct-script"></a>
#### 1. Unprepare - direct script

**Parameters and execution flow:**

- There are no arguments.
- The deferred response to self is removed.

```csharp
UO.WaitTargetSelf();
UO.CancelWaitTarget();
```

<a name="entry-api-uo-cancelwaittarget-2-replace-a-previously-prepared-point---script-function"></a>
#### 2. Replace a previously prepared point - script function

**Parameters and execution flow:**

- 1445/1690/0 is an example of a new point in the world.
- Old answers are removed before setting a new goal.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CancelWaitTarget();
    UO.WaitTargetXYZ(1445, 1690, 0);
    return null;
}
```

<a name="entry-api-uo-cancelwaittarget-3-refuse-after-timeout---script-class"></a>
#### 3. Refuse after timeout - script class

**Parameters and execution flow:**

- UO.Wait=1000 ms is a limitation of this example.
- The remaining queue is checked, not the success of the skill. If there is no server crosshair, the next foreign command will not receive the old response.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        UO.WaitTargetSelf();
        UO.UseSkill("Anatomy");
        await Delay(1000);
        if (Truth(UO.IsWaitTargetActive()))
        {
            UO.CancelWaitTarget();
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-cancelwaittarget-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-cancelwaittarget-uocancelwaittarget--uocancelwaittarget"></a>
#### `UO.CancelWaitTarget()` — `UO.CancelWaitTarget()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-8#helper-8a41c22f02754ec9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelWaitTarget`](EN-Runtime-Helpers-D#helper-d2b93e82972cdefd): `bridge.CancelWaitTarget()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "cancelwaittarget": bridge.CancelWaitTarget(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


