[Українська](CSharp-Directives) · [Русский](RU-CSharp-Directives) · [English](EN-CSharp-Directives) · [Deutsch](DE-CSharp-Directives) · [Français](FR-CSharp-Directives) · [Italiano](IT-CSharp-Directives) · [Español](ES-CSharp-Directives) · [繁體中文](ZH-TW-CSharp-Directives) · [日本語](JA-CSharp-Directives) · [한국어](KO-CSharp-Directives)

# ディレクティブ、言語バージョン、コンパイル オプション

エンジンに付属する Roslyn 5.9 では、個別の `.cs` および `.csx` に指定する `LanguageVersion.Latest` は C# 14 になります。`.csproj` については、SDK がプロジェクトに対して評価した `LangVersion` の値を使います。ファイルベースアプリの `#:` ディレクティブは `dotnet run --file` が処理します。 [C# 14 の機能](JA-CSharp-14-Examples) · [コンパイラオプション](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/compiler-options/)

[マニュアルC#](JA-CSharp-Language-Manual) · [例題UO](JA-Runtime-API-Alphabetical-Index)

ディレクティブは行の先頭が `#` で始まります: `#if/#elif/#else/#endif`、`#define`、`#undef`、`#region`、`#endregion`、`#warning`、`#error`、`#line`、`#pragma`、 `#nullable`。これらはコンパイルまたは診断を制御します。 `#region` はエディターを構成しますが、スコープは作成しません。




<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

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

一般的なプロジェクトでは、`TargetFramework`、`LangVersion`、`Nullable`、`AllowUnsafeBlocks` およびその他のプロパティが `.csproj` で定義されます。構文はコンパイラによって決定され、利用可能な API もターゲット プラットフォームと依存関係によって決まります。

C# の最新機能のうち、生の文字列、コレクション式、一次コンストラクター、リスト パターン、`required`、高度な ref 機能、拡張機能、`field` のプロパティが重要です。特定のバージョンの正確な用語については、その言語の公式履歴を使用してください。プレビュー機能は、別のプロジェクト パラメータによって有効になります。

公式ドキュメント: [ディレクティブ、言語バージョン、およびコンパイル オプション - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives)。
