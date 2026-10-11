[Українська](API-UO-LineMsgType) · [Русский](RU-API-UO-LineMsgType) · [English](EN-API-UO-LineMsgType) · [Deutsch](DE-API-UO-LineMsgType) · [Français](FR-API-UO-LineMsgType) · [Italiano](IT-API-UO-LineMsgType) · [Español](ES-API-UO-LineMsgType) · [繁體中文](ZH-TW-API-UO-LineMsgType) · [日本語](JA-API-UO-LineMsgType) · [한국어](KO-API-UO-LineMsgType)

# UO.LineMsgType

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.LineMsgType();
```

선택한 로그 항목의 네트워크 메시지 유형을 반환합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

int - 코드 MessageType: 0 일반, 1 시스템, 2 감정 표현, 3 Limit3Spell, 6 라벨, 7 집중, 8 속삭임, 9 소리 지르기, 10 주문, 13 길드, 14 동맹, 15 명령, 16 GmChat, 192 인코딩, 255 파티. 선택의 여지가 없습니다 0. 이는 클래식 코드 UO입니다. 타사 예제와 다른 숫자로 바꾸지 마십시오.

## 동작

- 검색 및 Journal/GetJournal/LastJournalMessage는 현재 스크립트에서 단일 항목의 텍스트와 필드를 저장합니다. 새 메시지는 이 필드를 대체하지 않습니다. 제한된 저널에서 레코드가 제거되면 유지된 필드는 유지되지만 LineIndex/GetFoundedTextIndex는 -1를 반환합니다. 다음 검색 또는 읽기에서는 다른 항목이 선택됩니다. 실패한 검색, 잘못된 색인 및 이 스크립트를 통한 삭제는 선택을 재설정합니다.
- Getter는 검색을 실행하지 않고 최신 행을 선택합니다. Null/빈 값은 유효한 데이터일 수 있습니다. 검색 결과를 고려하십시오.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 검색 후 필드 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 통지 — 검색된 텍스트의 예입니다. Getter는 검색이 성공한 후에만 매개변수 없이 호출됩니다.
- int - 코드 MessageType: 0 일반, 1 시스템, 2 감정 표현, 3 Limit3Spell, 6 라벨, 7 집중, 8 속삭임, 9 소리 지르기, 10 주문, 13 길드, 14 동맹, 15 명령, 16 GmChat, 192 인코딩, 255 파티. 선택의 여지가 없습니다 0. 이는 클래식 코드 UO입니다. 타사 예제와 다른 숫자로 바꾸지 마십시오.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.LineMsgType();
    UO.Print("Message type: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 특정 라인의 필드 읽기 - 스크립트 기능

**매개변수와 실행 흐름:**

- Journal(0)는 새 항목을 선택합니다. 인덱스와 값은 Print까지 읽혀집니다.
- 색인 검사를 통해 레코드가 없는지와 유효한 null 또는 빈 필드를 구별할 수 있습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.LineMsgType();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 다음 조회 전에 필드 저장 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 첫 번째 검색에서는 성공을 선택하고, 두 번째 검색에서는 선택 항목을 바꾸거나 재설정합니다. 저장된 항목에는 이미 필수 필드의 사본이 포함되어 있습니다.
- 저장된 var는 새로 검색하거나 메시지를 지우거나 수신해도 변경되지 않습니다.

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
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.LineMsgType();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
