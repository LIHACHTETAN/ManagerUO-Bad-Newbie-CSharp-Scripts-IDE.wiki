[Українська](CSharp-Using-System-Drawing) · [Русский](RU-CSharp-Using-System-Drawing) · [English](EN-CSharp-Using-System-Drawing) · [Deutsch](DE-CSharp-Using-System-Drawing) · [Français](FR-CSharp-Using-System-Drawing) · [Italiano](IT-CSharp-Using-System-Drawing) · [Español](ES-CSharp-Using-System-Drawing) · [繁體中文](ZH-TW-CSharp-Using-System-Drawing) · [日本語](JA-CSharp-Using-System-Drawing) · [한국어](KO-CSharp-Using-System-Drawing)

# `using System.Drawing;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

2D 도형과 색을 다룹니다. 예제는 이식 가능한 기본 형식을 사용합니다.

대표 형식 `Rectangle`.

## 사용 시점

그리거나 입력을 전달하기 전에 점이 UI 사각형 안에 들어가는지 확인합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Drawing;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.ComponentModel.TypeConverter.dll`, `System.Drawing.Primitives.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.ComponentModel.TypeConverter.dll`, `System.Drawing.Common.dll`, `System.Drawing.Primitives.dll`

## 짧은 예제 · .cs

```csharp
using System.Drawing;

System.Console.WriteLine(typeof(Rectangle).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Drawing;

var journal = new Rectangle(10, 20, 180, 60);
Console.WriteLine(journal.Contains(new Point(30, 35)));
```

## 관련 항목

- [Microsoft Learn · System.Drawing](https://learn.microsoft.com/dotnet/api/system.drawing?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing?view=net-10.0`
