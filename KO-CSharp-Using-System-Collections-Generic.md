[Українська](CSharp-Using-System-Collections-Generic) · [Русский](RU-CSharp-Using-System-Collections-Generic) · [English](EN-CSharp-Using-System-Collections-Generic) · [Deutsch](DE-CSharp-Using-System-Collections-Generic) · [Français](FR-CSharp-Using-System-Collections-Generic) · [Italiano](IT-CSharp-Using-System-Collections-Generic) · [Español](ES-CSharp-Using-System-Collections-Generic) · [繁體中文](ZH-TW-CSharp-Using-System-Collections-Generic) · [日本語](JA-CSharp-Using-System-Collections-Generic) · [한국어](KO-CSharp-Using-System-Collections-Generic)

# `using System.Collections.Generic;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

형식화된 목록, 사전, 집합, 큐를 제공합니다.

대표 형식 `Dictionary<TKey,TValue>`.

## 사용 시점

아이템 ID에 이름을 연결하고 누락된 키는 TryGetValue로 처리합니다.

## 엔진에서 사용 가능 여부

- .csx에서 자동으로 가져옴 `using System.Collections.Generic;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Collections.dll`, `System.Private.CoreLib.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Collections.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

## 짧은 예제 · .cs

```csharp
using System.Collections.Generic;

System.Console.WriteLine(typeof(Dictionary<string,int>).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Collections.Generic;

var names = new Dictionary<int, string> { [1] = "Iron" };
if (names.TryGetValue(1, out var name)) Console.WriteLine(name);
```

## 관련 항목

- [Microsoft Learn · System.Collections.Generic](https://learn.microsoft.com/dotnet/api/system.collections.generic?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic?view=net-10.0`
