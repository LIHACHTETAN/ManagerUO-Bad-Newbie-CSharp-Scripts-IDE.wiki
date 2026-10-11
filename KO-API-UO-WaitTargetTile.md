[Українська](API-UO-WaitTargetTile) · [Русский](RU-API-UO-WaitTargetTile) · [English](EN-API-UO-WaitTargetTile) · [Deutsch](DE-API-UO-WaitTargetTile) · [Français](FR-API-UO-WaitTargetTile) · [Italiano](IT-API-UO-WaitTargetTile) · [Español](ES-API-UO-WaitTargetTile) · [繁體中文](ZH-TW-API-UO-WaitTargetTile) · [日本語](JA-API-UO-WaitTargetTile) · [한국어](KO-API-UO-WaitTargetTile)

# UO.WaitTargetTile

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.WaitTargetTile(object? arg0);
void UO.WaitTargetTile(object? arg0, object? arg1, object? arg2);
void UO.WaitTargetTile(object? arg0, object? arg1, object? arg2, object? arg3);
```

선택적 타일 그래픽을 사용하여 좌표 대상을 준비합니다.

## 매개변수

- `selector` - 단일 인수 형식에서만: 저장된 지점을 반복하는 "lasttile" 문자열입니다.
- `type` - 그래픽/type 타일, 0..65535, serial 아님. 0은 지정된 그래픽이 없는 좌표 대상을 나타냅니다. 4개의 인수 형식으로 제공됩니다. x/y/z 형식은 0와 같습니다.
- `X` — 현재 지도의 세계 X 좌표 0..65535. 이는 화면 픽셀이나 검프 좌표가 아닙니다.
- `x` — 현재 지도의 세계 X 좌표 0..65535. 이는 화면 픽셀이나 검프 좌표가 아닙니다.
- `Y` — 현재 지도의 세계 Y 좌표 0..65535.
- `y` — 현재 지도의 세계 Y 좌표 0..65535.
- `Z` - 네트워크 대상 사용을 위한 게임 포인트 높이 -128..127. 이것은 바닥이나 장비의 층이 아닙니다.
- `z` - 네트워크 대상 사용을 위한 게임 포인트 높이 -128..127. 이것은 바닥이나 장비의 층이 아닙니다.

## 반환값

void - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false, serial 또는 type로 사용하지 마세요. 메타데이터 object? 호환되는 양식의 경우 실제 결과는 변경되지 않습니다 void.

## 동작

- 팀은 대응만 준비합니다. 아이템, 스킬, 주문 자체를 사용하지 않습니다. 다음 서버 대상은 클라이언트 프레임을 처리할 때 준비된 대상을 받습니다.
- 연속 호출은 공통 클라이언트 대기열을 형성합니다. 객체와 좌표 대상은 한 번에 하나씩 처리됩니다. 로컬 선택 창 ClientRequest*/Info/container는 이를 소비하지 않습니다.
- CancelWaitTarget 대기열을 지웁니다. TerminateAll 전체를 청소합니다. 아직 실행 중인 프로시저를 중지하면 자체 보류 중인 응답도 무효화됩니다. 짧은 절차를 완료해도 일반적으로 준비된 대상이 취소되지 않습니다.
- 응답을 보내도 서버에서의 작업이 보장되지는 않습니다. 응답은 범위, 개체의 접근성, 가시성 및 작업 규칙을 확인합니다. 제어하려면 게임 결과와 로그를 사용하세요.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. graphic 없는 좌표 - 직접 스크립트

**매개변수와 실행 흐름:**

- x=1445, y=1690, z=0; 누락된 type는 0와 같습니다.
- 이것이 세상의 요점이다. 이 명령은 캐릭터를 이동하거나 검프에 아이템을 배치하지 않습니다.

```csharp
UO.CancelWaitTarget();
UO.WaitTargetTile(1445, 1690, 0);
```

### 2. graphic 타일을 명시적으로 지정 - 스크립트 기능

**매개변수와 실행 흐름:**

- type=0x0CCA — 그래픽의 예; 선택한 타일의 실제 type를 사용하세요. x/y/z는 월드 위치입니다.
- 그래픽과 좌표는 원하는 지도 객체를 설명해야 합니다. 서버는 대상의 유효성을 확인합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelWaitTarget();
    UO.WaitTargetTile(0x0CCA, 1445, 1690, 0);
    return null;
}
```

### 3. 마지막 대상의 저장된 지점 반복 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 선택기는 대소문자를 구분하지 않고 마지막 문자열만 허용합니다. 단일 인수 형식의 다른 문자열이나 숫자로 인해 오류가 발생합니다.
- TargetManager 타일의 마지막 필드가 사용됩니다. 첫 번째 선택 전에는 0이 될 수 있습니다. 먼저 게임에서 원하는 지점을 선택합니다. 3개 또는 4개의 인수를 사용하면 명시적으로 설정할 수 있습니다.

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
        UO.WaitTargetTile("lasttile");
        return null;
    }
}
```
