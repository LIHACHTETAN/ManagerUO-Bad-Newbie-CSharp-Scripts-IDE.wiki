[Українська](CSharp-Using-StbTextEditSharp) · [Русский](RU-CSharp-Using-StbTextEditSharp) · [English](EN-CSharp-Using-StbTextEditSharp) · [Deutsch](DE-CSharp-Using-StbTextEditSharp) · [Français](FR-CSharp-Using-StbTextEditSharp) · [Italiano](IT-CSharp-Using-StbTextEditSharp) · [Español](ES-CSharp-Using-StbTextEditSharp) · [繁體中文](ZH-TW-CSharp-Using-StbTextEditSharp) · [日本語](JA-CSharp-Using-StbTextEditSharp) · [한국어](KO-CSharp-Using-StbTextEditSharp)

# `using StbTextEditSharp;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

텍스트 컨트롤의 편집 상태, 커서, 선택 및 실행 취소를 위한 구성 요소를 제공합니다.

대표 형식 `TextEdit`.

## 사용 시점

사용자 지정 입력란에서 커서 이동, 선택, 실행 취소를 텍스트 렌더링과 별도로 관리할 때 `TextEdit`를 사용합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using StbTextEditSharp;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `ClassicUO.Utility.dll`

## 짧은 예제 · .cs

```csharp
using StbTextEditSharp;

System.Console.WriteLine(typeof(TextEdit).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using StbTextEditSharp;
using System;

Console.WriteLine(typeof(TextEdit).Assembly.GetName().Name);
```

## 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
