[Українська](CSharp-Keyword-unmanaged-function-pointer-calling-convention) · [Русский](RU-CSharp-Keyword-unmanaged-function-pointer-calling-convention) · [English](EN-CSharp-Keyword-unmanaged-function-pointer-calling-convention) · [Deutsch](DE-CSharp-Keyword-unmanaged-function-pointer-calling-convention) · [Français](FR-CSharp-Keyword-unmanaged-function-pointer-calling-convention) · [Italiano](IT-CSharp-Keyword-unmanaged-function-pointer-calling-convention) · [Español](ES-CSharp-Keyword-unmanaged-function-pointer-calling-convention) · [繁體中文](ZH-TW-CSharp-Keyword-unmanaged-function-pointer-calling-convention) · [日本語](JA-CSharp-Keyword-unmanaged-function-pointer-calling-convention) · [한국어](KO-CSharp-Keyword-unmanaged-function-pointer-calling-convention)

# C#: `unmanaged` — 関数ポインター呼び出し規約

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

delegate* タイプの unmanaged は、アンマネージド呼び出し規則を指定します。リストがない場合は、プラットフォーム契約が使用されます。 Cdecl は角括弧内で明示的に指定できます。 UnmanagedCallersOnly を含む静的 C# メソッドは、通常のマネージド呼び出しではなく、互換性のあるアンマネージド ポインターを介して呼び出されます。プロジェクトでは安全でないブロックが許可されています。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
unsafe
{
    delegate* unmanaged[Cdecl]<int, int> twice = &Tools.Twice;
    System.Console.WriteLine(twice(4));
}
static class Tools { [System.Runtime.InteropServices.UnmanagedCallersOnly(CallConvs = new[] { typeof(System.Runtime.CompilerServices.CallConvCdecl) })] public static int Twice(int value) => value * 2; }
```

プロジェクトで `<AllowUnsafeBlocks>true</AllowUnsafeBlocks>` を有効にしてください。ポインターは示されたスコープ内でのみ有効です。

結果:

```text
8
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
delegate* unmanaged<int, int> operation = &Transform;
delegate* unmanaged[Cdecl]<int, int> callback = &TransformCdecl;
```

## アンマネージド プラットフォーム契約を伴う通話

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
using System.Runtime.InteropServices;

internal static unsafe class Program
{
    public static void Main()
    {
        delegate* unmanaged<int, int> doubleValue = &DoubleValue;
        Console.WriteLine(doubleValue(12));
    }
    [UnmanagedCallersOnly]
    private static int DoubleValue(int value) => value * 2;
}
```

結果：

```text
24
```

## 明示的に指定された Cdecl 規約を使用したコールバック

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
using System.Runtime.CompilerServices;
using System.Runtime.InteropServices;

internal static unsafe class Program
{
    public static void Main()
    {
        delegate* unmanaged[Cdecl]<int, int, int> callback = &Difference;
        int result = InvokeCallback(callback, 14, 5);
        Console.WriteLine(result);
    }
    private static int InvokeCallback(delegate* unmanaged[Cdecl]<int, int, int> callback,
        int left, int right) => callback(left, right);
    [UnmanagedCallersOnly(CallConvs = new[] { typeof(CallConvCdecl) })]
    private static int Difference(int left, int right) => left - right;
}
```

結果：

```text
9
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/unsafe-code#function-pointers)。
