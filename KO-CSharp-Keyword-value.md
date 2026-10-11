[Українська](CSharp-Keyword-value) · [Русский](RU-CSharp-Keyword-value) · [English](EN-CSharp-Keyword-value) · [Deutsch](DE-CSharp-Keyword-value) · [Français](FR-CSharp-Keyword-value) · [Italiano](IT-CSharp-Keyword-value) · [Español](ES-CSharp-Keyword-value) · [繁體中文](ZH-TW-CSharp-Keyword-value) · [日本語](JA-CSharp-Keyword-value) · [한국어](KO-CSharp-Keyword-value)

# C#: `value`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

호출에 의해 전달된 값이 포함된 암시적 설정/초기화/추가/제거 매개변수입니다.

## 통사론

```csharp
set => field = value;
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
        Meter value = new();
        value.Amount = -2;
        Console.WriteLine(value.Amount);
    }
}
public class Meter { private int amount; public int Amount { get => amount; set => amount = Math.Max(0, value); } }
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
        Storage storage = new();
        storage[0] = "ore";
        Console.WriteLine(storage[0]);
    }
}
public class Storage { private readonly string[] values = new string[2]; public string this[int index] { get => values[index]; set => values[index] = value; } }
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/value).
