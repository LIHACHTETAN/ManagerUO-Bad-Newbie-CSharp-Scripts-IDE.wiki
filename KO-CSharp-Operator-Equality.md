[Українська](CSharp-Operator-Equality) · [Русский](RU-CSharp-Operator-Equality) · [English](EN-CSharp-Operator-Equality) · [Deutsch](DE-CSharp-Operator-Equality) · [Français](FR-CSharp-Operator-Equality) · [Italiano](IT-CSharp-Operator-Equality) · [Español](ES-CSharp-Operator-Equality) · [繁體中文](ZH-TW-CSharp-Operator-Equality) · [日本語](JA-CSharp-Operator-Equality) · [한국어](KO-CSharp-Operator-Equality)

# 평등

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

평등 또는 불평등을 확인합니다. 클래스의 경우 일반 비교는 종종 참조를 확인합니다. string 및 레코드는 값별로 동작합니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string first = "ore";
string second = new string(['o', 'r', 'e']);
System.Console.WriteLine(first == second);
```

결과:

```text
True
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
left == right / left != right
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
        string left = "ore", right = new string(['o', 'r', 'e']);
        Console.WriteLine(left == right);
        Console.WriteLine(left != "wood");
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
        Point first = new(1, 2), second = new(1, 2);
        Console.WriteLine(first == second);
    }
}
public readonly record struct Point(int X, int Y);
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/equality-operators).
