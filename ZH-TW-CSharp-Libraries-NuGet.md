[Українська](CSharp-Libraries-NuGet) · [Русский](RU-CSharp-Libraries-NuGet) · [English](EN-CSharp-Libraries-NuGet) · [Deutsch](DE-CSharp-Libraries-NuGet) · [Français](FR-CSharp-Libraries-NuGet) · [Italiano](IT-CSharp-Libraries-NuGet) · [Español](ES-CSharp-Libraries-NuGet) · [繁體中文](ZH-TW-CSharp-Libraries-NuGet) · [日本語](JA-CSharp-Libraries-NuGet) · [한국어](KO-CSharp-Libraries-NuGet)

# 圖書館、項目和NuGet

[C# 引擎程式庫](ZH-TW-CSharp-Engine-Libraries)

[手冊C#](ZH-TW-CSharp-Language-Manual) · [範例UO](ZH-TW-Runtime-API-Alphabetical-Index)

函式庫`.dll`包含編譯類型。常規的`.csproj`可以引用另一個項目、本地庫或NuGet包。 `using` 連線名稱但不加入缺少的組件；此依賴項必須在啟動時可供編譯器使用。




<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(System.Math.Abs(-3));
```

結果:

```text
3
```

<!-- SIMPLE-CSharp-END -->

```xml
<ItemGroup>
  <ProjectReference Include="../Shared/Shared.csproj" />
  <Reference Include="LocalLibrary">
    <HintPath>lib/LocalLibrary.dll</HintPath>
  </Reference>
</ItemGroup>
```

在標準項目中，NuGet依賴項宣告為`PackageReference`並選擇版本。 `dotnet restore` 恢復包，`dotnet build` 編譯專案。要使用`.csproj`，您需要SDK；常規運行時和SDK解決不同的問題。

對於`.csx`腳本，有用於程序集引用的`#r`指令和用於來源腳本的`#load`（如果由主機配置）。遊戲API的連接方法和使用者項目輸入點在IDE模板中分別描述。不要在庫內創建第二個獨立的遊戲會話物件。

官方文件：[函式庫、專案和NuGet - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/program-structure/)。
