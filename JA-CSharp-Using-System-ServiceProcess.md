[Українська](CSharp-Using-System-ServiceProcess) · [Русский](RU-CSharp-Using-System-ServiceProcess) · [English](EN-CSharp-Using-System-ServiceProcess) · [Deutsch](DE-CSharp-Using-System-ServiceProcess) · [Français](FR-CSharp-Using-System-ServiceProcess) · [Italiano](IT-CSharp-Using-System-ServiceProcess) · [Español](ES-CSharp-Using-System-ServiceProcess) · [繁體中文](ZH-TW-CSharp-Using-System-ServiceProcess) · [日本語](JA-CSharp-Using-System-ServiceProcess) · [한국어](KO-CSharp-Using-System-ServiceProcess)

# `using System.ServiceProcess;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

Windows サービスの情報を取得し、サービスを制御するインターフェイスを公開します。

代表的な型 `ServiceController`.

## 使用する場面

Windows 管理ツールでインストール済みのサービスをシステム名から特定するには `ServiceController` を使います。

## エンジンでの利用可否

- 追加のアセンブリ参照が必要 `using System.ServiceProcess;`
- アセンブリ `System.ServiceProcess.ServiceController.dll`
- アセンブリが型を別の DLL に転送 `System.Security.Permissions.dll`, `System.ServiceProcess.ServiceController.dll`

## 短い例 · .cs

外部アセンブリを使う例には、配布構成に追加の依存関係が必要です。

```csharp
using System.ServiceProcess;

System.Console.WriteLine(typeof(ServiceController).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.ServiceProcess;
using System;

using var service = new ServiceController("ExampleService");
Console.WriteLine(service.ServiceName);
```

## 関連項目

- [Microsoft Learn · System.ServiceProcess](https://learn.microsoft.com/dotnet/api/system.serviceprocess?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
