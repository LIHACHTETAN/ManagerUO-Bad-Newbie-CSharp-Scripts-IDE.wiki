[Українська](CSharp-Directive-Load) · [Русский](RU-CSharp-Directive-Load) · [English](EN-CSharp-Directive-Load) · [Deutsch](DE-CSharp-Directive-Load) · [Français](FR-CSharp-Directive-Load) · [Italiano](IT-CSharp-Directive-Load) · [Español](ES-CSharp-Directive-Load) · [繁體中文](ZH-TW-CSharp-Directive-Load) · [日本語](JA-CSharp-Directive-Load) · [한국어](KO-CSharp-Directive-Load)

# .csx 出力の接続

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

スクリプト ディレクティブは別の .csx ファイルをロードします。通常のプロジェクトの場合は、コンパイルまたは ProjectReference を使用します。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.csx)

この例を `Example.csx` として別に保存し、このページの他の例とは独立して実行してください。

`Example.csx`:

```csharp
#load "helper.csx"
UO.Print(Double(4).ToString());
```

`helper.csx`:

```csharp
int Double(int value) => value * 2;
```

結果:

```text
8
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
#load "helper.csx"
```

## 独立した補助機能

```csharp
#load "helper.csx"
UO.Print(Double(4).ToString());
```

ファイル`helper.csx`:

```csharp
int Double(int value) => value * 2;
```

## 設定ファイル

```csharp
#load "settings.csx"
UO.Print($"{ProfileName}:{Limit}");
```

ファイル`settings.csx`:

```csharp
string ProfileName = "Archer";
int Limit = 3;
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives)。
