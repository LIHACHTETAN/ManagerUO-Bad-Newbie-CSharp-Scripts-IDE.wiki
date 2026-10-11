[Українська](CSharp-Structure) · [Русский](RU-CSharp-Structure) · [English](EN-CSharp-Structure) · [Deutsch](DE-CSharp-Structure) · [Français](FR-CSharp-Structure) · [Italiano](IT-CSharp-Structure) · [Español](ES-CSharp-Structure) · [繁體中文](ZH-TW-CSharp-Structure) · [日本語](JA-CSharp-Structure) · [한국어](KO-CSharp-Structure)

# 程式和腳本結構

[手冊C#](ZH-TW-CSharp-Language-Manual) · [範例UO](ZH-TW-Runtime-API-Alphabetical-Index)

C# 程式由型別宣告、方法、表達式和運算子組成。 `using` 連接命名空間； `namespace` 組織類型；該類別儲存資料和行為。方法代碼位於`{ }`內部，常規語句以`;`結尾。

## 簡單場景.csx

嵌入腳本接收`UO`、`Args`、`Cancellation`和`WaitAsync`。語句是從上到下執行的。不需要`Program`類。

```csharp
string message = "Script started";
UO.Print(message);
await WaitAsync(100);
UO.Print($"X={UO.GetX()}, Y={UO.GetY()}");
```

## 具有自訂功能的腳本

聲明一個函數本身並不運行它。 `ReportPosition()`的呼喚是由她的身體發出的。

```csharp
void ReportPosition()
{
    int x = UO.GetX();
    int y = UO.GetY();
    UO.Print($"Position: {x}, {y}");
}

ReportPosition();
await WaitAsync(100);
ReportPosition();
```

## 正常程序.cs

在典型的專案中，入口點是`Main`或頂級程式碼。命名空間、多個檔案和自訂程式庫被設計為標準的C#專案。

```csharp
// PROJECT-EXAMPLE
using System;

namespace UserTools;

internal static class Program
{
    private static int Main(string[] args)
    {
        Console.WriteLine(args.Length > 0 ? args[0] : "Ready");
        return 0;
    }
}
```

## 專案文件

`.csproj` 描述目標平台、來源、依賴項和編譯選項。 `.cs` 儲存代碼。 `.csx` 表示用於腳本運行的腳本。更改擴展名不會自動更改程式的結構或入口點。

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>
</Project>
```

典型結構：`MyScript.csproj`、`Program.cs`、`Models/`、`Services/`。小場景下，一個`.csx`就夠了。在遊戲類別中，API透過參數或欄位明確傳遞；任意常規項目本身不會收到全域`UO`。

官方文件：[程式和腳本結構 - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/program-structure/)。
