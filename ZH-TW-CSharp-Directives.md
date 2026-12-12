[Українська](CSharp-Directives) · [Русский](RU-CSharp-Directives) · [English](EN-CSharp-Directives) · [Deutsch](DE-CSharp-Directives) · [Français](FR-CSharp-Directives) · [Italiano](IT-CSharp-Directives) · [Español](ES-CSharp-Directives) · [繁體中文](ZH-TW-CSharp-Directives) · [日本語](JA-CSharp-Directives) · [한국어](KO-CSharp-Directives)

# 指令、語言版本和編譯選項

指令碼引擎隨附的 Roslyn 5.9 會為個別 `.cs` 和 `.csx` 檔案將 `LanguageVersion.Latest` 解析為 C# 14。對 `.csproj`，引擎會使用 SDK 為該專案評估的 `LangVersion` 值。以檔案為基礎程式中的 `#:` 指示詞由 `dotnet run --file` 處理。 [C# 14 功能](ZH-TW-CSharp-14-Examples) · [編譯器選項](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/compiler-options/)

[手冊C#](ZH-TW-CSharp-Language-Manual) · [範例UO](ZH-TW-Runtime-API-Alphabetical-Index)

指令開頭為 `#` 在該行的開頭： `#if/#elif/#else/#endif`, `#define`, `#undef`, `#region`, `#endregion`, `#warning`, `#error`, `#line`, `#pragma`, `#nullable`。它們控制編譯或診斷。 `#region` 組織編輯器，但不建立範圍。




<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
#define REPORT
#if REPORT
System.Console.WriteLine("Enabled");
#else
System.Console.WriteLine("Disabled");
#endif
```

結果:

```text
Enabled
```

<!-- SIMPLE-CSharp-END -->

```csharp
#nullable enable
string? name = null;
UO.Print(name ?? "unknown");
```

```csharp
#if DEBUG
UO.Print("Debug configuration");
#else
UO.Print("Regular configuration");
#endif
```

典型的項目在`.csproj`中定義了`TargetFramework`、`LangVersion`、`Nullable`、`AllowUnsafeBlocks`等屬性。語法由編譯器決定，可用的API也由目標平台和相依性決定。

在 C# 的現代功能中，原始字串、集合表達式、主建構子、列表模式、`required`、進階引用功能、`field` 的擴展和屬性都很重要。要了解特定版本的確切術語，請使用該語言的官方歷史；預覽功能由單獨的項目參數啟用。

官方文件：[指令、語言版本和編譯選項 - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives)。
