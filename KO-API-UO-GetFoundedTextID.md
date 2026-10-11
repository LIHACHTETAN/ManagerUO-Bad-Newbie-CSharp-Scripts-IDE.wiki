[Українська](API-UO-GetFoundedTextID) · [Русский](RU-API-UO-GetFoundedTextID) · [English](EN-API-UO-GetFoundedTextID) · [Deutsch](DE-API-UO-GetFoundedTextID) · [Français](FR-API-UO-GetFoundedTextID) · [Italiano](IT-API-UO-GetFoundedTextID) · [Español](ES-API-UO-GetFoundedTextID) · [繁體中文](ZH-TW-API-UO-GetFoundedTextID) · [日本語](JA-API-UO-GetFoundedTextID) · [한국어](KO-API-UO-GetFoundedTextID)

# UO.GetFoundedTextID

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.GetFoundedTextID();
```

일치하는 검색 패턴 대안의 수를 반환합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

int는 |를 통해 비어 있지 않은 대안 목록에 있는 0의 인덱스입니다. 성공|실패는 성공을 의미하는 0, 실패를 의미하는 1를 제공합니다. 적합한 대안이 여러 개 있는 경우 템플릿의 첫 번째 대안이 사용됩니다. 일치하지 않거나 직접 Journal 이후에도 0. 이는 작성자의 serial도 아니고 줄번호도 아니고 메시지의 type도 아닙니다.

## 동작

- 검색 및 Journal/GetJournal/LastJournalMessage는 현재 스크립트에서 단일 항목의 텍스트와 필드를 저장합니다. 새 메시지는 이 필드를 대체하지 않습니다. 제한된 저널에서 레코드가 제거되면 유지된 필드는 유지되지만 LineIndex/GetFoundedTextIndex는 -1를 반환합니다. 다음 검색 또는 읽기에서는 다른 항목이 선택됩니다. 실패한 검색, 잘못된 색인 및 이 스크립트를 통한 삭제는 선택을 재설정합니다.
- 먼저 검색결과 확인 > 0. 0 값 자체가 성공을 확인하지는 않습니다. 번호를 매기기 전에 가장자리 공간과 빈 대안이 제거됩니다.
- https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  . 이 적응에서 ID는 대안을 나타내며 작성자 및 유형 필드는 LineID/LineMsgType를 통해 별도로 사용할 수 있습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 두 가지 결과 - 직접 스크립트

**매개변수와 실행 흐름:**

- 성공은 0의 대안이고, 실패는 1의 대안입니다. 검색 성공 여부는 별도로 확인됩니다.
- 이는 서버의 게임 동작 확인이 아닌 텍스트 분석입니다.

```csharp
if (Truth(UO.InJournal("success|failed") > 0))
{
    var outcome = UO.GetFoundedTextID();
    if (Truth(outcome == 0))
    {
        UO.Print("Success text");
    }
    else
    {
        UO.Print("Failure text");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 대소문자 없는 세 가지 선택 - 스크립트 기능

**매개변수와 실행 흐름:**

- -1는 레지스터를 비활성화합니다. 결과 0, 1, 2는 대안의 순서에 해당합니다.
- 문자열에 여러 옵션이 포함된 경우 순서대로 첫 번째로 일치하는 패턴이 반환됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.InJournal("mining|ore|empty", -1) > 0))
    {
        var kind = UO.GetFoundedTextID();
        UO.Print("Alternative: " + Convert.ToString(kind));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 다른 줄을 읽기 전에 결과 저장 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Journal(0)는 선택 사항을 변경하고 ID 대안을 재설정하므로 결과가 미리 저장됩니다.
- Journal 이후의 새로운 getter 호출은 더 이상 이전 패턴을 설명하지 않습니다.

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
        if (Truth(UO.InJournal("success|failed") > 0))
        {
            var outcome = UO.GetFoundedTextID();
            var latest = UO.Journal(0);
            UO.Print("Saved outcome: " + Convert.ToString(outcome));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
