[Українська](CSharp-Keyword-unsafe) · [Русский](RU-CSharp-Keyword-unsafe) · [English](EN-CSharp-Keyword-unsafe) · [Deutsch](DE-CSharp-Keyword-unsafe) · [Français](FR-CSharp-Keyword-unsafe) · [Italiano](IT-CSharp-Keyword-unsafe) · [Español](ES-CSharp-Keyword-unsafe) · [繁體中文](ZH-TW-CSharp-Keyword-unsafe) · [日本語](JA-CSharp-Keyword-unsafe) · [한국어](KO-CSharp-Keyword-unsafe)

# C#: `unsafe`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

지정된 범위에서 포인터 구문을 허용합니다. 일반 프로젝트를 컴파일하려면 AllowUnsafeBlocks가 필요합니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
unsafe
{
    int value = 3;
    int* pointer = &value;
    *pointer = 7;
    System.Console.WriteLine(value);
}
```

프로젝트에서 `<AllowUnsafeBlocks>true</AllowUnsafeBlocks>`를 활성화하세요. 포인터는 표시된 범위 내에서만 유효합니다.

결과:

```text
7
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
unsafe { Type* pointer = ...; }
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

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/unsafe).
