[Українська](CSharp-Keyword-event) · [Русский](RU-CSharp-Keyword-event) · [English](EN-CSharp-Keyword-event) · [Deutsch](DE-CSharp-Keyword-event) · [Français](FR-CSharp-Keyword-event) · [Italiano](IT-CSharp-Keyword-event) · [Español](ES-CSharp-Keyword-event) · [繁體中文](ZH-TW-CSharp-Keyword-event) · [日本語](JA-CSharp-Keyword-event) · [한국어](KO-CSharp-Keyword-event)

# C#: `event`

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

外部コードが += でサブスクライブし、-= でサブスクライブを解除するメッセージを宣言します。通常、通話は所有者タイプに属します。

## 構文

```csharp
public event Action? Changed;
```

## 例 1: 基本形式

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
        Notifier source = new();
        Action<string> handler = text => Console.WriteLine(text);
        source.Message += handler; source.Publish("Ready");
        source.Message -= handler;
    }
}
public class Notifier { public event Action<string>? Message; public void Publish(string text) { Message?.Invoke(text); } }
```

## 例 2: 別の実用的な形式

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
        Notifier source = new();
        Action handler = () => Console.WriteLine("Changed");
        source.Changed += handler; source.Publish(); source.Changed -= handler; source.Publish();
    }
}
public class Notifier { private Action? handlers; public event Action Changed { add { handlers += value; } remove { handlers -= value; } } public void Publish() { handlers?.Invoke(); } }
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/event)。
