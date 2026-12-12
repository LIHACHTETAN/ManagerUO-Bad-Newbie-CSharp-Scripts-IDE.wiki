[Українська](CSharp-Using-System-Collections-Immutable) · [Русский](RU-CSharp-Using-System-Collections-Immutable) · [English](EN-CSharp-Using-System-Collections-Immutable) · [Deutsch](DE-CSharp-Using-System-Collections-Immutable) · [Français](FR-CSharp-Using-System-Collections-Immutable) · [Italiano](IT-CSharp-Using-System-Collections-Immutable) · [Español](ES-CSharp-Using-System-Collections-Immutable) · [繁體中文](ZH-TW-CSharp-Using-System-Collections-Immutable) · [日本語](JA-CSharp-Using-System-Collections-Immutable) · [한국어](KO-CSharp-Using-System-Collections-Immutable)

# `using System.Collections.Immutable;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

更新時產生新值的不可變集合。

代表型別 `ImmutableArray<T>`.

## 何時使用

建立下一份背包快照時保留上一份資料。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Collections.Immutable;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Collections.Immutable.dll`

## 簡短範例 · .cs

```csharp
using System.Collections.Immutable;

System.Console.WriteLine(typeof(ImmutableArray<int>).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using System.Collections.Immutable;

var before = ImmutableArray.Create(12, 18);
var after = before.Add(25);
Console.WriteLine($"{before.Length} -> {after.Length}");
```

## 相關主題

- [Microsoft Learn · System.Collections.Immutable](https://learn.microsoft.com/dotnet/api/system.collections.immutable?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable?view=net-10.0`
