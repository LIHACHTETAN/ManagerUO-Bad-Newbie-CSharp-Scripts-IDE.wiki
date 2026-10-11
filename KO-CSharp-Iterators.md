[Українська](CSharp-Iterators) · [Русский](RU-CSharp-Iterators) · [English](EN-CSharp-Iterators) · [Deutsch](DE-CSharp-Iterators) · [Français](FR-CSharp-Iterators) · [Italiano](IT-CSharp-Iterators) · [Español](ES-CSharp-Iterators) · [繁體中文](ZH-TW-CSharp-Iterators) · [日本語](JA-CSharp-Iterators) · [한국어](KO-CSharp-Iterators)

# 반복자, 항복 및 비동기 시퀀스

[설명서 C#](KO-CSharp-Language-Manual) · [예시 UO](KO-Runtime-API-Alphabetical-Index)

`yield return` 메서드는 요소가 열거된 대로 제공되고, `yield break`는 시퀀스를 완성합니다. 해당 본문은 일반적으로 시퀀스를 생성할 때가 아니라 열거할 때 작동하기 시작합니다. `IAsyncEnumerable<T>`는 `await foreach`를 통한 요소의 비동기 수신을 지원합니다.




<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Collections.Generic.IEnumerable<int> Numbers()
{
    yield return 1;
    yield return 2;
}
foreach (int value in Numbers()) System.Console.WriteLine(value);
```

결과:

```text
1
2
```

<!-- SIMPLE-CSharp-END -->

```csharp
IEnumerable<int> Range(int count)
{
    for (int i = 0; i < count; i++) yield return i;
}
foreach (int value in Range(3))
{
    UO.Print(value.ToString());
}
```

```csharp
async IAsyncEnumerable<int> Ticks()
{
    for (int i = 0; i < 3; i++)
    {
        await WaitAsync(10);
        yield return i;
    }
}
await foreach (int tick in Ticks())
{
    UO.Print($"Tick={tick}");
}
```

나중에 재생 가능한 API에 액세스할 활성 스크립트 외부의 시퀀스를 반환하지 마세요. 열거할 때 소스 데이터가 이미 변경되었을 수 있습니다. `ToArray`가 사진을 캡처합니다.

공식 문서: [반복자, 산출량 및 비동기 시퀀스 - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/iterators).

