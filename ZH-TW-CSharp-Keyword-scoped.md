[Українська](CSharp-Keyword-scoped) · [Русский](RU-CSharp-Keyword-scoped) · [English](EN-CSharp-Keyword-scoped) · [Deutsch](DE-CSharp-Keyword-scoped) · [Français](FR-CSharp-Keyword-scoped) · [Italiano](IT-CSharp-Keyword-scoped) · [Español](ES-CSharp-Keyword-scoped) · [繁體中文](ZH-TW-CSharp-Keyword-scoped) · [日本語](JA-CSharp-Keyword-scoped) · [한국어](KO-CSharp-Keyword-scoped)

# C#: `scoped`

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

作用域限制了引用或類別引用參數值的有效生命週期。編譯器不允許以超出設定生存期的方式傳回此類引用。修飾符不會使資料不可變：作用域引用允許更改呼叫者的值。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
void Add(scoped ref int value) { value += 2; }
int count = 3;
Add(ref count);
System.Console.WriteLine(count);
```

結果:

```text
5
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
static int Sum(scoped ReadOnlySpan<int> values);
static void Add(scoped ref int value, int amount);
```

## 從作用域參數中的 stackalloc 讀取數據

```csharp
using System;

internal static class Program
{
    public static void Main()
    {
        ReadOnlySpan<int> readings = stackalloc int[] { 3, 5, 7 };
        Console.WriteLine(Sum(readings));
    }
    private static int Sum(scoped ReadOnlySpan<int> values)
    {
        int total = 0;
        foreach (int value in values) total += value;
        return total;
    }
}
```

結果：

```text
15
```

## 透過作用域引用更改數字而不返回引用

```csharp
using System;

internal static class Program
{
    public static void Main()
    {
        int points = 10;
        Add(ref points, 4);
        Add(ref points, 6);
        Console.WriteLine(points);
    }
    private static void Add(scoped ref int value, int amount)
    {
        value += amount;
    }
}
```

結果：

```text
20
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/declarations#scoped-ref)。
