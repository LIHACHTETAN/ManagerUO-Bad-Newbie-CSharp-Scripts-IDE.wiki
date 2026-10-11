[Українська](CSharp-Keyword-extension) · [Русский](RU-CSharp-Keyword-extension) · [English](EN-CSharp-Keyword-extension) · [Deutsch](DE-CSharp-Keyword-extension) · [Français](FR-CSharp-Keyword-extension) · [Italiano](IT-CSharp-Keyword-extension) · [Español](ES-CSharp-Keyword-extension) · [繁體中文](ZH-TW-CSharp-Keyword-extension) · [日本語](JA-CSharp-Keyword-extension) · [한국어](KO-CSharp-Keyword-extension)

# C#: `extension`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

확장 블록(기존 유형에 대해 메서드, 속성 및 기타 지원되는 멤버)을 선언합니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine("ore".Size);
static class TextTools
{
    extension(string text) { public int Size => text.Length; }
}
```

결과:

```text
3
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
extension(Type receiver) { public ReturnType Member ... }
```

C# 14에 확장 블록 형식이 추가되었습니다. 이 매개변수를 사용하는 클래식 확장 방법도 여전히 유효합니다.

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
        Console.WriteLine("ore".Size);
    }
}
public static class TextTools { extension(string text) { public int Size => text.Length; } }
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
        Console.WriteLine((12).IsEven());
    }
}
public static class NumberTools { extension(int value) { public bool IsEven() => value % 2 == 0; } }
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/extension).
