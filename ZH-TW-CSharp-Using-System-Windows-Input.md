[Українська](CSharp-Using-System-Windows-Input) · [Русский](RU-CSharp-Using-System-Windows-Input) · [English](EN-CSharp-Using-System-Windows-Input) · [Deutsch](DE-CSharp-Using-System-Windows-Input) · [Français](FR-CSharp-Using-System-Windows-Input) · [Italiano](IT-CSharp-Using-System-Windows-Input) · [Español](ES-CSharp-Using-System-Windows-Input) · [繁體中文](ZH-TW-CSharp-Using-System-Windows-Input) · [日本語](JA-CSharp-Using-System-Windows-Input) · [한국어](KO-CSharp-Using-System-Windows-Input)

# `using System.Windows.Input;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

定義使用者介面繫結常用的命令合約。

代表型別 `ICommand`.

## 何時使用

相容的介面需讓命令透過 `CanExecute` 決定按鈕是否可用時，可將 `ICommand` 繫結至按鈕。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Windows.Input;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.ObjectModel.dll`
- 組件將型別轉送到另一個 DLL `System.ObjectModel.dll`

## 簡短範例 · .cs

```csharp
using System.Windows.Input;

System.Console.WriteLine(typeof(ICommand).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Windows.Input;
using System;

ICommand? command = null;
Console.WriteLine(command?.CanExecute(null) ?? false);
```

## 相關主題

- [Microsoft Learn · System.Windows.Input](https://learn.microsoft.com/dotnet/api/system.windows.input?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
