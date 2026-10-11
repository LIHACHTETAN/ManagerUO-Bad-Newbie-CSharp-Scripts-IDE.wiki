[Українська](API-UO-TargetByResource) · [Русский](RU-API-UO-TargetByResource) · [English](EN-API-UO-TargetByResource) · [Deutsch](DE-API-UO-TargetByResource) · [Français](FR-API-UO-TargetByResource) · [Italiano](IT-API-UO-TargetByResource) · [Español](ES-API-UO-TargetByResource) · [繁體中文](ZH-TW-API-UO-TargetByResource) · [日本語](JA-API-UO-TargetByResource) · [한국어](KO-API-UO-TargetByResource)

# UO.TargetByResource

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.TargetByResource(object? arg0, object? arg1);
```

graphic에서 아이템을 검색하여, 주어진 대상을 준비하고, 찾은 아이템을 사용합니다.

## 매개변수

- `ObjID` — 직렬/ID 개체: int, 숫자/16진수 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.
- `Resource` — 검색할 그래픽/type 항목, ResolveType 허용; 이는 Pascal API의 리소스 필드 번호가 아닙니다.

## 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- 이 구현에서는 FindType(ResolveType(Resource), -1, 0, -1, true)가 항목을 검색합니다. 발견된 경우 != 0, 첫 번째 브리지.WaitTargetObject(ObjID), 다음 브리지.UseObject(발견).
- 아무것도 발견되지 않았습니다. 아무것도 설치되거나 사용되지 않았습니다. 이 명령은 별도의 리소스 대상 패킷을 보내지 않습니다. 범위=0는 인벤토리 콘텐츠/장비를 포함하여 RootContainer=Player.Serial이 있는 항목을 선택합니다. recursive=true는 브리지로 전달되지만 이scope0 분기 자체는 RootContainer을 사용합니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- graphic에서 아이템을 검색하여, 주어진 대상을 준비하고, 찾은 아이템을 사용합니다.

```csharp
UO.TargetByResource("self", "0x0E21");
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이 구현에서는 FindType(ResolveType(Resource), -1, 0, -1, true)가 항목을 검색합니다. 발견된 경우 != 0, 첫 번째 브리지.WaitTargetObject(ObjID), 다음 브리지.UseObject(발견).

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.TargetByResource("lasttarget", "0x0E21");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 아무것도 발견되지 않았습니다. 아무것도 설치되거나 사용되지 않았습니다. 이 명령은 별도의 리소스 대상 패킷을 보내지 않습니다. 범위=0는 인벤토리 콘텐츠/장비를 포함하여 RootContainer=Player.Serial이 있는 항목을 선택합니다. recursive=true는 브리지로 전달되지만 이scope0 분기 자체는 RootContainer을 사용합니다.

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
        UO.TargetByResource("self", "0x0E21");
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```
