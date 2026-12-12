[Українська](CSharp-Using-SDL3) · [Русский](RU-CSharp-Using-SDL3) · [English](EN-CSharp-Using-SDL3) · [Deutsch](DE-CSharp-Using-SDL3) · [Français](FR-CSharp-Using-SDL3) · [Italiano](IT-CSharp-Using-SDL3) · [Español](ES-CSharp-Using-SDL3) · [繁體中文](ZH-TW-CSharp-Using-SDL3) · [日本語](JA-CSharp-Using-SDL3) · [한국어](KO-CSharp-Using-SDL3)

# `using SDL3;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

지원되는 그래픽 및 입력 구성 요소를 위한 SDL 3 네이티브 인터페이스를 제공합니다.

대표 형식 `SDL`.

## 사용 시점

클라이언트의 SDL 3 공급자 설정과 네이티브 라이브러리 호환성을 검증할 때 `SDL` 바인딩을 확인합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using SDL3;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `FNA.dll`

## 짧은 예제 · .cs

```csharp
using SDL3;

System.Console.WriteLine(typeof(SDL).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using SDL3;
using System;

Console.WriteLine(typeof(SDL).Assembly.GetName().Name);
```

## 관련 항목

- [FNA](https://fna-xna.github.io/)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
