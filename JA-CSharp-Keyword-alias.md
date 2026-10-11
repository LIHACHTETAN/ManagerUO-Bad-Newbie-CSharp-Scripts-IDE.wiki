[Українська](CSharp-Keyword-alias) · [Русский](RU-CSharp-Keyword-alias) · [English](EN-CSharp-Keyword-alias) · [Deutsch](DE-CSharp-Keyword-alias) · [Français](FR-CSharp-Keyword-alias) · [Italiano](IT-CSharp-Keyword-alias) · [Español](ES-CSharp-Keyword-alias) · [繁體中文](ZH-TW-CSharp-Keyword-alias) · [日本語](JA-CSharp-Keyword-alias) · [한국어](KO-CSharp-Keyword-alias)

# C#: `alias`

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

外部アセンブリ エイリアスは、別のルート名前空間を追加します。これにより、異なるアセンブリからの同一の完全修飾型名を区別できるようになります。エイリアスはプロジェクト内の参照用に指定されます。コードでは、エイリアスは extern エイリアスを介して宣言され、:: 演算子とともに使用されます。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

表示したすべてのファイルを同じフォルダーに保存し、`Example.csproj` を実行してください。`Example.cs` 単体には Tools エイリアスの参照設定がありません。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
extern alias Tools;
System.Console.WriteLine(Tools::Demo.Number.Value);
```

`Dependency.cs`:

```csharp
// PROJECT-EXAMPLE
namespace Demo; public static class Number { public static int Value => 7; }
```

`Dependency.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk"><PropertyGroup><TargetFramework>net10.0</TargetFramework><EnableDefaultCompileItems>false</EnableDefaultCompileItems></PropertyGroup><ItemGroup><Compile Include="Dependency.cs" /></ItemGroup></Project>
```

`Example.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk"><PropertyGroup><OutputType>Exe</OutputType><TargetFramework>net10.0</TargetFramework><EnableDefaultCompileItems>false</EnableDefaultCompileItems></PropertyGroup><ItemGroup><Compile Include="Example.cs" /><ProjectReference Include="Dependency.csproj"><Aliases>Tools</Aliases></ProjectReference></ItemGroup></Project>
```

```powershell
dotnet run --project Example.csproj
```

結果:

```text
7
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
extern alias Legacy;
using OldLabel = Legacy::Shared.Label;
```

## エイリアスを介したローカル ライブラリへのアクセス

ファイル`Example.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <LangVersion>14.0</LangVersion>
    <Nullable>enable</Nullable>
    
  </PropertyGroup>
  <ItemGroup>
    <Compile Remove="Dependency/**/*.cs" />
    <ProjectReference Include="Dependency/Dependency.csproj"><Aliases>Legacy</Aliases></ProjectReference>
  </ItemGroup>
</Project>
```

ファイル`Program.cs`:

```csharp
extern alias Legacy;
using System;

internal static class Program
{
    public static void Main()
    {
        var label = new Legacy::Shared.Label("Local library");
        Console.WriteLine(label.Text);
    }
}
```

ファイル`Dependency/Dependency.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk"><PropertyGroup><TargetFramework>net10.0</TargetFramework></PropertyGroup></Project>
```

ファイル`Dependency/Label.cs`:

```csharp
namespace Shared;
public sealed class Label(string text)
{
    public string Text { get; } = text;
}
```

結果：

```text
Local library
```

## 同じ完全修飾型名を持つ 2 つのライブラリ

ファイル`Example.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <LangVersion>14.0</LangVersion>
    <Nullable>enable</Nullable>
    
  </PropertyGroup>
  <ItemGroup>
    <Compile Remove="LegacyDependency/**/*.cs;ModernDependency/**/*.cs" />
    <ProjectReference Include="LegacyDependency/LegacyDependency.csproj"><Aliases>OldApi</Aliases></ProjectReference>
    <ProjectReference Include="ModernDependency/ModernDependency.csproj"><Aliases>NewApi</Aliases></ProjectReference>
  </ItemGroup>
</Project>
```

ファイル`Program.cs`:

```csharp
extern alias OldApi;
extern alias NewApi;
using System;
using OldCounter = OldApi::Shared.Counter;
using NewCounter = NewApi::Shared.Counter;

internal static class Program
{
    public static void Main()
    {
        Console.WriteLine($"Old: {OldCounter.Scale(5)}");
        Console.WriteLine($"New: {NewCounter.Scale(5)}");
    }
}
```

ファイル`LegacyDependency/LegacyDependency.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk"><PropertyGroup><TargetFramework>net10.0</TargetFramework></PropertyGroup></Project>
```

ファイル`LegacyDependency/Counter.cs`:

```csharp
namespace Shared;
public static class Counter { public static int Scale(int value) => value * 2; }
```

ファイル`ModernDependency/ModernDependency.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk"><PropertyGroup><TargetFramework>net10.0</TargetFramework></PropertyGroup></Project>
```

ファイル`ModernDependency/Counter.cs`:

```csharp
namespace Shared;
public static class Counter { public static int Scale(int value) => value * 3; }
```

結果：

```text
Old: 10
New: 15
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/extern-alias)。
