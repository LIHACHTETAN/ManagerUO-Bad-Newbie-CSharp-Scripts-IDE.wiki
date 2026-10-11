[Українська](CSharp-Keyword-field) · [Русский](RU-CSharp-Keyword-field) · [English](EN-CSharp-Keyword-field) · [Deutsch](DE-CSharp-Keyword-field) · [Français](FR-CSharp-Keyword-field) · [Italiano](IT-CSharp-Keyword-field) · [Español](ES-CSharp-Keyword-field) · [繁體中文](ZH-TW-CSharp-Keyword-field) · [日本語](JA-CSharp-Keyword-field) · [한국어](KO-CSharp-Keyword-field)

# C#: `field`

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

指在其存取器內自動產生的屬性欄位。允許您將自動儲存與驗證結合。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var item = new Item();
item.Count = -2;
System.Console.WriteLine(item.Count);
class Item { public int Count { get; set => field = System.Math.Max(0, value); } }
```

結果:

```text
0
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
public int Count { get; set => field = Math.Max(0, value); }
```

文法C#14。 @field 識別碼可以引用自己的同名成員。

## 例1：基本形式

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using System.IO;
using System.Runtime.InteropServices;
using System.Runtime.CompilerServices;

public static class Program
{
    public static async Task Main(string[] args)
    {
        Meter meter = new() { Count = -3 };
        Console.WriteLine(meter.Count);
    }
}
public class Meter { public int Count { get; set => field = Math.Max(0, value); } }
```

## 例2：另一種實用形式

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using System.IO;
using System.Runtime.InteropServices;
using System.Runtime.CompilerServices;

public static class Program
{
    public static async Task Main(string[] args)
    {
        Profile profile = new() { Name = " archer " };
        Console.WriteLine(profile.Name);
    }
}
public class Profile { public string Name { get => field ?? ""; set => field = value.Trim(); } }
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/field)。
