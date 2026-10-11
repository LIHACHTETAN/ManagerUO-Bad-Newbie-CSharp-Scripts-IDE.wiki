[Українська](API-UO-WaitTarget) · [Русский](RU-API-UO-WaitTarget) · [English](EN-API-UO-WaitTarget) · [Deutsch](DE-API-UO-WaitTarget) · [Français](FR-API-UO-WaitTarget) · [Italiano](IT-API-UO-WaitTarget) · [Español](ES-API-UO-WaitTarget) · [繁體中文](ZH-TW-API-UO-WaitTarget) · [日本語](JA-API-UO-WaitTarget) · [한국어](KO-API-UO-WaitTarget)

# UO.WaitTarget

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.WaitTarget(object? arg0);
void UO.WaitTarget(object? arg0, object? arg1);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

serial를 다음 대상 요청 대기열에 넣거나 필터를 사용하여 대상을 선택합니다.

## 매개변수

- `target` — 양수 허용 serial/alias가 직접 설정되고 다른 매개변수는 무시됩니다. 0 또는 -1를 사용하면 검색이 가능합니다. 다른 숫자 파수꾼이 다음 목표를 취소합니다.
- `type` - 선택 사항 graphic/type 또는 유형 마스크; -1 제한 없음. 명명된 유형은 ResolveType/ParseTypeMask로 해결됩니다.
- `color` - 선택 사항 hue: -1 또는 0xFFFF(제한 없음).
- `distance` — 선택적으로 셀 내 최대 거리. 기본값은 GetFindDistance입니다. ResolveCompactDistance를 파싱하면 검색 설정에 따라 특별한 값을 허용합니다.
- `notoriety` - 선택적 숫자/마스크 악명. 비어 있지 않은 마스크는 모바일 후보자를 제한합니다. 그것이 없으면 휴대폰과 world 항목이 고려됩니다.
- `nearest` - 선택 사항 bool, 기본값 true: 거리순으로 정렬한 다음 serial로 정렬합니다.
- `maxZ` — 옵션 최대 절대값(Z-selfZ), 기본값 GetFindVertical.

## 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- 검색 시 self, serial=0, 일반 무시 목록 및 선택된 명명된 type 필터를 제외합니다. 중복이 제거됩니다. 직접 양성 serial은 이러한 필터를 통과하지 않습니다.
- 검색에서는 로드된 개체만 읽습니다. 일치하지 않음/잘못된 센티널 - 메시지 및 CancelNextTarget. 성공적인 선택은 WaitTargetObject을 호출하고 TicksTarget를 업데이트합니다. WaitTarget 자체는 아이템을 사용하지 않고, 대상을 열지 않으며, 서버가 처리할 때까지 기다리지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- serial를 다음 대상 요청 대기열에 넣거나 필터를 사용하여 대상을 선택합니다.

```csharp
UO.WaitTarget("self");
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 검색 시 self, serial=0, 일반 무시 목록 및 선택된 명명된 type 필터를 제외합니다. 중복이 제거됩니다. 직접 양성 serial은 이러한 필터를 통과하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTarget(0, -1, -1, 10, 3, true, 20);
    return null;
}
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 검색에서는 로드된 개체만 읽습니다. 일치하지 않음/잘못된 센티널 - 메시지 및 CancelNextTarget. 성공적인 선택은 WaitTargetObject을 호출하고 TicksTarget를 업데이트합니다. WaitTarget 자체는 아이템을 사용하지 않고, 대상을 열지 않으며, 서버가 처리할 때까지 기다리지 않습니다.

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
        UO.WaitTarget("lasttarget");
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```
