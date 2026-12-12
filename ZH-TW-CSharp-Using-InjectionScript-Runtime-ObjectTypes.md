[Українська](CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [Русский](RU-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [English](EN-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [Deutsch](DE-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [Français](FR-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [Italiano](IT-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [Español](ES-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [繁體中文](ZH-TW-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [日本語](JA-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [한국어](KO-CSharp-Using-InjectionScript-Runtime-ObjectTypes)

# `using InjectionScript.Runtime.ObjectTypes;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

描述引擎原生物件目錄的型別與成員。

代表型別 `NativeObjectTypeInfo`.

## 何時使用

自動完成或說明文件需要顯示引擎物件已註冊的工廠與成員時，可讀取 `NativeObjectTypeInfo`。

## 引擎中的可用性

- 明確匯入指示詞 `using InjectionScript.Runtime.ObjectTypes;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `InjectionScript.dll`

## 簡短範例 · .cs

```csharp
using InjectionScript.Runtime.ObjectTypes;

System.Console.WriteLine(typeof(NativeObjectTypeInfo).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using InjectionScript.Runtime.ObjectTypes;
using System;

Console.WriteLine(typeof(NativeObjectTypeInfo).GetProperties().Length);
```

## 相關主題

- [UO API](ZH-TW-Runtime-API-Alphabetical-Index)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
