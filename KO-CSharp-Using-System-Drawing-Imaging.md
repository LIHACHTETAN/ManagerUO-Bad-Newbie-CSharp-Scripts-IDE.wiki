[Українська](CSharp-Using-System-Drawing-Imaging) · [Русский](RU-CSharp-Using-System-Drawing-Imaging) · [English](EN-CSharp-Using-System-Drawing-Imaging) · [Deutsch](DE-CSharp-Using-System-Drawing-Imaging) · [Français](FR-CSharp-Using-System-Drawing-Imaging) · [Italiano](IT-CSharp-Using-System-Drawing-Imaging) · [Español](ES-CSharp-Using-System-Drawing-Imaging) · [繁體中文](ZH-TW-CSharp-Using-System-Drawing-Imaging) · [日本語](JA-CSharp-Using-System-Drawing-Imaging) · [한국어](KO-CSharp-Using-System-Drawing-Imaging)

# `using System.Drawing.Imaging;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

비트맵 픽셀 배치, 이미지 코덱 및 이미지 변환 형식입니다.

대표 형식 `PixelFormat`.

## 사용 시점

알파, 빨강, 초록, 파랑 채널이 각각 필요한 이미지 처리에서 픽셀 형식을 지정합니다.

## 엔진에서 사용 가능 여부

- 추가 어셈블리 참조 필요 `using System.Drawing.Imaging;`
- 어셈블리 `System.Drawing.Common.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Drawing.Common.dll`

## 짧은 예제 · .cs

외부 어셈블리 예제를 실행하려면 배포본에 추가 종속성이 필요합니다.

```csharp
using System.Drawing.Imaging;

System.Console.WriteLine(typeof(PixelFormat).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Drawing.Imaging;

PixelFormat format = PixelFormat.Format32bppArgb;
Console.WriteLine(format);
```

## 관련 항목

- [Microsoft Learn · System.Drawing.Imaging](https://learn.microsoft.com/dotnet/api/system.drawing.imaging?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.imaging?view=dotnet-plat-ext-10.0`
