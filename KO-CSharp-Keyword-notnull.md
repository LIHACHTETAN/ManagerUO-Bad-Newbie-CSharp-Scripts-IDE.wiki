[Українська](CSharp-Keyword-notnull) · [Русский](RU-CSharp-Keyword-notnull) · [English](EN-CSharp-Keyword-notnull) · [Deutsch](DE-CSharp-Keyword-notnull) · [Français](FR-CSharp-Keyword-notnull) · [Italiano](IT-CSharp-Keyword-notnull) · [Español](ES-CSharp-Keyword-notnull) · [繁體中文](ZH-TW-CSharp-Keyword-notnull) · [日本語](JA-CSharp-Keyword-notnull) · [한국어](KO-CSharp-Keyword-notnull)

# C#: `notnull`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

Null을 허용하지 않아야 하는 유형에 대한 일반 제한입니다. 위반은 자동 런타임 제외가 아닌 null 허용 분석을 통해 평가됩니다.

## 통사론

```csharp
where T : notnull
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
        Console.WriteLine(Values.Identity("ore"));
    }
}
public static class Values { public static T Identity<T>(T value) where T : notnull => value; }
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
        Storage<int> storage = new();
        storage.Put(1, "ore");
        Console.WriteLine(storage.Get(1));
    }
}
public class Storage<TKey> where TKey : notnull { private readonly Dictionary<TKey, string> values = new(); public void Put(TKey key, string value) { values[key] = value; } public string Get(TKey key) => values[key]; }
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters#notnull-constraint).
