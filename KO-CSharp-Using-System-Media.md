[Українська](CSharp-Using-System-Media) · [Русский](RU-CSharp-Using-System-Media) · [English](EN-CSharp-Using-System-Media) · [Deutsch](DE-CSharp-Using-System-Media) · [Français](FR-CSharp-Using-System-Media) · [Italiano](IT-CSharp-Using-System-Media) · [Español](ES-CSharp-Using-System-Media) · [繁體中文](ZH-TW-CSharp-Using-System-Media) · [日本語](JA-CSharp-Using-System-Media) · [한국어](KO-CSharp-Using-System-Media)

# `using System.Media;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

WAV 소리와 Windows 시스템 소리를 재생합니다.

대표 형식 `SoundPlayer`.

## 사용 시점

애플리케이션이 따로 재생을 시작하는 짧은 Windows WAV 알림 음원은 `SoundPlayer.SoundLocation`에 지정합니다.

## 엔진에서 사용 가능 여부

- 추가 어셈블리 참조 필요 `using System.Media;`
- 어셈블리 `System.Windows.Extensions.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Windows.Extensions.dll`

## 짧은 예제 · .cs

외부 어셈블리 예제를 실행하려면 배포본에 추가 종속성이 필요합니다.

```csharp
using System.Media;

System.Console.WriteLine(typeof(SoundPlayer).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Media;
using System;

using var player = new SoundPlayer("notice.wav");
Console.WriteLine(player.SoundLocation);
```

## 관련 항목

- [Microsoft Learn · System.Media](https://learn.microsoft.com/dotnet/api/system.media?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
