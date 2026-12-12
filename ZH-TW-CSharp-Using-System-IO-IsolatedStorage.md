[Українська](CSharp-Using-System-IO-IsolatedStorage) · [Русский](RU-CSharp-Using-System-IO-IsolatedStorage) · [English](EN-CSharp-Using-System-IO-IsolatedStorage) · [Deutsch](DE-CSharp-Using-System-IO-IsolatedStorage) · [Français](FR-CSharp-Using-System-IO-IsolatedStorage) · [Italiano](IT-CSharp-Using-System-IO-IsolatedStorage) · [Español](ES-CSharp-Using-System-IO-IsolatedStorage) · [繁體中文](ZH-TW-CSharp-Using-System-IO-IsolatedStorage) · [日本語](JA-CSharp-Using-System-IO-IsolatedStorage) · [한국어](KO-CSharp-Using-System-IO-IsolatedStorage)

# `using System.IO.IsolatedStorage;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

依隔離範圍管理應用程式儲存空間。

代表型別 `IsolatedStorageFile`.

## 何時使用

若相容性程式碼需要依使用者或組件保留獨立檔案儲存空間，可使用 `IsolatedStorageScope`。

## 引擎中的可用性

- 明確匯入指示詞 `using System.IO.IsolatedStorage;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.IO.IsolatedStorage.dll`
- 組件將型別轉送到另一個 DLL `System.IO.IsolatedStorage.dll`

## 簡短範例 · .cs

```csharp
using System.IO.IsolatedStorage;

System.Console.WriteLine(typeof(IsolatedStorageFile).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.IO.IsolatedStorage;
using System;

var scope = IsolatedStorageScope.User | IsolatedStorageScope.Assembly;
Console.WriteLine(scope.HasFlag(IsolatedStorageScope.User));
```

## 相關主題

- [Microsoft Learn · System.IO.IsolatedStorage](https://learn.microsoft.com/dotnet/api/system.io.isolatedstorage?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
