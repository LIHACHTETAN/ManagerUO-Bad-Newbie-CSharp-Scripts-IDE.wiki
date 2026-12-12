[Українська](CSharp-Using-System-Drawing-Design) · [Русский](RU-CSharp-Using-System-Drawing-Design) · [English](EN-CSharp-Using-System-Drawing-Design) · [Deutsch](DE-CSharp-Using-System-Drawing-Design) · [Français](FR-CSharp-Using-System-Drawing-Design) · [Italiano](IT-CSharp-Using-System-Drawing-Design) · [Español](ES-CSharp-Using-System-Drawing-Design) · [繁體中文](ZH-TW-CSharp-Using-System-Drawing-Design) · [日本語](JA-CSharp-Using-System-Drawing-Design) · [한국어](KO-CSharp-Using-System-Drawing-Design)

# `using System.Drawing.Design;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

디자인 타임 그래픽 편집기와 도구 범주 형식입니다.

대표 형식 `CategoryNameCollection`.

## 사용 시점

Windows 디자인 호스트를 유지할 때 그래픽 범주 형식을 참조합니다.

## 엔진에서 사용 가능 여부

- 추가 어셈블리 참조 필요 `using System.Drawing.Design;`
- 어셈블리 `System.Drawing.Common.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Drawing.Common.dll`

## 짧은 예제 · .cs

외부 어셈블리 예제를 실행하려면 배포본에 추가 종속성이 필요합니다.

```csharp
using System.Drawing.Design;

System.Console.WriteLine(typeof(CategoryNameCollection).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Drawing.Design;

Console.WriteLine(typeof(CategoryNameCollection).Assembly.GetName().Name);
```

## 관련 항목

- [Microsoft Learn · System.Drawing.Design](https://learn.microsoft.com/dotnet/api/system.drawing.design?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.design?view=dotnet-plat-ext-10.0`
