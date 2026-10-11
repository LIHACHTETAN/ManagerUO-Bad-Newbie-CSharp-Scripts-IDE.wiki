[Українська](CSharp-Keyword-bool) · [Русский](RU-CSharp-Keyword-bool) · [English](EN-CSharp-Keyword-bool) · [Deutsch](DE-CSharp-Keyword-bool) · [Français](FR-CSharp-Keyword-bool) · [Italiano](IT-CSharp-Keyword-bool) · [Español](ES-CSharp-Keyword-bool) · [繁體中文](ZH-TW-CSharp-Keyword-bool) · [日本語](JA-CSharp-Keyword-bool) · [한국어](KO-CSharp-Keyword-bool)

# C#: `bool`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

true 및 false라는 두 가지 값을 갖는 부울 유형입니다.

## 통사론

```csharp
bool ready = true; bool stopped = false;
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
        bool ready = true; bool stopped = false;
        Console.WriteLine(ready && !stopped);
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
        bool[] flags = [true, false, true];
        int enabled = flags.Count(value => value == true);
        Console.WriteLine(enabled);
    }
}
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool).
