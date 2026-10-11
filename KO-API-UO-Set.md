[Українська](API-UO-Set) · [Русский](RU-API-UO-Set) · [English](EN-API-UO-Set) · [Deutsch](DE-API-UO-Set) · [Français](FR-API-UO-Set) · [Italiano](IT-API-UO-Set) · [Español](ES-API-UO-Set) · [繁體中文](ZH-TW-API-UO-Set) · [日本語](JA-API-UO-Set) · [한국어](KO-API-UO-Set)

# UO.Set

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.Set(object? arg0, object? arg1);
```

세 가지 레거시 설정 중 하나를 변경합니다.

## 매개변수

- `name` — 대소문자를 구분하지 않는 문자열: "finddistance", "grabdelay" 또는 "equipfordress". 알 수 없는 이름은 자동으로 무시됩니다.
- `value` - int 또는 double/0x-텍스트. 문자열 형식의 경우 TryStr2Int; 잘못된 텍스트는 오류가 아닌 0가 됩니다.
- `valueStr` - int 또는 double/0x-텍스트. 문자열 형식의 경우 TryStr2Int; 잘못된 텍스트는 오류가 아닌 0가 됩니다.

## 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- finddistance가 브리지를 호출합니다.SetFindDistance, Grabdelay가 브리지를 호출합니다.SetGrabDelay, 장비fordress가 상태를 할당합니다.UseEquipForDress. 이는 세 가지 개별 설정입니다. 임의의 속성에 대한 범용 설정자는 없습니다.
- 문자열 값은 먼저 fallback=0를 사용하여 TryStr2Int로 변환됩니다. 따라서 인식된 설정에 오타로 인해 0가 기록될 수 있습니다. Set 자신은 물건을 찾지 않으며, 옷도 갈아입지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 세 가지 레거시 설정 중 하나를 변경합니다.

```csharp
UO.Set("finddistance", 10);
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- finddistance가 브리지를 호출합니다.SetFindDistance, Grabdelay가 브리지를 호출합니다.SetGrabDelay, 장비fordress가 상태를 할당합니다.UseEquipForDress. 이는 세 가지 개별 설정입니다. 임의의 속성에 대한 범용 설정자는 없습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Set("grabdelay", "250");
    return null;
}
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 문자열 값은 먼저 fallback=0를 사용하여 TryStr2Int로 변환됩니다. 따라서 인식된 설정에 오타로 인해 0가 기록될 수 있습니다. Set 자신은 물건을 찾지 않으며, 옷도 갈아입지 않습니다.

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
        UO.Set("equipfordress", 1);
        UO.Print(UO.FindDistance());
        return null;
    }
}
```
