[Українська](API-UO-GetWordCount) · [Русский](RU-API-UO-GetWordCount) · [English](EN-API-UO-GetWordCount) · [Deutsch](DE-API-UO-GetWordCount) · [Français](FR-API-UO-GetWordCount) · [Italiano](IT-API-UO-GetWordCount) · [Español](ES-API-UO-GetWordCount) · [繁體中文](ZH-TW-API-UO-GetWordCount) · [日本語](JA-API-UO-GetWordCount) · [한국어](KO-API-UO-GetWordCount)

# UO.GetWordCount

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.GetWordCount(object? arg0);
int UO.GetWordCount(object? arg0, object? arg1);
```

Counts non-empty text fields. Allows you to check the number of coordinates before parsing and determine the boundaries of enumeration of the list.

## Parameters

- `value` — Source string. The function parses exactly the transmitted text: it does not read the magazine, file, equipment or world on its own.
- `delimiter` — Optional delimiter. Without it, with "" or with a single space " ", the text is divided by any Unicode whitespace characters, including tabs and newlines. Another delimiter is the exact sequence in its entirety: "::" means two colons in a row, not every colon. Empty parts are discarded; non-empty parts are not trimmed.

## Return value

int — number of non-empty parts. An empty string and a delimited-only string yield 0. This is a counter, not a bool: 2 is also a valid result; check count > 0 or the exact quantity you need.

## Behavior

- Works locally, without packages or game actions. GetWord and UO.GetWord call the same handler; GetWordCount and UO.GetWordCount are also the same. Each call re-splits the entire text. In the loop, save the quantity in advance; For large repeated parsing, it is better to store already parsed fields in an array. This is not a CSV parser: quotes do not protect delimiters, empty columns are lost.
- GetWord · GetWordCount · IsNumeric

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. UO.GetWordCount - 1 - direct script

**Parameters and execution flow:**

- HasPoint accepts "1445 1690 0". Requires exactly three words and numeric text in each, then returns 1; otherwise 0. This is only a check of the form, and not the validity of the map, coordinate boundaries or passability. GetWordCount here returns 3 and bool is returned by our helper.
- HasPoint additionally rejects NaN and infinities, which IsNumeric itself can accept. Fractional finite numbers are allowed; Before movement, a separate check of entire game coordinates is required.

```csharp
return HasPoint("1445 1690 0");

dynamic HasPoint(dynamic text)
{
    if (Truth(UO.GetWordCount(text) != 3))
    {
        return 0;
    }
    var i = 0;
    while (Truth(i < 3))
    {
        if (!(Truth(IsNumeric(UO.GetWord(text, i)))))
        {
            return 0;
        }
        var value = Convert.ToString(Convert.ToDouble(UO.GetWord(text, i)));
        if (Truth(value == "NaN") || Truth(value == "Infinity") || Truth(value == "-Infinity"))
        {
            return 0;
        }
        i = i + 1;
    }
    return 1;
}

bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. UO.GetWordCount — 2 — script function

**Parameters and execution flow:**

- JoinPriorities gets "mage||tank|archer|". Counts three non-empty elements once, iterates through the indices 0..2 and returns "mage > tank > archer". Beginning, ending and repeating | do not create a separate priority.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    return JoinPriorities("mage||tank|archer|");
    return null;
}

dynamic JoinPriorities(dynamic names)
{
    var count = UO.GetWordCount(names, "|");
    var i = 0;
    var result = "";
    while (Truth(i < count))
    {
        if (Truth(i > 0))
        {
            result = result + " > ";
        }

        result = result + UO.GetWord(names, i, "|");
        i = i + 1;
    }

    return result;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. UO.GetWordCount - 3 - scenario class

**Parameters and execution flow:**

- CountPlaces gets "Britain::Bank:west::". The :: separator gives two fields, the trailing empty field is removed: the result is 2. Single: Bank:west does not split text within. This is not a list of cities from the client, but an example of your setup format.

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
        return CountPlaces("Britain::Bank:west::");
        return null;
    }

    dynamic CountPlaces(dynamic text)
    {
        return UO.GetWordCount(text, "::");
    }
}
```
