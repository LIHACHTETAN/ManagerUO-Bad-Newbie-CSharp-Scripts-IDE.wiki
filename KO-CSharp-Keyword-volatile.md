[Українська](CSharp-Keyword-volatile) · [Русский](RU-CSharp-Keyword-volatile) · [English](EN-CSharp-Keyword-volatile) · [Deutsch](DE-CSharp-Keyword-volatile) · [Français](FR-CSharp-Keyword-volatile) · [Italiano](IT-CSharp-Keyword-volatile) · [Español](ES-CSharp-Keyword-volatile) · [繁體中文](ZH-TW-CSharp-Keyword-volatile) · [日本語](JA-CSharp-Keyword-volatile) · [한국어](KO-CSharp-Keyword-volatile)

# C#: `volatile`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

스레드 간 필드의 읽기 및 쓰기 가시성 규칙을 정의합니다. counter++ 원자성 같은 복합 연산을 만들지 않습니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(new State().Stopped);
class State { public volatile bool Stopped = false; }
```

결과:

```text
False
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
private volatile bool stopping;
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
        Worker worker = new();
        await Task.Run(() => worker.Stopping = true);
        Console.WriteLine(worker.Stopping);
    }
}
public sealed class Worker { public volatile bool Stopping; }
```

## 예 2: 또 다른 실제 형식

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
        State state = new();
        state.Publish();
        Console.WriteLine(state.IsReady);
    }
}
public sealed class State { private volatile bool ready; public bool IsReady => ready; public void Publish() { ready = true; } }
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/volatile).
