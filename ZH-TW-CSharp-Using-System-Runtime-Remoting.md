[Українська](CSharp-Using-System-Runtime-Remoting) · [Русский](RU-CSharp-Using-System-Runtime-Remoting) · [English](EN-CSharp-Using-System-Runtime-Remoting) · [Deutsch](DE-CSharp-Using-System-Runtime-Remoting) · [Français](FR-CSharp-Using-System-Runtime-Remoting) · [Italiano](IT-CSharp-Using-System-Runtime-Remoting) · [Español](ES-CSharp-Using-System-Runtime-Remoting) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Remoting) · [日本語](JA-CSharp-Using-System-Runtime-Remoting) · [한국어](KO-CSharp-Using-System-Runtime-Remoting)

# `using System.Runtime.Remoting;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

包含 ObjectHandle 等舊版相容性型別。

代表型別 `ObjectHandle`.

## 何時使用

舊版啟用介面仍傳回包裝值時，可在相容性程式碼使用 `ObjectHandle.Unwrap` 取出原值。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Runtime.Remoting;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`

## 簡短範例 · .cs

```csharp
using System.Runtime.Remoting;

System.Console.WriteLine(typeof(ObjectHandle).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Runtime.Remoting;
using System;

var handle = new ObjectHandle("hello");
Console.WriteLine(handle.Unwrap());
```

## 相關主題

- [Microsoft Learn · System.Runtime.Remoting](https://learn.microsoft.com/dotnet/api/system.runtime.remoting?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
