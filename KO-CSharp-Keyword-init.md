[Українська](CSharp-Keyword-init) · [Русский](RU-CSharp-Keyword-init) · [English](EN-CSharp-Keyword-init) · [Deutsch](DE-CSharp-Keyword-init) · [Français](FR-CSharp-Keyword-init) · [Italiano](IT-CSharp-Keyword-init) · [Español](ES-CSharp-Keyword-init) · [繁體中文](ZH-TW-CSharp-Keyword-init) · [日本語](JA-CSharp-Keyword-init) · [한국어](KO-CSharp-Keyword-init)

# C#: `init`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

나중에 임의로 변경하는 대신 개체가 초기화될 때 속성을 할당할 수 있습니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var item = new Item { Name = "Ore" };
System.Console.WriteLine(item.Name);
class Item { public required string Name { get; init; } }
```

결과:

```text
Ore
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
public required string Name { get; init; }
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
        Profile profile = new() { Name = "Archer" };
        Console.WriteLine(profile.Name);
    }
}
public class Profile { public required string Name { get; init; } }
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
        Item item = new() { Code = 12, Label = "Ore" };
        Console.WriteLine($"{item.Code}:{item.Label}");
    }
}
public class Item { public required int Code { get; init; } public required string Label { get; init; } }
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/init).
