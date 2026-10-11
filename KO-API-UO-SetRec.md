[Українська](API-UO-SetRec) · [Русский](RU-API-UO-SetRec) · [English](EN-API-UO-SetRec) · [Deutsch](DE-API-UO-SetRec) · [Français](FR-API-UO-SetRec) · [Italiano](IT-API-UO-SetRec) · [Español](ES-API-UO-SetRec) · [繁體中文](ZH-TW-API-UO-SetRec) · [日本語](JA-API-UO-SetRec) · [한국어](KO-API-UO-SetRec)

# UO.SetRec

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.SetRec();
```

다음 레거시 명령 UO의 기록을 준비합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- ExecuteLegacyManualAlias 상태를 지웁니다. RecordedAction 및 recordNextLegacyAction=true로 설정합니다. SetRec/UseRec를 제외하고 동일한 레거시 디스패처에 대한 다음 호출에서는 명령을 실행하기 전에 이름과 인수를 직렬화한 다음 플래그를 지웁니다.
- 이것은 모든 마우스 동작, UO getter 또는 서버 이벤트를 기록하지 않습니다. 지원되는 레거시 디스패처에서 하나의 명령만 반복합니다. 이전 저장은 즉시 삭제됩니다.
- 일반 클라이언트 호스트에서 이 상태 데이터는 GetPersistentState 관리자에서 가져오며 동일한 월드/프로필의 스크립트/채팅/매크로에 공통되며 하나의 스크립트에 속하지 않습니다. 다른 프로세스 또는 명백히 별도의 InjectionRuntimeState가 다른 상태를 갖습니다. 프로필을 로드/삭제하면 프로필을 대체할 수 있습니다. 저장된 serial는 여전히 로드된 세계와 비교하여 확인됩니다.
- 항목은 int, double, string, recursive Array 및 void 인수 유형을 유지합니다. 다른 개체는 텍스트 ToString로 작성됩니다. 반복해도 라이브 개체/핸들이 복원되지 않습니다.
- RecordedAction는 프로필의 일반적인 상태이고, recordNextLegacyAction/replayingLegacyAction는 이 InjectionApiUO의 비공개 필드입니다. 이 인스턴스만 다음 레거시 호출을 녹음합니다. 다른 스크립트는 공유 쓰기를 지우거나 다시 실행할 수 있지만 해당 인스턴스의 쓰기 대기 플래그를 사용하지 않습니다.
- 엄격하게 인수 없이 SetRec()만 등록됩니다. RecordedAction은 즉시 지워지므로, 해당 인스턴스가 후속 레거시 작업을 작성하기 전에 stay()는 0를 반환합니다. 쓰기 대기를 활성화한다고 해서 저장된 작업이 생성되는 것은 아닙니다. stay()는 읽기만 하고 대기 플래그를 소비하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 다음 레거시 명령 UO의 기록을 준비합니다.

```csharp
UO.SetRec();
UO.Light(15);
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteLegacyManualAlias 상태를 지웁니다. RecordedAction 및 recordNextLegacyAction=true로 설정합니다. SetRec/UseRec를 제외하고 동일한 레거시 디스패처에 대한 다음 호출에서는 명령을 실행하기 전에 이름과 인수를 직렬화한 다음 플래그를 지웁니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetRec();
    UO.Sound(0x0040);
    UO.UseRec();
    return null;
}
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이것은 모든 마우스 동작, UO getter 또는 서버 이벤트를 기록하지 않습니다. 지원되는 레거시 디스패처에서 하나의 명령만 반복합니다. 이전 저장은 즉시 삭제됩니다.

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
        UO.TextPrint("This is not a legacy recording route");
        UO.Light(15);
        UO.UseRec();
        return null;
    }
}
```
