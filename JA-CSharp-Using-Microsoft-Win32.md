[Українська](CSharp-Using-Microsoft-Win32) · [Русский](RU-CSharp-Using-Microsoft-Win32) · [English](EN-CSharp-Using-Microsoft-Win32) · [Deutsch](DE-CSharp-Using-Microsoft-Win32) · [Français](FR-CSharp-Using-Microsoft-Win32) · [Italiano](IT-CSharp-Using-Microsoft-Win32) · [Español](ES-CSharp-Using-Microsoft-Win32) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Win32) · [日本語](JA-CSharp-Using-Microsoft-Win32) · [한국어](KO-CSharp-Using-Microsoft-Win32)

# `using Microsoft.Win32;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

Windows レジストリのキー、ハイブ、ビューです。

代表的な型 `RegistryHive`.

## 使用する場面

Windows 用ツールで設定の保存範囲を RegistryHive で表します。

## エンジンでの利用可否

- 明示的なディレクティブ `using Microsoft.Win32;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `Microsoft.Win32.Registry.dll`
- アセンブリが型を別の DLL に転送 `Microsoft.Win32.Registry.dll`, `Microsoft.Win32.SystemEvents.dll`

## 短い例 · .cs

```csharp
using Microsoft.Win32;

System.Console.WriteLine(typeof(RegistryHive).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using Microsoft.Win32;

if (OperatingSystem.IsWindows())
{
    RegistryHive scope = RegistryHive.CurrentUser;
    Console.WriteLine(scope);
}
```

## 関連項目

- [Microsoft Learn · Microsoft.Win32](https://learn.microsoft.com/dotnet/api/microsoft.win32?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.win32?view=net-10.0`
