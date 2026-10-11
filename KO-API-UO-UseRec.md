[Українська](API-UO-UseRec) · [Русский](RU-API-UO-UseRec) · [English](EN-API-UO-UseRec) · [Deutsch](DE-API-UO-UseRec) · [Français](FR-API-UO-UseRec) · [Italiano](IT-API-UO-UseRec) · [Español](ES-API-UO-UseRec) · [繁體中文](ZH-TW-API-UO-UseRec) · [日本語](JA-API-UO-UseRec) · [한국어](KO-API-UO-UseRec)

# UO.UseRec

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.UseRec();
```

저장된 레거시 명령 UO을 반복합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- TryDeserializeRecordedLegacyAction는 YOKOREC1 접두사와 입력된 인수를 확인합니다. 항목 없음/잘못된 항목 - 로컬 메시지, 작업 없음. 유효한 항목은 저장된 이름과 인수를 사용하여 ExecuteLegacyManualAlias을 호출합니다.
- replayingLegacyAction 플래그는 재생 자체가 작성되지 않도록 보호하고 오류가 발생하더라도 `finally`가 지워집니다. 반복 후에도 항목이 삭제되지 않습니다. UseRec를 다시 호출할 수 있습니다. 이름/serial은 저장된 유형과 현재 세계에 따라 결정됩니다.
- 일반 클라이언트 호스트에서 이 상태 데이터는 GetPersistentState 관리자에서 가져오며 동일한 월드/프로필의 스크립트/채팅/매크로에 공통되며 하나의 스크립트에 속하지 않습니다. 다른 프로세스 또는 명백히 별도의 InjectionRuntimeState가 다른 상태를 갖습니다. 프로필을 로드/삭제하면 프로필을 대체할 수 있습니다. 저장된 serial는 여전히 로드된 세계와 비교하여 확인됩니다.
- 항목은 int, double, string, recursive Array 및 void 인수 유형을 유지합니다. 다른 개체는 텍스트 ToString로 작성됩니다. 반복해도 라이브 개체/핸들이 복원되지 않습니다.
- RecordedAction는 프로필의 일반적인 상태이고, recordNextLegacyAction/replayingLegacyAction는 이 InjectionApiUO의 비공개 필드입니다. 이 인스턴스만 다음 레거시 호출을 녹음합니다. 다른 스크립트는 공유 쓰기를 지우거나 다시 실행할 수 있지만 해당 인스턴스의 쓰기 대기 플래그를 사용하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 저장된 레거시 명령 UO을 반복합니다.

```csharp
UO.SetRec();
UO.Light(15);
UO.UseRec();
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- TryDeserializeRecordedLegacyAction는 YOKOREC1 접두사와 입력된 인수를 확인합니다. 항목 없음/잘못된 항목 - 로컬 메시지, 작업 없음. 유효한 항목은 저장된 이름과 인수를 사용하여 ExecuteLegacyManualAlias을 호출합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetRec();
    UO.Sound(0x0040);
    UO.Wait(250);
    UO.UseRec();
    return null;
}
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- replayingLegacyAction 플래그는 재생 자체가 작성되지 않도록 보호하고 오류가 발생하더라도 `finally`가 지워집니다. 반복 후에도 항목이 삭제되지 않습니다. UseRec를 다시 호출할 수 있습니다. 이름/serial은 저장된 유형과 현재 세계에 따라 결정됩니다.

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
        UO.SetRec();
        UO.Light(15);
        UO.UseRec();
        UO.Wait(250);
        UO.UseRec();
        return null;
    }
}
```
