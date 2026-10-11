[Українська](CSharp-Keyword-unmanaged-generic-type-constraint) · [Русский](RU-CSharp-Keyword-unmanaged-generic-type-constraint) · [English](EN-CSharp-Keyword-unmanaged-generic-type-constraint) · [Deutsch](DE-CSharp-Keyword-unmanaged-generic-type-constraint) · [Français](FR-CSharp-Keyword-unmanaged-generic-type-constraint) · [Italiano](IT-CSharp-Keyword-unmanaged-generic-type-constraint) · [Español](ES-CSharp-Keyword-unmanaged-generic-type-constraint) · [繁體中文](ZH-TW-CSharp-Keyword-unmanaged-generic-type-constraint) · [日本語](JA-CSharp-Keyword-unmanaged-generic-type-constraint) · [한국어](KO-CSharp-Keyword-unmanaged-generic-type-constraint)

# C#: `unmanaged` — タイプパラメータ制限

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

where T : アンマネージ制約では、構成内にマネージド参照を含まない値型のみが許可されます。これにより、許可された安全でないコンテキストで sizeof(T) と T* を使用できるようになります。これは型の制約であり、関数呼び出し規則ではありません。別の構造体や new() とは結合されません。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int Size<T>() where T : unmanaged
{
    unsafe { return sizeof(T); }
}
System.Console.WriteLine(Size<int>());
```

結果:

```text
4
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
static int ByteSize<T>() where T : unmanaged;
static void Swap<T>(T* left, T* right) where T : unmanaged;
```

## 参照のない単純な型と構造体のサイズ

ファイル`Example.csproj`:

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

ファイル`Program.cs`:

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

結果：

```text
4
8
```

## ポインタを介した一般化された値の交換

ファイル`Example.csproj`:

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

ファイル`Program.cs`:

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

結果：

```text
25,10
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters#unmanaged-constraint)。
