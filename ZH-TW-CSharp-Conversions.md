[Українська](CSharp-Conversions) · [Русский](RU-CSharp-Conversions) · [English](EN-CSharp-Conversions) · [Deutsch](DE-CSharp-Conversions) · [Français](FR-CSharp-Conversions) · [Italiano](IT-CSharp-Conversions) · [Español](ES-CSharp-Conversions) · [繁體中文](ZH-TW-CSharp-Conversions) · [日本語](JA-CSharp-Conversions) · [한국어](KO-CSharp-Conversions)

# 值的轉換和解析

[手冊C#](ZH-TW-CSharp-Language-Manual) · [範例UO](ZH-TW-Runtime-API-Alphabetical-Index)

如果類型允許，則執行隱式轉換而不進行強制轉換。顯式寫為`(Type)value`。轉換數字不會取代解析字串。 `TryParse`允許您檢查文字無異常，`checked`偵測整數溢位。




<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
if (int.TryParse("12", out int count))
    System.Console.WriteLine(count + 1);
```

結果:

```text
13
```

<!-- SIMPLE-CSharp-END -->

```csharp
int number = 42;
double wide = number;
int whole = (int)12.9;
if (int.TryParse("350", out int delay))
{
    await WaitAsync(delay);
}
UO.Print($"{wide}, {whole}");
```

使用`is`進行型別檢查，使用`as`進行引用型別轉換，若不匹配，結果為`null`。裝箱將值類型裝箱到`object`，拆箱需要合適的來源類型。

```csharp
object value = "target";
if (value is string name)
{
    UO.Print(name.ToUpperInvariant());
}
long limit = checked((long)int.MaxValue + 1);
UO.Print(limit.ToString());
```

官方文件：[值轉換與解析 - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/types/casting-and-type-conversions)。

