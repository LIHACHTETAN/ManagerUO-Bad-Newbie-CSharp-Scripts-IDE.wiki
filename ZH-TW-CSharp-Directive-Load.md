[Українська](CSharp-Directive-Load) · [Русский](RU-CSharp-Directive-Load) · [English](EN-CSharp-Directive-Load) · [Deutsch](DE-CSharp-Directive-Load) · [Français](FR-CSharp-Directive-Load) · [Italiano](IT-CSharp-Directive-Load) · [Español](ES-CSharp-Directive-Load) · [繁體中文](ZH-TW-CSharp-Directive-Load) · [日本語](JA-CSharp-Directive-Load) · [한국어](KO-CSharp-Directive-Load)

# 聯繫 .csx 當地人

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

腳本指令載入另一個 .csx 檔案。對於常規項目，請使用編譯或ProjectReference。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.csx)

請將此範例另存為 `Example.csx`，並與本頁其他範例分開執行。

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

## 句法

```csharp
#load "helper.csx"
```

## 獨立的輔助功能

```csharp
#load "helper.csx"
UO.Print(Double(4).ToString());
```

文件`helper.csx`：

```csharp
int Double(int value) => value * 2;
```

## 設定檔

```csharp
#load "settings.csx"
UO.Print($"{ProfileName}:{Limit}");
```

文件`settings.csx`：

```csharp
string ProfileName = "Archer";
int Limit = 3;
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives)。
