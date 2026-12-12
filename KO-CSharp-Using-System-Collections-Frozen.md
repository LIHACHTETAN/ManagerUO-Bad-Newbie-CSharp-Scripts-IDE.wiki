[Українська](CSharp-Using-System-Collections-Frozen) · [Русский](RU-CSharp-Using-System-Collections-Frozen) · [English](EN-CSharp-Using-System-Collections-Frozen) · [Deutsch](DE-CSharp-Using-System-Collections-Frozen) · [Français](FR-CSharp-Using-System-Collections-Frozen) · [Italiano](IT-CSharp-Using-System-Collections-Frozen) · [Español](ES-CSharp-Using-System-Collections-Frozen) · [繁體中文](ZH-TW-CSharp-Using-System-Collections-Frozen) · [日本語](JA-CSharp-Using-System-Collections-Frozen) · [한국어](KO-CSharp-Using-System-Collections-Frozen)

# `using System.Collections.Frozen;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

생성 후 빠른 조회를 위해 최적화된 읽기 전용 컬렉션입니다.

대표 형식 `FrozenDictionary<TKey,TValue>`.

## 사용 시점

자주 조회하는 고정 카탈로그를 한 번 만들어 재사용합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Collections.Frozen;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Collections.Immutable.dll`

## 짧은 예제 · .cs

```csharp
using System.Collections.Frozen;

System.Console.WriteLine(typeof(FrozenDictionary<string,int>).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Collections.Frozen;
using System.Collections.Generic;

var items = new Dictionary<int, string> { [42] = "iron" }.ToFrozenDictionary();
Console.WriteLine(items[42]);
```

## 관련 항목

- [Microsoft Learn · System.Collections.Frozen](https://learn.microsoft.com/dotnet/api/system.collections.frozen?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.frozen?view=net-10.0`
