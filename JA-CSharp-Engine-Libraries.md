[Українська](CSharp-Engine-Libraries) · [Русский](RU-CSharp-Engine-Libraries) · [English](EN-CSharp-Engine-Libraries) · [Deutsch](DE-CSharp-Engine-Libraries) · [Français](FR-CSharp-Engine-Libraries) · [Italiano](IT-CSharp-Engine-Libraries) · [Español](ES-CSharp-Engine-Libraries) · [繁體中文](ZH-TW-CSharp-Engine-Libraries) · [日本語](JA-CSharp-Engine-Libraries) · [한국어](KO-CSharp-Engine-Libraries)

# C# エンジンのライブラリ

[C# 名前空間](JA-CSharp-Using-Index)

スクリプトは .NET 10 で実行されます。使用できるアセンブリはコンパイルを要求するプロセスによって異なります。単体クライアント、バックグラウンドセッション、オフラインエディターで参照の構成が異なる場合があります。

ゲーム操作には `ClassicUO.CSharp.dll` の公開 API `UO.*` を使用します。オフラインエディターでは構文と型を確認できます。ゲーム操作にはアクティブなセッションが必要です。`InjectionScript.dll` には `InjectionScript.Runtime` 互換レイヤーが含まれます。

- [`UO` ゲームコマンド](JA-Runtime-API-Alphabetical-Index)
- [アセンブリと NuGet](JA-CSharp-Libraries-NuGet)

エンジンは `.csx` スクリプトで次の名前空間を自動的にインポートします。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
```

`using` で使用できるのは、すでに参照されているアセンブリの名前です。DLL を追加するには、ホストが対応していれば `#r` を使用するか、`.csproj` に参照を追加します。`System.Globalization` と `System.Text.RegularExpressions` は通常 `using` の追加だけで使用できます。

## 標準ライブラリの例

```csharp
using System.Globalization;
using System.Text.RegularExpressions;

int amount = int.Parse(Regex.Match("ore: 123", @"\d+").Value, CultureInfo.InvariantCulture);
UO.Print(amount.ToString(CultureInfo.InvariantCulture));
```

スクリプトの出力に `123` を表示します。

## 配布物の内部アセンブリ

`cuo.dll`、`cuoapi.dll`、`ClassicUO.Assets.dll`、`ClassicUO.IO.dll`、`ClassicUO.Renderer.dll`、`ClassicUO.Utility.dll` はクライアントとエンジンの一部です。`ClassicUO.Manager.Core.dll`、`ClassicUO.SessionHost.dll`、`ClassicUO.SessionTools.dll` は Manager、バックグラウンドセッション、エディターを支えます。内部型はビルド間で変更されることがあります。

## ライブラリのリファレンス

- [.NET 10 · Microsoft Learn](https://learn.microsoft.com/dotnet/api/?view=net-10.0)
- [FNA · Microsoft.Xna.Framework](https://fna-xna.github.io/)
- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
