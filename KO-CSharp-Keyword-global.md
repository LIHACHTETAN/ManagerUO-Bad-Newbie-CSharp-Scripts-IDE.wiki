[Українська](CSharp-Keyword-global) · [Русский](RU-CSharp-Keyword-global) · [English](EN-CSharp-Keyword-global) · [Deutsch](DE-CSharp-Keyword-global) · [Français](FR-CSharp-Keyword-global) · [Italiano](IT-CSharp-Keyword-global) · [Español](ES-CSharp-Keyword-global) · [繁體中文](ZH-TW-CSharp-Keyword-global) · [日本語](JA-CSharp-Keyword-global) · [한국어](KO-CSharp-Keyword-global)

# C#: `global`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

global:: 한정자는 루트 네임스페이스에서 검색을 시작합니다. 전역을 사용하면 이름을 모든 프로젝트 파일로 가져옵니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
global::System.Console.WriteLine("Root namespace");
```

결과:

```text
Root namespace
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
global::System.Console / global using Namespace;
```

## 예시 1: 기본 형태

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using System.IO;
using System.Runtime.InteropServices;
using System.Runtime.CompilerServices;

public static class Program
{
    public static async Task Main(string[] args)
    {
        global::System.Console.WriteLine("Root namespace");
    }
}
```

## 예 2: 또 다른 실제 형식

```csharp
global using System;
public static class Program { public static void Main() { Console.WriteLine("Shared import"); } }
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/namespace-alias-qualifier).
