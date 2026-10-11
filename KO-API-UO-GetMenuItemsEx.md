[Українська](API-UO-GetMenuItemsEx) · [Русский](RU-API-UO-GetMenuItemsEx) · [English](EN-API-UO-GetMenuItemsEx) · [Deutsch](DE-API-UO-GetMenuItemsEx) · [Français](FR-API-UO-GetMenuItemsEx) · [Italiano](IT-API-UO-GetMenuItemsEx) · [Español](ES-API-UO-GetMenuItemsEx) · [繁體中文](ZH-TW-API-UO-GetMenuItemsEx) · [日本語](JA-API-UO-GetMenuItemsEx) · [한국어](KO-API-UO-GetMenuItemsEx)

# UO.GetMenuItemsEx

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GetMenuItemsEx(object? arg0);
```

이미 열려 있는 기존 서버 메뉴의 항목을 읽어옵니다.

## 매개변수

- `Caption` — 이전 서버 메뉴 제목의 하위 문자열입니다. OrdinalIgnoreCase을 검색하세요. 빈 줄은 모든 헤더와 일치합니다.

## 반환값

문자열 배열. 문자열 graphicHex|hueHex|index|이름(예: 0x0001|0x0000|1|choice). 적합한 메뉴가 없으면 빈 배열이 생성됩니다.

## 동작

- 일치하는 제목 하위 문자열이 있는 마지막 비처리 메뉴가 선택됩니다. 이 명령은 메뉴를 열지 않고, 후크를 배치하지 않으며, 항목을 선택하지 않습니다. 이것은 상황에 맞는 메뉴나 일반 서버 검프가 아닙니다.
- 순서는 모델의 포인트에 해당합니다. 목록은 스냅샷입니다. 후속 메뉴 변경은 저장된 배열을 업데이트하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 모든 항목 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 빈 배열은 루프로부터 안전합니다.

```csharp
var items = UO.GetMenuItemsEx("");
for (int i = (int)(0); i <= ArrayLength(items)-1; i += (int)(1))
{
    UO.Print(items[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. 첫 번째 포인트는 스크립트 기능입니다.

**매개변수와 실행 흐름:**

- 인덱스 0는 크기를 확인한 후에만 읽습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetMenuItemsEx("");
    if (Truth(ArrayLength(items) > 0))
    {
        UO.Print(items[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 닫기 전에 스냅샷 저장 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 서버 메뉴를 취소한 후에도 어레이는 계속 사용 가능합니다.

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
        var items = UO.GetMenuItemsEx("");
        UO.CloseMenu();
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
