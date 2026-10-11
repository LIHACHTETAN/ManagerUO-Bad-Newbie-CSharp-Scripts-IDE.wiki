[Українська](API-UO-GetCharsListForShard) · [Русский](RU-API-UO-GetCharsListForShard) · [English](EN-API-UO-GetCharsListForShard) · [Deutsch](DE-API-UO-GetCharsListForShard) · [Français](FR-API-UO-GetCharsListForShard) · [Italiano](IT-API-UO-GetCharsListForShard) · [Español](ES-API-UO-GetCharsListForShard) · [繁體中文](ZH-TW-API-UO-GetCharsListForShard) · [日本語](JA-API-UO-GetCharsListForShard) · [한국어](KO-API-UO-GetCharsListForShard)

# UO.GetCharsListForShard

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GetCharsListForShard();
```

클라이언트에 알려진 현재 샤드의 캐릭터 이름을 반환합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

문자열 배열. 알려진 이름이 없으며 현재 문자는 빈 배열입니다.

## 동작

- 관리자 세션은 SessionControl.Characters를 읽습니다. 독립 실행형에서는 LastCharacterManager가 계정/서버에 먼저 사용됩니다. 목록이 비어 있으면 LoginScene.문자가 없는 이름을 읽으세요. 그러면 현재 Player.Name가 유일한 요소로 사용됩니다.
- 이는 지역적으로 유명한 이름입니다. 이 명령은 서버에서 전체 목록을 요청하지 않으며 캐시의 최신성을 보장하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 이름 인쇄 - 직접 스크립트

**매개변수와 실행 흐름:**

- 루프는 알려진 이름의 실제 배열에서 작동합니다.

```csharp
var names = UO.GetCharsListForShard();
for (int i = (int)(0); i <= ArrayLength(names)-1; i += (int)(1))
{
    UO.Print(names[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. 알려진 이름 - 스크립트 기능

**매개변수와 실행 흐름:**

- 인덱스 0는 비어 있지 않은 배열에만 사용됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var names = UO.GetCharsListForShard();
    if (Truth(ArrayLength(names) > 0))
    {
        UO.Print(names[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 이름 수 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 목록 크기는 서버의 계정 슬롯 수를 나타내지 않습니다.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var names = UO.GetCharsListForShard();
        UO.Print(Convert.ToString(ArrayLength(names)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
