[Українська](CSharp-Using-Microsoft-Xna-Framework) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework) · [English](EN-CSharp-Using-Microsoft-Xna-Framework) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework)

# `using Microsoft.Xna.Framework;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

FNA의 XNA 호환 기하, 색상, 수학 형식입니다.

대표 형식 `Vector2`.

## 사용 시점

지도나 화면 배치에서 Vector2로 두 점 사이의 거리를 구합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using Microsoft.Xna.Framework;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `FNA.dll`

## 짧은 예제 · .cs

```csharp
using Microsoft.Xna.Framework;

System.Console.WriteLine(typeof(Vector2).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using Microsoft.Xna.Framework;

Console.WriteLine(Vector2.Distance(new Vector2(0, 0), new Vector2(3, 4)));
```

## 관련 항목

- [FNA](https://fna-xna.github.io/)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`
