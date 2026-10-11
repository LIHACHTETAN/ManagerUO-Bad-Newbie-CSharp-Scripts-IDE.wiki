[Українська](API-UO-GetWord) · [Русский](RU-API-UO-GetWord) · [English](EN-API-UO-GetWord) · [Deutsch](DE-API-UO-GetWord) · [Français](FR-API-UO-GetWord) · [Italiano](IT-API-UO-GetWord) · [Español](ES-API-UO-GetWord) · [繁體中文](ZH-TW-API-UO-GetWord) · [日本語](JA-API-UO-GetWord) · [한국어](KO-API-UO-GetWord)

# UO.GetWord

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
string UO.GetWord(object? arg0, object? arg1);
string UO.GetWord(object? arg0, object? arg1, object? arg2);
```

Gets a single word or field from text. Useful for parsing coordinates, a list of priorities, or saved script settings.

## Parameters

- `value` — Source string. The function parses exactly the transmitted text: it does not read the magazine, file, equipment or world on its own.
- `wordIndex` — Whole index of the word from 0: 0 is the first, 1 is the second. A negative index and an index not less than the number of words return an empty string.
- `delimiter` — Optional delimiter. Without it, with "" or with a single space " ", the text is divided by any Unicode whitespace characters, including tabs and newlines. Another delimiter is the exact sequence in its entirety: "::" means two colons in a row, not every colon. Empty parts are discarded; non-empty parts are not trimmed.

## Return value

string — the selected non-empty part, or "" if there is no index. This is text, not ID, type or number: for number, check IsNumeric separately and convert the value.

## Behavior

- Works locally, without packages or game actions. GetWord and UO.GetWord call the same handler; GetWordCount and UO.GetWordCount are also the same. Each call re-splits the entire text. In the loop, save the quantity in advance; For large repeated parsing, it is better to store already parsed fields in an array. This is not a CSV parser: quotes do not protect delimiters, empty columns are lost.
- GetWord · GetWordCount · IsNumeric

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. UO.GetWord - 1 - direct script

**Parameters and execution flow:**

- ReadX receives the string "move 1445 1690". Tests three words and the name move; index 1 selects X. IsNumeric checks the text, Convert. ToInt32 returns 1445. This is just a breakdown of the setup; the character doesn't move. If the form is incorrect, -1 is returned.
- ReadX also requires the whole X in the range 0..65535 before Convert.ToInt32; NaN, infinity and fractional X are rejected. Y is not tested here.

```csharp
return ReadX("move   1445 1690");

dynamic ReadX(dynamic text)
{
    if (Truth(UO.GetWordCount(text) != 3))
    {
        return -1;
    }
    if (Truth(UO.GetWord(text, 0) != "move"))
    {
        return -1;
    }
    var xText = UO.GetWord(text, 1);
    if (!(Truth(IsNumeric(xText))))
    {
        return -1;
    }
    var x = Convert.ToDouble(xText);
    if (Truth(Convert.ToString(x) == "NaN") || Truth(x < 0) || Truth(x > 65535))
    {
        return -1;
    }
    if (Truth(x != Math.Truncate(x)))
    {
        return -1;
    }
    return Convert.ToInt32(x);
}

bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. UO.GetWord — 2 — script function

**Parameters and execution flow:**

- PriorityAt gets the list "mage||tank|archer|" and index=1. Separator | discards empty elements, so the result is tank. Names are arbitrary; here they do not register ClassMask or check clothing. Use the same division rules when counting and selecting.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    return PriorityAt("mage||tank|archer|", 1);
    return null;
}

dynamic PriorityAt(dynamic names, dynamic index)
{
    return UO.GetWord(names, index, "|");
}
```

### 3. UO.GetWord - 3 - scenario class

**Parameters and execution flow:**

- ReadPlace divides "Britain::Bank:west" with the exact delimiter ::. The index 1 returns Bank:west, leaving the inner single colon. If there are not exactly two non-empty parts, the helper returns "". Spaces around parts are preserved.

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
        return ReadPlace("Britain::Bank:west");
        return null;
    }

    dynamic ReadPlace(dynamic text)
    {
        if (Truth(UO.GetWordCount(text, "::") != 2))
        {
            return "";
        }

        return UO.GetWord(text, 1, "::");
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
