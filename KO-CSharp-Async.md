[Українська](CSharp-Async) · [Русский](RU-CSharp-Async) · [English](EN-CSharp-Async) · [Deutsch](DE-CSharp-Async) · [Français](FR-CSharp-Async) · [Italiano](IT-CSharp-Async) · [Español](ES-CSharp-Async) · [繁體中文](ZH-TW-CSharp-Async) · [日本語](JA-CSharp-Async) · [한국어](KO-CSharp-Async)

# 비동기, 대기, 작업 및 ValueTask

[설명서 C#](KO-CSharp-Language-Manual) · [예시 UO](KO-Runtime-API-Alphabetical-Index)

`async`는 메소드 내에서 `await`을 허용합니다. `await`는 작업이 완료될 때까지 기다렸다가 반드시 새 스레드를 생성하지 않고도 실행을 계속합니다. `Task`는 작업 완료를 나타내고, `Task<T>`는 완료 및 결과를 나타냅니다. 비동기 메서드는 첫 번째 보류 대기가 발생할 때까지 동기 부분을 실행합니다.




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

```csharp
async Task<int> CalculateAsync(int value)
{
    await WaitAsync(10);
    return value * 2;
}
int result = await CalculateAsync(21);
UO.Print(result.ToString());
```

```csharp
Task<int> FirstAsync() => Task.FromResult(2);
Task<int> SecondAsync() => Task.FromResult(3);
int[] results = await Task.WhenAll(FirstAsync(), SecondAsync());
UO.Print(results.Sum().ToString());
```

`Task.WhenAll`는 모든 작업을 기다리고, `WhenAny`는 첫 번째 완료된 작업을 기다립니다. `WhenAny` 아래의 다른 작업은 자동으로 취소되지 않습니다. `ValueTask`는 특수 API에 유용하며 재대기 제한이 있습니다. 비동기 체인에서는 `.Wait()` 및 `.Result`를 피하세요. `await`에서 기대됩니다.

공식 문서: [비동기, 대기, 작업 및 ValueTask - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/).

