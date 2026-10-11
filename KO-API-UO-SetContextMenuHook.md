[Українська](API-UO-SetContextMenuHook) · [Русский](RU-API-UO-SetContextMenuHook) · [English](EN-API-UO-SetContextMenuHook) · [Deutsch](DE-API-UO-SetContextMenuHook) · [Français](FR-API-UO-SetContextMenuHook) · [Italiano](IT-API-UO-SetContextMenuHook) · [Español](ES-API-UO-SetContextMenuHook) · [繁體中文](ZH-TW-API-UO-SetContextMenuHook) · [日本語](JA-API-UO-SetContextMenuHook) · [한국어](KO-API-UO-SetContextMenuHook)

# UO.SetContextMenuHook

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.SetContextMenuHook(object? arg0, object? arg1);
```

상황에 맞는 메뉴 항목의 일회성 선택을 등록합니다.

## 매개변수

- `MenuID` — 메뉴 개체의 일련 번호이며 uint로 축소되었습니다. 0는 어떤 serial에도 적합합니다. 이것은 서버 검프 ID가 아닙니다.
- `EntryNumber` — 영점 인덱스; 음수 값은 보류 중인 컨텍스트 후크를 비활성화합니다. 0..GetArrayLength(UO.GetContextMenu())-1.

## 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- Bridge는 데이터를 _manager.SetContextMenuHook로 전달하며, 여기에 _contextMenuSerial/_contextMenuEntry가 저장됩니다. ProcessMenuHooks 핸들러는 일치하는 기존 컨텍스트 메뉴를 기다립니다.
- SelectYokoItem가 성공하면 필드가 0/-1로 지워집니다. 이 설정자는 메뉴를 요청하지 않습니다. RequestContextMenu만 사용하세요. 호출 자체는 서버 작업을 차단하거나 확인하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 상황에 맞는 메뉴 항목의 일회성 선택을 등록합니다.

```csharp
UO.SetContextMenuHook(0, 0);
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- Bridge는 데이터를 _manager.SetContextMenuHook로 전달하며, 여기에 _contextMenuSerial/_contextMenuEntry가 저장됩니다. ProcessMenuHooks 핸들러는 일치하는 기존 컨텍스트 메뉴를 기다립니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("lasttarget");
    UO.SetContextMenuHook(UO.Hex2Int(id), 0);
    UO.RequestContextMenu(id);
    return null;
}
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- SelectYokoItem가 성공하면 필드가 0/-1로 지워집니다. 이 설정자는 메뉴를 요청하지 않습니다. RequestContextMenu만 사용하세요. 호출 자체는 서버 작업을 차단하거나 확인하지 않습니다.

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
        UO.SetContextMenuHook(0, -1);
        UO.Print(UO.GetContextMenu());
        return null;
    }
}
```
