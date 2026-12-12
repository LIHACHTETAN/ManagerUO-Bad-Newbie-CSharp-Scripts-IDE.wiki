[Українська](CSharp-Using-ClassicUO-CSharp) · [Русский](RU-CSharp-Using-ClassicUO-CSharp) · [English](EN-CSharp-Using-ClassicUO-CSharp) · [Deutsch](DE-CSharp-Using-ClassicUO-CSharp) · [Français](FR-CSharp-Using-ClassicUO-CSharp) · [Italiano](IT-CSharp-Using-ClassicUO-CSharp) · [Español](ES-CSharp-Using-ClassicUO-CSharp) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-CSharp) · [日本語](JA-CSharp-Using-ClassicUO-CSharp) · [한국어](KO-CSharp-Using-ClassicUO-CSharp)

# `using ClassicUO.CSharp;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

스크립트 컨텍스트, UO 인터페이스, 실행 형식을 제공합니다.

대표 형식 `CSharpScriptContext`.

## 사용 시점

실행 중인 게임 스크립트의 컨텍스트로 출력에 접근합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using ClassicUO.CSharp;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `ClassicUO.CSharp.dll`

## 짧은 예제 · .cs

```csharp
using ClassicUO.CSharp;

System.Console.WriteLine(typeof(CSharpScriptContext).Name);
```

## 실용 예제 · .csx

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using ClassicUO.CSharp;

var context = CSharpScriptContext.Current;
context.UO.Print("Started");
```

## 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- [C# Scripts IDE](KO-CSharp-IDE)
