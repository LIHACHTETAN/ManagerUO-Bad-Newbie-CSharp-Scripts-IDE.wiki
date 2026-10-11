[Українська](CSharp-Keyword-lock) · [Русский](RU-CSharp-Keyword-lock) · [English](EN-CSharp-Keyword-lock) · [Deutsch](DE-CSharp-Keyword-lock) · [Français](FR-CSharp-Keyword-lock) · [Italiano](IT-CSharp-Keyword-lock) · [Español](ES-CSharp-Keyword-lock) · [繁體中文](ZH-TW-CSharp-Keyword-lock) · [日本語](JA-CSharp-Keyword-lock) · [한국어](KO-CSharp-Keyword-lock)

# C#: `lock`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

지정된 개체 또는 System.Threading.Lock에서 상호 배제 블록을 실행합니다. 차단된 블록에서는 대기를 허용하지 않습니다.

## 통사론

```csharp
lock (gate) { ... }
```

## 예시 1: 기본 형태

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
        object gate = new(); int counter = 0;
        Parallel.For(0, 20, _ => { lock (gate) { counter++; } });
        Console.WriteLine(counter);
    }
}
```

## 예 2: 또 다른 실제 형식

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
        System.Threading.Lock gate = new();
        List<int> values = [];
        Parallel.For(0, 10, i => { lock (gate) { values.Add(i); } });
        Console.WriteLine(values.Count);
    }
}
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/lock).
