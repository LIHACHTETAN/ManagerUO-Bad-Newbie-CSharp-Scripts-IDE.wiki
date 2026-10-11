[Українська](API-UO-WaitMenu) · [Русский](RU-API-UO-WaitMenu) · [English](EN-API-UO-WaitMenu) · [Deutsch](DE-API-UO-WaitMenu) · [Français](FR-API-UO-WaitMenu) · [Italiano](IT-API-UO-WaitMenu) · [Español](ES-API-UO-WaitMenu) · [繁體中文](ZH-TW-API-UO-WaitMenu) · [日本語](JA-API-UO-WaitMenu) · [한국어](KO-API-UO-WaitMenu)

# UO.WaitMenu

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.WaitMenu(object? arg0, object? arg1);
void UO.WaitMenu(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitMenu(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

일회성 메뉴 후크를 최대 3개까지 등록합니다.

## 매개변수

- `prompt` — 서버 메뉴 제목 템플릿 문자열. 쌍은 헤더, 요소 순서대로 전달됩니다.
- `MenuCaption` — 서버 메뉴 제목 템플릿 문자열. 쌍은 헤더, 요소 순서대로 전달됩니다.
- `prompt1` — 서버 메뉴 제목 템플릿 문자열. 쌍은 헤더, 요소 순서대로 전달됩니다.
- `prompt2` — 서버 메뉴 제목 템플릿 문자열. 쌍은 헤더, 요소 순서대로 전달됩니다.
- `prompt3` — 서버 메뉴 제목 템플릿 문자열. 쌍은 헤더, 요소 순서대로 전달됩니다.
- `choice` — 해당 헤더의 요소를 선택하는 라인입니다. ID 일반 검프 버튼이 아닙니다.
- `ElementCaption` — 해당 헤더의 요소를 선택하는 라인입니다. ID 일반 검프 버튼이 아닙니다.
- `choice1` — 해당 헤더의 요소를 선택하는 라인입니다. ID 일반 검프 버튼이 아닙니다.
- `choice2` — 해당 헤더의 요소를 선택하는 라인입니다. ID 일반 검프 버튼이 아닙니다.
- `choice3` — 해당 헤더의 요소를 선택하는 라인입니다. ID 일반 검프 버튼이 아닙니다.

## 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- 각 쌍은 _manager.AddMenuHook(프롬프트, 선택, false)로 전달됩니다. 등록된 양식은 2/4/6 인수입니다. false는 일회용 후크를 나타냅니다. AutoMenu/두 인수 VendorMenu 상수 후크를 사용합니다.
- 메뉴가 나타날 때까지 스크립트를 차단하지 않습니다. 메뉴가 적합할 경우 관리자가 Hook을 소비합니다. 서버의 실행 결과는 반환되지 않습니다. 메뉴의 경우 WaitingMenu를 사용하고 후크의 경우 - MenuHookPresent를 사용하세요.
- 메뉴/선택 양식의 경우 관리자는 제목에 대소문자를 구분하지 않는 프롬프트가 포함된 첫 번째 메뉴를 선택합니다. SessionMenu는 이름에 choice가 포함되어 있고 대소문자를 구분하지 않는 첫 번째 항목을 선택합니다. 빈 텍스트는 누구에게나 적합합니다. 숫자 텍스트는 색인이 아닌 이름의 일부입니다. 성공적으로 선택하면 응답이 전송되고 로컬 메뉴가 닫힙니다. 일회성 후크는 선택한 후에만 삭제됩니다. 영구 후크가 남아 있습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 일회성 메뉴 후크를 최대 3개까지 등록합니다.

```csharp
UO.WaitMenu("Craft", "Tools");
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 각 쌍은 _manager.AddMenuHook(프롬프트, 선택, false)로 전달됩니다. 등록된 양식은 2/4/6 인수입니다. false는 일회용 후크를 나타냅니다. AutoMenu/두 인수 VendorMenu 상수 후크를 사용합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitMenu("Craft", "Tools", "Tools", "Shovel");
    return null;
}
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 메뉴가 나타날 때까지 스크립트를 차단하지 않습니다. 메뉴가 적합할 경우 관리자가 Hook을 소비합니다. 서버의 실행 결과는 반환되지 않습니다. 메뉴의 경우 WaitingMenu를 사용하고 후크의 경우 - MenuHookPresent를 사용하세요.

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
        UO.WaitMenu("Craft", "Tools", "Tools", "Shovel", "Amount", "One");
        UO.Print(UO.MenuHookPresent());
        return null;
    }
}
```
