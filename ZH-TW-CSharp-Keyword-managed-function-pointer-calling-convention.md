[Українська](CSharp-Keyword-managed-function-pointer-calling-convention) · [Русский](RU-CSharp-Keyword-managed-function-pointer-calling-convention) · [English](EN-CSharp-Keyword-managed-function-pointer-calling-convention) · [Deutsch](DE-CSharp-Keyword-managed-function-pointer-calling-convention) · [Français](FR-CSharp-Keyword-managed-function-pointer-calling-convention) · [Italiano](IT-CSharp-Keyword-managed-function-pointer-calling-convention) · [Español](ES-CSharp-Keyword-managed-function-pointer-calling-convention) · [繁體中文](ZH-TW-CSharp-Keyword-managed-function-pointer-calling-convention) · [日本語](JA-CSharp-Keyword-managed-function-pointer-calling-convention) · [한국어](KO-CSharp-Keyword-managed-function-pointer-calling-convention)

# C#: `managed` — 函數指標呼叫約定

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

delegate* 类型中的 Managed 指定托管调用协议；这也是默认选项。地址是通过&运算符从静态方法中获取的。指针声明和调用在不安全的上下文中执行；该项目必须允许不安全的块。函數指標不是委託對象。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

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

請在專案中啟用 `<AllowUnsafeBlocks>true</AllowUnsafeBlocks>`。指標僅在所示範圍內有效。

結果:

```text
8
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
delegate* managed<int, int> operation = &Transform;
```

## 計算平方的靜態方法的位址

文件`Example.csproj`：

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

文件`Program.cs`：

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

結果：

```text
49
```

## 將選定的操作傳遞給另一個方法

文件`Example.csproj`：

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

文件`Program.cs`：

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

結果：

```text
11
5
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/unsafe-code#function-pointers)。
