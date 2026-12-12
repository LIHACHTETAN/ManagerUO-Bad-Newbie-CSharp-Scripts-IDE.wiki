[Українська](CSharp-Using-SDL2) · [Русский](RU-CSharp-Using-SDL2) · [English](EN-CSharp-Using-SDL2) · [Deutsch](DE-CSharp-Using-SDL2) · [Français](FR-CSharp-Using-SDL2) · [Italiano](IT-CSharp-Using-SDL2) · [Español](ES-CSharp-Using-SDL2) · [繁體中文](ZH-TW-CSharp-Using-SDL2) · [日本語](JA-CSharp-Using-SDL2) · [한국어](KO-CSharp-Using-SDL2)

# `using SDL2;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

렌더링과 입력 구성 요소가 사용하는 SDL 2 네이티브 인터페이스를 제공합니다.

대표 형식 `SDL`.

## 사용 시점

그래픽 클라이언트 테스트에서 창과 입력을 처리하는 네이티브 공급자를 식별할 때 SDL 2의 `SDL` 바인딩을 확인합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using SDL2;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `FNA.dll`

## 짧은 예제 · .cs

```csharp
using SDL2;

System.Console.WriteLine(typeof(SDL).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using SDL2;
using System;

Console.WriteLine(typeof(SDL).Assembly.GetName().Name);
```

## 관련 항목

- [FNA](https://fna-xna.github.io/)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
