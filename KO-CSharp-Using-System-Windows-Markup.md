[Українська](CSharp-Using-System-Windows-Markup) · [Русский](RU-CSharp-Using-System-Windows-Markup) · [English](EN-CSharp-Using-System-Windows-Markup) · [Deutsch](DE-CSharp-Using-System-Windows-Markup) · [Français](FR-CSharp-Using-System-Windows-Markup) · [Italiano](IT-CSharp-Using-System-Windows-Markup) · [Español](ES-CSharp-Using-System-Windows-Markup) · [繁體中文](ZH-TW-CSharp-Using-System-Windows-Markup) · [日本語](JA-CSharp-Using-System-Windows-Markup) · [한국어](KO-CSharp-Using-System-Windows-Markup)

# `using System.Windows.Markup;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

XAML 도구가 값 직렬화에 사용하는 메타데이터를 담습니다.

대표 형식 `ValueSerializerAttribute`.

## 사용 시점

XAML 도구에서 값을 텍스트로 변환하는 형식별 방식을 찾으려면 `ValueSerializerAttribute`를 확인합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Windows.Markup;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.ObjectModel.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.ObjectModel.dll`

## 짧은 예제 · .cs

```csharp
using System.Windows.Markup;

System.Console.WriteLine(typeof(ValueSerializerAttribute).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Windows.Markup;
using System;

Console.WriteLine(typeof(ValueSerializerAttribute).Name);
```

## 관련 항목

- [Microsoft Learn · System.Windows.Markup](https://learn.microsoft.com/dotnet/api/system.windows.markup?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
