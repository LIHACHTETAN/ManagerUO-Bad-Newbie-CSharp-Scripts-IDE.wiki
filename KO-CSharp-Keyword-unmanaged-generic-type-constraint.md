[Українська](CSharp-Keyword-unmanaged-generic-type-constraint) · [Русский](RU-CSharp-Keyword-unmanaged-generic-type-constraint) · [English](EN-CSharp-Keyword-unmanaged-generic-type-constraint) · [Deutsch](DE-CSharp-Keyword-unmanaged-generic-type-constraint) · [Français](FR-CSharp-Keyword-unmanaged-generic-type-constraint) · [Italiano](IT-CSharp-Keyword-unmanaged-generic-type-constraint) · [Español](ES-CSharp-Keyword-unmanaged-generic-type-constraint) · [繁體中文](ZH-TW-CSharp-Keyword-unmanaged-generic-type-constraint) · [日本語](JA-CSharp-Keyword-unmanaged-generic-type-constraint) · [한국어](KO-CSharp-Keyword-unmanaged-generic-type-constraint)

# C#: `unmanaged` — 유형 매개변수 제한

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

where T : unmanaged 제약 조건은 구성에서 관리되는 참조가 없는 값 유형만 허용합니다. 허용된 안전하지 않은 컨텍스트에서 sizeof(T) 및 T*를 사용할 수 있습니다. 이는 함수 호출 규칙이 아닌 유형 제약 조건입니다. 별도의 구조체나 new()와 결합되지 않습니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int Size<T>() where T : unmanaged
{
    unsafe { return sizeof(T); }
}
System.Console.WriteLine(Size<int>());
```

결과:

```text
4
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
static int ByteSize<T>() where T : unmanaged;
static void Swap<T>(T* left, T* right) where T : unmanaged;
```

## 참조가 없는 단순 유형 및 구조의 크기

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

public struct GridPoint { public int X; public int Y; }
internal static unsafe class Program
{
    public static void Main()
    {
        Console.WriteLine(ByteSize<int>());
        Console.WriteLine(ByteSize<GridPoint>());
    }
    private static int ByteSize<T>() where T : unmanaged => sizeof(T);
}
```

결과:

```text
4
8
```

## 포인터를 통한 일반화된 값 교환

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
        int left = 10;
        int right = 25;
        Swap(&left, &right);
        Console.WriteLine($"{left},{right}");
    }
    private static void Swap<T>(T* left, T* right) where T : unmanaged
    {
        T temporary = *left;
        *left = *right;
        *right = temporary;
    }
}
```

결과:

```text
25,10
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters#unmanaged-constraint).
