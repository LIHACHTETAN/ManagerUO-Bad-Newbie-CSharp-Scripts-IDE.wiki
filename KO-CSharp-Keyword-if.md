[Українська](CSharp-Keyword-if) · [Русский](RU-CSharp-Keyword-if) · [English](EN-CSharp-Keyword-if) · [Deutsch](DE-CSharp-Keyword-if) · [Français](FR-CSharp-Keyword-if) · [Italiano](IT-CSharp-Keyword-if) · [Español](ES-CSharp-Keyword-if) · [繁體中文](ZH-TW-CSharp-Keyword-if) · [日本語](JA-CSharp-Keyword-if) · [한국어](KO-CSharp-Keyword-if)

# C#: `if`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

논리식이 true과 같을 때 블록을 실행합니다.

## 통사론

```csharp
if (condition) { ... }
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
        int health = 35;
        if (health < 50) Console.WriteLine("Heal");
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
        string? name = "Archer";
        if (name is { Length: > 0 }) Console.WriteLine(name.ToUpperInvariant());
    }
}
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/selection-statements#the-if-statement).
