[Українська](CSharp-Operator-Null-Coalescing) · [Русский](RU-CSharp-Operator-Null-Coalescing) · [English](EN-CSharp-Operator-Null-Coalescing) · [Deutsch](DE-CSharp-Operator-Null-Coalescing) · [Français](FR-CSharp-Operator-Null-Coalescing) · [Italiano](IT-CSharp-Operator-Null-Coalescing) · [Español](ES-CSharp-Operator-Null-Coalescing) · [繁體中文](ZH-TW-CSharp-Operator-Null-Coalescing) · [日本語](JA-CSharp-Operator-Null-Coalescing) · [한국어](KO-CSharp-Operator-Null-Coalescing)

# null의 값

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

?? null에서만 예비 값을 선택합니다. ??= 왼쪽 부분이 아직 null인 경우에만 씁니다.

## 통사론

```csharp
value ?? fallback / value ??= fallback
```

## 예시 1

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
        string? name = null;
        Console.WriteLine(name ?? "Unknown");
        name ??= "Archer";
        Console.WriteLine(name);
    }
}
```

## 예시 2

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
        List<int>? values = null;
        (values ??= []).Add(3);
        Console.WriteLine(values.Count);
    }
}
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/null-coalescing-operator).
