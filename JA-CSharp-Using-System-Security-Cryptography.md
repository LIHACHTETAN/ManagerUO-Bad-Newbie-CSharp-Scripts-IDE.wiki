[Українська](CSharp-Using-System-Security-Cryptography) · [Русский](RU-CSharp-Using-System-Security-Cryptography) · [English](EN-CSharp-Using-System-Security-Cryptography) · [Deutsch](DE-CSharp-Using-System-Security-Cryptography) · [Français](FR-CSharp-Using-System-Security-Cryptography) · [Italiano](IT-CSharp-Using-System-Security-Cryptography) · [Español](ES-CSharp-Using-System-Security-Cryptography) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Cryptography) · [日本語](JA-CSharp-Using-System-Security-Cryptography) · [한국어](KO-CSharp-Using-System-Security-Cryptography)

# `using System.Security.Cryptography;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

ハッシュ、安全な乱数、暗号化プリミティブを提供します。

代表的な型 `SHA256`.

## 使用する場面

`SHA256.HashData` でバイト列のフィンガープリントを計算し、信頼できる参照値と比較します。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Security.Cryptography;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Private.CoreLib.dll`, `System.Security.Cryptography.dll`
- アセンブリが型を別の DLL に転送 `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Cryptography.Pkcs.dll`, `System.Security.Cryptography.ProtectedData.dll`, `System.Security.Cryptography.dll`

## 短い例 · .cs

```csharp
using System.Security.Cryptography;

System.Console.WriteLine(typeof(SHA256).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Security.Cryptography;
using System;

byte[] digest = SHA256.HashData("sample"u8);
Console.WriteLine(Convert.ToHexString(digest));
```

## 関連項目

- [Microsoft Learn · System.Security.Cryptography](https://learn.microsoft.com/dotnet/api/system.security.cryptography?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
