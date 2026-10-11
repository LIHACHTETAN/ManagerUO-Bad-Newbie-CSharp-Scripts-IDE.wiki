[Українська](CSharp-Keyword-async) · [Русский](RU-CSharp-Keyword-async) · [English](EN-CSharp-Keyword-async) · [Deutsch](DE-CSharp-Keyword-async) · [Français](FR-CSharp-Keyword-async) · [Italiano](IT-CSharp-Keyword-async) · [Español](ES-CSharp-Keyword-async) · [繁體中文](ZH-TW-CSharp-Keyword-async) · [日本語](JA-CSharp-Keyword-async) · [한국어](KO-CSharp-Keyword-async)

# C#: `async`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

호출 가능 멤버에서 대기를 활성화합니다. 이 메서드는 Task, Task<T>, ValueTask 또는 비동기 시퀀스를 반환할 수 있습니다. 비동기 자체는 별도의 스레드를 시작하지 않습니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
async System.Threading.Tasks.Task<int> ReadAsync()
{
    await System.Threading.Tasks.Task.Delay(1);
    return 7;
}
System.Console.WriteLine(await ReadAsync());
```

결과:

```text
7
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
async Task MethodAsync() { await ...; }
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
        int result = await Jobs.DoubleAsync(4);
        Console.WriteLine(result);
    }
}
public static class Jobs { public static async Task<int> DoubleAsync(int value) { await Task.Delay(1); return value * 2; } }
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
        Task<int>[] jobs = [Jobs.CountAsync(2), Jobs.CountAsync(3)];
        int[] results = await Task.WhenAll(jobs);
        Console.WriteLine(results.Sum());
    }
}
public static class Jobs { public static async Task<int> CountAsync(int value) { await Task.Yield(); return value; } }
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/async).
