[Українська](CSharp-Syntax) · [Русский](RU-CSharp-Syntax) · [English](EN-CSharp-Syntax) · [Deutsch](DE-CSharp-Syntax) · [Français](FR-CSharp-Syntax) · [Italiano](IT-CSharp-Syntax) · [Español](ES-CSharp-Syntax) · [繁體中文](ZH-TW-CSharp-Syntax) · [日本語](JA-CSharp-Syntax) · [한국어](KO-CSharp-Syntax)

# 語法、註解和名稱

[手冊C#](ZH-TW-CSharp-Language-Manual) · [範例UO](ZH-TW-Runtime-API-Alphabetical-Index)

名稱區分大小寫：`value` 和 `Value` 是不同的識別符。關鍵字可以與`@`一起用作名稱，例如`@event`。空格通常分隔令牌，`{ }`定義一個區塊。評論`//`持續到行尾，`/* */`跨越幾行。




<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
// A statement ends with a semicolon.
int count = 3;
System.Console.WriteLine(count);
```

結果:

```text
3
```

<!-- SIMPLE-CSharp-END -->

```csharp
// A short local report.
int @event = 1;
/* This block does not execute. */
UO.Print($"Event number: {@event}");
```

文字指定數字、字串、字元、`true`、`false` 和 `null`。字串和名稱中可以接受 Unicode。不要將字元 `'A'` 與字串 `"A"` 混淆。

```csharp
int graphic = 0x0EED;
int mask = 0b0011;
long large = 1_000_000L;
char letter = 'A';
bool ready = true;
UO.Print($"{graphic}, {mask}, {large}, {letter}, {ready}");
```

官方文件：[語法、註解和名稱 - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/tokens/)。

