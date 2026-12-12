[Українська](CSharp-Engine-Libraries) · [Русский](RU-CSharp-Engine-Libraries) · [English](EN-CSharp-Engine-Libraries) · [Deutsch](DE-CSharp-Engine-Libraries) · [Français](FR-CSharp-Engine-Libraries) · [Italiano](IT-CSharp-Engine-Libraries) · [Español](ES-CSharp-Engine-Libraries) · [繁體中文](ZH-TW-CSharp-Engine-Libraries) · [日本語](JA-CSharp-Engine-Libraries) · [한국어](KO-CSharp-Engine-Libraries)

# C# 引擎程式庫

[C# 命名空間](ZH-TW-CSharp-Using-Index)

指令碼在 .NET 10 上執行。可用的組件取決於要求編譯的處理程序。獨立用戶端、背景工作階段及離線編輯器提供的參考組合可能不同。

遊戲操作請使用 `ClassicUO.CSharp.dll` 的公開 `UO.*` API。離線編輯器可以檢查語法和型別。遊戲操作需要作用中的工作階段。`InjectionScript.dll` 包含 `InjectionScript.Runtime` 相容層。

- [`UO` 遊戲指令](ZH-TW-Runtime-API-Alphabetical-Index)
- [組件與 NuGet](ZH-TW-CSharp-Libraries-NuGet)

引擎會在 `.csx` 指令碼中自動匯入下列命名空間。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
```

`using` 讓程式碼使用已參考組件中的名稱。若要加入 DLL，可在主機支援時使用 `#r`，或於 `.csproj` 中加入參考。`System.Globalization` 與 `System.Text.RegularExpressions` 通常只需新增 `using` 指示詞。

## 標準程式庫範例

```csharp
using System.Globalization;
using System.Text.RegularExpressions;

int amount = int.Parse(Regex.Match("ore: 123", @"\d+").Value, CultureInfo.InvariantCulture);
UO.Print(amount.ToString(CultureInfo.InvariantCulture));
```

在指令碼輸出中顯示 `123`。

## 發行版本中的內部組件

`cuo.dll`、`cuoapi.dll`、`ClassicUO.Assets.dll`、`ClassicUO.IO.dll`、`ClassicUO.Renderer.dll` 和 `ClassicUO.Utility.dll` 屬於用戶端與引擎。`ClassicUO.Manager.Core.dll`、`ClassicUO.SessionHost.dll` 和 `ClassicUO.SessionTools.dll` 支援 Manager、背景工作階段與編輯器。內部型別可能因版本而變更。

## 程式庫參考文件

- [.NET 10 · Microsoft Learn](https://learn.microsoft.com/dotnet/api/?view=net-10.0)
- [FNA · Microsoft.Xna.Framework](https://fna-xna.github.io/)
- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
