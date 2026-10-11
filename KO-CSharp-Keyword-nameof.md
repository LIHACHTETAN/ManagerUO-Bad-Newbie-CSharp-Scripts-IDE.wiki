[Українська](CSharp-Keyword-nameof) · [Русский](RU-CSharp-Keyword-nameof) · [English](EN-CSharp-Keyword-nameof) · [Deutsch](DE-CSharp-Keyword-nameof) · [Français](FR-CSharp-Keyword-nameof) · [Italiano](IT-CSharp-Keyword-nameof) · [Español](ES-CSharp-Keyword-nameof) · [繁體中文](ZH-TW-CSharp-Keyword-nameof) · [日本語](JA-CSharp-Keyword-nameof) · [한국어](KO-CSharp-Keyword-nameof)

# C#: `nameof`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

컴파일 타임에 기호 이름으로 문자열을 생성합니다. 인수를 보고하고 확인하는 데 유용합니다.

## 통사론

```csharp
nameof(symbol)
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
        int amount = 3;
        Console.WriteLine($"{nameof(amount)}={amount}");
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
        Console.WriteLine(nameof(Profile.Name));
    }
}
public class Profile { public string Name { get; set; } = ""; }
```

## 예시 3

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
        Console.WriteLine(nameof(List<>));
        Console.WriteLine(nameof(Dictionary<,>));
    }
}
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/nameof).
