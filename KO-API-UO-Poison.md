[Українська](API-UO-Poison) · [Русский](RU-API-UO-Poison) · [English](EN-API-UO-Poison) · [Deutsch](DE-API-UO-Poison) · [Français](FR-API-UO-Poison) · [Italiano](IT-API-UO-Poison) · [Español](ES-API-UO-Poison) · [繁體中文](ZH-TW-API-UO-Poison) · [日本語](JA-API-UO-Poison) · [한국어](KO-API-UO-Poison)

# UO.Poison

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.Poison();
void UO.Poison(object? arg0);
```

필요한 경우 특정 대상에게 중독 기술을 사용합니다.

## 매개변수

- `target` - 선택 사항 serial/대상 별칭. 인수 없음 - UseSkill("중독")만 가능합니다. 인수 사용 - UseSkillAtTarget("중독", 대상).

## 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- 등록된 레거시 명령어는 독 저항이나 독 상태에 대한 게터가 아닙니다. 가지는 스킬을 소환하고 1/0 버립니다.
- 대상이 있는 형태에서 UseSkillAtTarget는 긍정적인 serial을 확인하고 기술을 요청하기 전에 대상을 준비합니다. 스킬이 수락되지 않으면 대상을 취소합니다. 서버에 의한 대상 중독은 보장되지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 필요한 경우 특정 대상에게 중독 기술을 사용합니다.

```csharp
UO.Poison();
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 등록된 레거시 명령어는 독 저항이나 독 상태에 대한 게터가 아닙니다. 가지는 스킬을 소환하고 1/0 버립니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.Poison("lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 대상이 있는 형태에서 UseSkillAtTarget는 긍정적인 serial을 확인하고 기술을 요청하기 전에 대상을 준비합니다. 스킬이 수락되지 않으면 대상을 취소합니다. 서버에 의한 대상 중독은 보장되지 않습니다.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.Poison(id);
            UO.Print(UO.Waiting());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
