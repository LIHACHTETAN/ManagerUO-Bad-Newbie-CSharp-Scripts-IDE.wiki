[Українська](CSharp-Keyword-managed-function-pointer-calling-convention) · [Русский](RU-CSharp-Keyword-managed-function-pointer-calling-convention) · [English](EN-CSharp-Keyword-managed-function-pointer-calling-convention) · [Deutsch](DE-CSharp-Keyword-managed-function-pointer-calling-convention) · [Français](FR-CSharp-Keyword-managed-function-pointer-calling-convention) · [Italiano](IT-CSharp-Keyword-managed-function-pointer-calling-convention) · [Español](ES-CSharp-Keyword-managed-function-pointer-calling-convention) · [繁體中文](ZH-TW-CSharp-Keyword-managed-function-pointer-calling-convention) · [日本語](JA-CSharp-Keyword-managed-function-pointer-calling-convention) · [한국어](KO-CSharp-Keyword-managed-function-pointer-calling-convention)

# C#: `managed` — 함수 포인터 호출 규칙

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

Delegate* 유형에서 관리되는 것은 관리되는 통화 계약을 지정합니다. 이는 기본 옵션이기도 합니다. 주소는 정적 메서드의 & 연산자로 가져옵니다. 포인터 선언 및 호출은 안전하지 않은 컨텍스트에서 실행됩니다. 프로젝트는 안전하지 않은 블록을 허용해야 합니다. 함수 포인터는 대리자 개체가 아닙니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
unsafe
{
    delegate* managed<int, int> twice = &Twice;
    System.Console.WriteLine(twice(4));
}
static int Twice(int value) => value * 2;
```

프로젝트에서 `<AllowUnsafeBlocks>true</AllowUnsafeBlocks>`를 활성화하세요. 포인터는 표시된 범위 내에서만 유효합니다.

결과:

```text
8
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
delegate* managed<int, int> operation = &Transform;
```

## 제곱을 계산하는 정적 메서드의 주소

파일 `Example.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <LangVersion>14.0</LangVersion>
    <Nullable>enable</Nullable>
    <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
  </PropertyGroup>

</Project>
```

파일 `Program.cs`:

```csharp
using System;

internal static unsafe class Program
{
    public static void Main()
    {
        delegate* managed<int, int> square = &Square;
        Console.WriteLine(square(7));
    }
    private static int Square(int value) => value * value;
}
```

결과:

```text
49
```

## 선택한 작업을 다른 메서드에 전달

파일 `Example.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <LangVersion>14.0</LangVersion>
    <Nullable>enable</Nullable>
    <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
  </PropertyGroup>

</Project>
```

파일 `Program.cs`:

```csharp
using System;

internal static unsafe class Program
{
    public static void Main()
    {
        delegate* managed<int, int, int> combine = &Add;
        Console.WriteLine(Apply(combine, 8, 3));
        combine = &Subtract;
        Console.WriteLine(Apply(combine, 8, 3));
    }
    private static int Apply(delegate* managed<int, int, int> operation, int left, int right)
        => operation(left, right);
    private static int Add(int left, int right) => left + right;
    private static int Subtract(int left, int right) => left - right;
}
```

결과:

```text
11
5
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/unsafe-code#function-pointers).
