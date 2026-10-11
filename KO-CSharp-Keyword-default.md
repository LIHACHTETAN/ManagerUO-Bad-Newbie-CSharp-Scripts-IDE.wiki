[Українська](CSharp-Keyword-default) · [Русский](RU-CSharp-Keyword-default) · [English](EN-CSharp-Keyword-default) · [Deutsch](DE-CSharp-Keyword-default) · [Français](FR-CSharp-Keyword-default) · [Italiano](IT-CSharp-Keyword-default) · [Español](ES-CSharp-Keyword-default) · [繁體中文](ZH-TW-CSharp-Keyword-default) · [日本語](JA-CSharp-Keyword-default) · [한국어](KO-CSharp-Keyword-default)

# C#: `default`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

유형, 대체 스위치 분기 또는 인터페이스 메서드 구현의 초기 값을 지정합니다.

## 통사론

```csharp
default(T) / default / default:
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
        int count = default;
        string? name = default(string);
        Console.WriteLine($"{count}:{name is null}");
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
        int state = 9;
        switch (state) { case 1: Console.WriteLine("Known"); break; default: Console.WriteLine("Unknown"); break; }
    }
}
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
        IReport report = new Report();
        Console.WriteLine(report.Text());
    }
}
public interface IReport { string Text() => "default implementation"; }
public class Report : IReport { }
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/default).
