[Українська](CSharp-Operator-Pointer) · [Русский](RU-CSharp-Operator-Pointer) · [English](EN-CSharp-Operator-Pointer) · [Deutsch](DE-CSharp-Operator-Pointer) · [Français](FR-CSharp-Operator-Pointer) · [Italiano](IT-CSharp-Operator-Pointer) · [Español](ES-CSharp-Operator-Pointer) · [繁體中文](ZH-TW-CSharp-Operator-Pointer) · [日本語](JA-CSharp-Operator-Pointer) · [한국어](KO-CSharp-Operator-Pointer)

# 포인터를 사용한 작업

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

&는 주소를 가져오고, *는 포인터의 이름을 변경하고, -> 포인터 대상의 멤버에 액세스합니다. 안전하지 않은 메모리 수명 준수가 필요합니다.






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
Type* pointer = &value; / *pointer / pointer->Member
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
        unsafe { int value = 3; int* pointer = &value; *pointer = 9; Console.WriteLine(value); }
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
        unsafe { Point value = new() { X = 2 }; Point* pointer = &value; pointer->X += 5; Console.WriteLine(value.X); }
    }
}
public struct Point { public int X; }
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/pointer-related-operators).
