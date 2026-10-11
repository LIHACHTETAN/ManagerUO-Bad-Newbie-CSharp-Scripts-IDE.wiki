[Українська](CSharp-Directive-Reference) · [Русский](RU-CSharp-Directive-Reference) · [English](EN-CSharp-Directive-Reference) · [Deutsch](DE-CSharp-Directive-Reference) · [Français](FR-CSharp-Directive-Reference) · [Italiano](IT-CSharp-Directive-Reference) · [Español](ES-CSharp-Directive-Reference) · [繁體中文](ZH-TW-CSharp-Directive-Reference) · [日本語](JA-CSharp-Directive-Reference) · [한국어](KO-CSharp-Directive-Reference)

# 어셈블리를 .csx에 연결

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

스크립트 지시문은 스크립트 컴파일을 위해 미리 만들어진 관리되는 어셈블리를 추가합니다. 라이브러리는 지정된 경로에 존재해야 합니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.csx)

이 예제를 `Example.csx`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.csx`:

```csharp
#r "Library.dll"
UO.Print(Demo.Number.Value.ToString());
```

`Library.cs`:

```csharp
// PROJECT-EXAMPLE
namespace Demo; public static class Number { public static int Value => 7; }
```

`Library.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk"><PropertyGroup><TargetFramework>net10.0</TargetFramework><EnableDefaultCompileItems>false</EnableDefaultCompileItems></PropertyGroup><ItemGroup><Compile Include="Library.cs" /></ItemGroup></Project>
```

```powershell
dotnet build Library.csproj -o .
```

결과:

```text
7
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
#r "path/Library.dll"
```

먼저 나열된 라이브러리 파일을 저장하고 이에 대해 닷넷 빌드를 실행합니다(.csproj). #r 경로는 Debug/net10.0에 제공됩니다. NuGet 또는 종속성 집합의 경우 PackageReference와 함께 .csproj 시나리오를 즉시 사용하는 것이 더 편리합니다.

## 수학 함수 라이브러리

```csharp
#r "ApiLibrary/bin/Debug/net10.0/ApiLibrary.dll"
UO.Print(Demo.Tools.Double(4).ToString());
```

파일 `ApiLibrary/ApiLibrary.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk"><PropertyGroup><TargetFramework>net10.0</TargetFramework></PropertyGroup></Project>
```

파일 `ApiLibrary/Tools.cs`:

```csharp
namespace Demo; public static class Tools { public static int Double(int value) => value * 2; }
```

## 자체 모델 라이브러리

```csharp
#r "Models/bin/Debug/net10.0/Models.dll"
Demo.Point point = new(2, 3);
UO.Print((point.X + point.Y).ToString());
```

파일 `Models/Models.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk"><PropertyGroup><TargetFramework>net10.0</TargetFramework></PropertyGroup></Project>
```

파일 `Models/Point.cs`:

```csharp
namespace Demo; public readonly record struct Point(int X, int Y);
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
