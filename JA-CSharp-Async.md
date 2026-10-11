[Українська](CSharp-Async) · [Русский](RU-CSharp-Async) · [English](EN-CSharp-Async) · [Deutsch](DE-CSharp-Async) · [Français](FR-CSharp-Async) · [Italiano](IT-CSharp-Async) · [Español](ES-CSharp-Async) · [繁體中文](ZH-TW-CSharp-Async) · [日本語](JA-CSharp-Async) · [한국어](KO-CSharp-Async)

# 非同期、待機、タスク、ValueTask

[マニュアルC#](JA-CSharp-Language-Manual) · [例題UO](JA-Runtime-API-Alphabetical-Index)

`async` はメソッド内で `await` を許可します。 `await` は操作が完了するのを待ち、必ずしも新しいスレッドを作成せずに実行を継続します。 `Task` は操作の完了を表し、`Task<T>` は完了と結果を表します。非同期メソッドは、最初の保留中の待機が完了するまで同期部分を実行します。




<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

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

結果:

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

`Task.WhenAll` はすべてのタスクを待機し、`WhenAny` は最初に完了したタスクを待機します。 `WhenAny` にある他のタスクは自動的にキャンセルされません。 `ValueTask`はスペシャルAPIで有用であり、再待機に制限があります。非同期チェーンでは `.Wait()` と `.Result` を避けてください。 `await` に期待してください。

公式ドキュメント: [async、await、Task および ValueTask - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/)。

