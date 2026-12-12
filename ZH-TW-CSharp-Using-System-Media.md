[Українська](CSharp-Using-System-Media) · [Русский](RU-CSharp-Using-System-Media) · [English](EN-CSharp-Using-System-Media) · [Deutsch](DE-CSharp-Using-System-Media) · [Français](FR-CSharp-Using-System-Media) · [Italiano](IT-CSharp-Using-System-Media) · [Español](ES-CSharp-Using-System-Media) · [繁體中文](ZH-TW-CSharp-Using-System-Media) · [日本語](JA-CSharp-Using-System-Media) · [한국어](KO-CSharp-Using-System-Media)

# `using System.Media;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

播放 WAV 音訊與 Windows 系統音效。

代表型別 `SoundPlayer`.

## 何時使用

若應用程式要在適當時機另外播放簡短的 Windows WAV 通知音，可先設定 `SoundPlayer.SoundLocation`。

## 引擎中的可用性

- 需要額外的組件參考 `using System.Media;`
- 組件 `System.Windows.Extensions.dll`
- 組件將型別轉送到另一個 DLL `System.Windows.Extensions.dll`

## 簡短範例 · .cs

發行套件中的外部組件範例需要額外的相依性。

```csharp
using System.Media;

System.Console.WriteLine(typeof(SoundPlayer).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Media;
using System;

using var player = new SoundPlayer("notice.wav");
Console.WriteLine(player.SoundLocation);
```

## 相關主題

- [Microsoft Learn · System.Media](https://learn.microsoft.com/dotnet/api/system.media?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
