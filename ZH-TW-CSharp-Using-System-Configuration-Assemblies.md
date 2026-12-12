[Українська](CSharp-Using-System-Configuration-Assemblies) · [Русский](RU-CSharp-Using-System-Configuration-Assemblies) · [English](EN-CSharp-Using-System-Configuration-Assemblies) · [Deutsch](DE-CSharp-Using-System-Configuration-Assemblies) · [Français](FR-CSharp-Using-System-Configuration-Assemblies) · [Italiano](IT-CSharp-Using-System-Configuration-Assemblies) · [Español](ES-CSharp-Using-System-Configuration-Assemblies) · [繁體中文](ZH-TW-CSharp-Using-System-Configuration-Assemblies) · [日本語](JA-CSharp-Using-System-Configuration-Assemblies) · [한국어](KO-CSharp-Using-System-Configuration-Assemblies)

# `using System.Configuration.Assemblies;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

舊式組件雜湊與相容性識別碼。

代表型別 `AssemblyHashAlgorithm`.

## 何時使用

稽核舊套件時，檢視其組件中繼資料記載的名稱。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Configuration.Assemblies;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

## 簡短範例 · .cs

```csharp
using System.Configuration.Assemblies;

System.Console.WriteLine(typeof(AssemblyHashAlgorithm).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using System.Configuration.Assemblies;

Console.WriteLine(string.Join(", ", Enum.GetNames<AssemblyHashAlgorithm>()));
```

## 相關主題

- [Microsoft Learn · System.Configuration.Assemblies](https://learn.microsoft.com/dotnet/api/system.configuration.assemblies?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration.assemblies?view=net-10.0`
