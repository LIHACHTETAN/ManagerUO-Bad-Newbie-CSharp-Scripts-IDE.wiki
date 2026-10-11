[Українська](CSharp-Operators) · [Русский](RU-CSharp-Operators) · [English](EN-CSharp-Operators) · [Deutsch](DE-CSharp-Operators) · [Français](FR-CSharp-Operators) · [Italiano](IT-CSharp-Operators) · [Español](ES-CSharp-Operators) · [繁體中文](ZH-TW-CSharp-Operators) · [日本語](JA-CSharp-Operators) · [한국어](KO-CSharp-Operators)

# 運算符和評估順序

[手冊C#](ZH-TW-CSharp-Language-Manual) · [範例UO](ZH-TW-Runtime-API-Alphabetical-Index)

|集團|運營商|
| --- | --- |
| 算術 | `+ - * / % ++ --` |
|比較| `== != < > <= >=` |
|邏輯| `! && ||` |
|比特| `~ & | ^ << >> >>>` |
|普里斯瓦瓦尼 | `= += -= *= /= %= &= |= ^= <<= >>= >>>= ??=` |
|條件與null | `?: ?? ?. ?[]` |
|類型與物件 | `is as typeof sizeof new default` |
|存取權限與範圍 | `. [] ^ ..` |

整數除法會丟棄小數部分。 `&&` 和 `||` 僅在必要時評估第二個操作數。括號使表達式的順序變得明確。 `&` 和 `|` 也可以應用在`bool`，計算兩個操作數。




<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(2 + 3 * 4);
System.Console.WriteLine((2 + 3) * 4);
```

結果:

```text
14
20
```

<!-- SIMPLE-CSharp-END -->

```csharp
int hp = 50;
int maximum = 100;
bool shouldWait = maximum > 0 && hp * 100 / maximum < 60;
string state = shouldWait ? "low" : "ready";
UO.Print(state);
```

```csharp
int flags = 0b0010;
flags |= 0b0100;
bool hasFlag = (flags & 0b0100) != 0;
UO.Print($"Mask={flags}, enabled={hasFlag}");
```

官方文件：[算子與評估 - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/)。

