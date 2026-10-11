[Українська](CSharp-Keyword-partial-type) · [Русский](RU-CSharp-Keyword-partial-type) · [English](EN-CSharp-Keyword-partial-type) · [Deutsch](DE-CSharp-Keyword-partial-type) · [Français](FR-CSharp-Keyword-partial-type) · [Italiano](IT-CSharp-Keyword-partial-type) · [Español](ES-CSharp-Keyword-partial-type) · [繁體中文](ZH-TW-CSharp-Keyword-partial-type) · [日本語](JA-CSharp-Keyword-partial-type) · [한국어](KO-CSharp-Keyword-partial-type)

# C#: `partial`은 부분 유형입니다.

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

부분은 컴파일 타임에 동일한 유형의 여러 선언을 결합합니다. 부품은 동일한 어셈블리 및 네임스페이스에 속해야 하며 일관된 유형 이름을 가져야 합니다. 이렇게 하면 소스 파일 간의 데이터와 동작을 분리할 수 있습니다. 그것은 몇 가지 별개의 유형이 아닙니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(new Item().Name);
partial class Item { public string Name => GetName(); }
partial class Item { private string GetName() => "Ore"; }
```

결과:

```text
Ore
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
public partial class Label { }
public partial struct Rectangle { }
```

## 데이터와 서식이 다른 파일에 있는 클래스

파일 `Example.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <LangVersion>14.0</LangVersion>
    <Nullable>enable</Nullable>
    
  </PropertyGroup>

</Project>
```

파일 `Program.cs`:

```csharp
using System;
internal static class Program
{
    public static void Main()
    {
        var label = new Label { Name = "Sensor", Number = 12 };
        Console.WriteLine(label.Format());
    }
}
```

파일 `Label.Data.cs`:

```csharp
public partial class Label
{
    public string Name { get; init; } = "";
    public int Number { get; init; }
}
```

파일 `Label.Display.cs`:

```csharp
public partial class Label
{
    public string Format() => $"{Name} #{Number}";
}
```

결과:

```text
Sensor #12
```

## 치수 및 면적 계산이 가능한 부분 구조

파일 `Example.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <LangVersion>14.0</LangVersion>
    <Nullable>enable</Nullable>
    
  </PropertyGroup>

</Project>
```

파일 `Program.cs`:

```csharp
using System;
internal static class Program
{
    public static void Main()
    {
        var size = new Rectangle { Width = 8, Height = 6 };
        Console.WriteLine(size.Area);
    }
}
```

파일 `Rectangle.Size.cs`:

```csharp
public partial struct Rectangle
{
    public int Width { get; init; }
    public int Height { get; init; }
}
```

파일 `Rectangle.Area.cs`:

```csharp
public partial struct Rectangle
{
    public int Area => Width * Height;
}
```

결과:

```text
48
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/partial-type).
