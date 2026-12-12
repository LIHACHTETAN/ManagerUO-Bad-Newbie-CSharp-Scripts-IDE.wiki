[Українська](CSharp-Using-System-Security-Cryptography-Pkcs) · [Русский](RU-CSharp-Using-System-Security-Cryptography-Pkcs) · [English](EN-CSharp-Using-System-Security-Cryptography-Pkcs) · [Deutsch](DE-CSharp-Using-System-Security-Cryptography-Pkcs) · [Français](FR-CSharp-Using-System-Security-Cryptography-Pkcs) · [Italiano](IT-CSharp-Using-System-Security-Cryptography-Pkcs) · [Español](ES-CSharp-Using-System-Security-Cryptography-Pkcs) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Cryptography-Pkcs) · [日本語](JA-CSharp-Using-System-Security-Cryptography-Pkcs) · [한국어](KO-CSharp-Using-System-Security-Cryptography-Pkcs)

# `using System.Security.Cryptography.Pkcs;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

CMS/PKCS #7 の署名付きメッセージやエンベロープ付きメッセージを表します。

代表的な型 `SignedCms`.

## 使用する場面

CMS または PKCS#7 コンテナーで受信した内容の署名を検証するには `SignedCms` を使います。

## エンジンでの利用可否

- 追加のアセンブリ参照が必要 `using System.Security.Cryptography.Pkcs;`
- アセンブリ `System.Security.Cryptography.Pkcs.dll`
- アセンブリが型を別の DLL に転送 `System.Security.Cryptography.Pkcs.dll`

## 短い例 · .cs

外部アセンブリを使う例には、配布構成に追加の依存関係が必要です。

```csharp
using System.Security.Cryptography.Pkcs;

System.Console.WriteLine(typeof(SignedCms).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Security.Cryptography.Pkcs;
using System;

var cms = new SignedCms(new ContentInfo("sample"u8.ToArray()));
Console.WriteLine(cms.ContentInfo.Content.Length);
```

## 関連項目

- [Microsoft Learn · System.Security.Cryptography.Pkcs](https://learn.microsoft.com/dotnet/api/system.security.cryptography.pkcs?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
