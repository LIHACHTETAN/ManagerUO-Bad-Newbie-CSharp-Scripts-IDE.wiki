[Українська](API-UO-Alarm) · [Русский](RU-API-UO-Alarm) · [English](EN-API-UO-Alarm) · [Deutsch](DE-API-UO-Alarm) · [Français](FR-API-UO-Alarm) · [Italiano](IT-API-UO-Alarm) · [Español](ES-API-UO-Alarm) · [繁體中文](ZH-TW-API-UO-Alarm) · [日本語](JA-API-UO-Alarm) · [한국어](KO-API-UO-Alarm)

# UO.Alarm

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.Alarm();
```

Alarm라는 단어를 로컬 syslog ClassicUO에 인쇄합니다. 스크립트에서 조건 발생에 대한 참고 사항으로 사용합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

void - 값이 없습니다. 별도의 줄에서 실행합니다. 이는 bool 또는 사용자가 메시지를 보았다는 확인이 아닙니다.

## 동작

- 매개변수가 없는 UO.Alarm() 형식만 등록됩니다. 자신만의 텍스트를 입력하려면 UO.Print(text)을 사용하세요.
- 이 명령은 소리를 재생하거나 아이콘을 깜박이거나 창을 활성화하지 않습니다. 메시지는 로컬로 유지됩니다. 게임 채팅으로 전송되지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 저널 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 매개변수가 없습니다. 시스템 로그에 Alarm라는 단어가 나타납니다.

```csharp
UO.Alarm();
```

### 2. 건강이 낮을 때 경고 - 스크립트 기능

**매개변수와 실행 흐름:**

- Alarm에는 텍스트 옵션이 없습니다. Life는 숫자 HP를 반환합니다. Print에는 이유에 대한 명확한 설명이 추가됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Life() < 30))
    {
        UO.Alarm();
        UO.Print("Health is below 30");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 검색 결과 표시 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 0x0EED - 골드 타입, -1 - 모든 색상, backpack - 백팩. Alarm은 serial가 발견된 경우에만 호출됩니다. 그러한 호출을 지체 없이 루프에 넣지 마십시오.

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            UO.Alarm();
            UO.Print("Gold stack found: " + Convert.ToString(item));
        }
        else
        {
            UO.Print("No gold stack in the loaded backpack");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
