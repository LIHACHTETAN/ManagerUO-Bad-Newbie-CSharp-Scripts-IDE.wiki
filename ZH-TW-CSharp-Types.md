[Українська](CSharp-Types) · [Русский](RU-CSharp-Types) · [English](EN-CSharp-Types) · [Deutsch](DE-CSharp-Types) · [Français](FR-CSharp-Types) · [Italiano](IT-CSharp-Types) · [Español](ES-CSharp-Types) · [繁體中文](ZH-TW-CSharp-Types) · [日本語](JA-CSharp-Types) · [한국어](KO-CSharp-Types)

# 所有內建類型

[手冊C#](ZH-TW-CSharp-Language-Manual) · [範例UO](ZH-TW-Runtime-API-Alphabetical-Index)

|類型 |目的地 |
| --- | --- |
| `bool` |布爾 |
| `byte`、`sbyte`、`short`、`ushort` |小整數 |
| `int`、`uint`、`long`、`ulong` |有符號與無符號整數 |
| `nint`、`nuint` |進程指標大小的整數 |
| `float`、`double` |浮點數 |
| `decimal` |小數計算 |
| `char` |代碼單元UTF-16 |
| `string` |不可變的文字 |
| `object` |普通底座型|
| `dynamic` |運行時連結操作|

值類型包括數字、`bool`、`char`、結構體和枚舉。類別、陣列、字串、介面和委託都是引用類型。分配給一個結構會複製它的值；引用賦值可以將兩個變數留給一個物件。




<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 3;
string name = "Ore";
bool ready = true;
System.Console.WriteLine($"{name}:{count}:{ready}");
```

結果:

```text
Ore:3:True
```

<!-- SIMPLE-CSharp-END -->

```csharp
int hp = 50;
double fraction = hp / 100.0;
decimal price = 12.50m;
string text = $"HP={hp}, fraction={fraction:F2}, price={price}";
UO.Print(text);
```

`var` 從初始表達式推斷型別；它不是一個單獨的動態型別。 `void` 表示該方法沒有傳回值。 `default(T)` 為 `T` 建立預設值。

```csharp
var count = 3;
object boxed = count;
int restored = (int)boxed;
UO.Print(restored.ToString());
```

官方文件：[所有內建類型 - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/built-in-types)。

