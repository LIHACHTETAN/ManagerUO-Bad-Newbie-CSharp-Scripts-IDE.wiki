[Українська](CSharp-Keyword-sizeof) · [Русский](RU-CSharp-Keyword-sizeof) · [English](EN-CSharp-Keyword-sizeof) · [Deutsch](DE-CSharp-Keyword-sizeof) · [Français](FR-CSharp-Keyword-sizeof) · [Italiano](IT-CSharp-Keyword-sizeof) · [Español](ES-CSharp-Keyword-sizeof) · [繁體中文](ZH-TW-CSharp-Keyword-sizeof) · [日本語](JA-CSharp-Keyword-sizeof) · [한국어](KO-CSharp-Keyword-sizeof)

# C#: `sizeof`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

관리되지 않는 유형의 크기를 바이트 단위로 반환합니다. 특정 기본 요소에는 안전하지 않은 컨텍스트가 필요하지 않습니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(sizeof(int));
```

결과:

```text
4
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
sizeof(Type)
```

.csproj에서 <AllowUnsafeBlocks>true</AllowUnsafeBlocks>를 설정하세요. 관리되는 데이터의 경우 일반적으로 원시 포인터 없이 Span<T>를 통해 작업하는 것이 더 쉽습니다.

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
        unsafe { int* values = stackalloc int[2]; values[0] = 3; values[1] = 7; Console.WriteLine(values[0] + values[1]); Console.WriteLine(sizeof(int)); }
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
        int[] values = [2, 4, 6];
        unsafe { fixed (int* pointer = values) { pointer[1] = 9; Console.WriteLine(*(pointer + 1)); Console.WriteLine(sizeof(long)); } }
        Console.WriteLine(values[1]);
    }
}
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/sizeof).
