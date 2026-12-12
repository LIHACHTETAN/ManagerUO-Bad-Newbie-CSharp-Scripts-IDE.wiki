[Українська](CSharp-Using-System-Drawing-Drawing2D) · [Русский](RU-CSharp-Using-System-Drawing-Drawing2D) · [English](EN-CSharp-Using-System-Drawing-Drawing2D) · [Deutsch](DE-CSharp-Using-System-Drawing-Drawing2D) · [Français](FR-CSharp-Using-System-Drawing-Drawing2D) · [Italiano](IT-CSharp-Using-System-Drawing-Drawing2D) · [Español](ES-CSharp-Using-System-Drawing-Drawing2D) · [繁體中文](ZH-TW-CSharp-Using-System-Drawing-Drawing2D) · [日本語](JA-CSharp-Using-System-Drawing-Drawing2D) · [한국어](KO-CSharp-Using-System-Drawing-Drawing2D)

# `using System.Drawing.Drawing2D;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

Windows GDI+용 그리기 경로, 변환 및 2D 렌더링 옵션입니다.

대표 형식 `SmoothingMode`.

## 사용 시점

System.Drawing.Common으로 벡터 도형을 그리기 전에 계단 현상 완화 방식을 지정합니다.

## 엔진에서 사용 가능 여부

- 추가 어셈블리 참조 필요 `using System.Drawing.Drawing2D;`
- 어셈블리 `System.Drawing.Common.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Drawing.Common.dll`

## 짧은 예제 · .cs

외부 어셈블리 예제를 실행하려면 배포본에 추가 종속성이 필요합니다.

```csharp
using System.Drawing.Drawing2D;

System.Console.WriteLine(typeof(SmoothingMode).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Drawing.Drawing2D;

SmoothingMode smoothing = SmoothingMode.AntiAlias;
Console.WriteLine(smoothing);
```

## 관련 항목

- [Microsoft Learn · System.Drawing.Drawing2D](https://learn.microsoft.com/dotnet/api/system.drawing.drawing2d?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.drawing2d?view=dotnet-plat-ext-10.0`
