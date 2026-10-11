[Українська](CSharp-Operator-Member-Access) · [Русский](RU-CSharp-Operator-Member-Access) · [English](EN-CSharp-Operator-Member-Access) · [Deutsch](DE-CSharp-Operator-Member-Access) · [Français](FR-CSharp-Operator-Member-Access) · [Italiano](IT-CSharp-Operator-Member-Access) · [Español](ES-CSharp-Operator-Member-Access) · [繁體中文](ZH-TW-CSharp-Operator-Member-Access) · [日本語](JA-CSharp-Operator-Member-Access) · [한국어](KO-CSharp-Operator-Member-Access)

# 회원, 호출 및 색인 생성

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

점은 멤버를 선택하고, ()는 콜러블을 호출하고, []는 요소나 인덱서를 읽습니다. ?. 그리고 ?[]는 null에서 액세스를 종료합니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string? name = null;
System.Console.WriteLine(name?.Length ?? 0);
```

결과:

```text
0
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
value.Member / method(args) / items[index] / value?.Member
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
        string text = "ore";
        Console.WriteLine(text.ToUpperInvariant());
        Console.WriteLine(text[1]);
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
        string[]? names = null;
        Console.WriteLine(names?[0] ?? "Missing");
        string? text = "wood";
        Console.WriteLine(text?.Length);
    }
}
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/member-access-operators).
