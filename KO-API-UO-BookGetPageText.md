[Українська](API-UO-BookGetPageText) · [Русский](RU-API-UO-BookGetPageText) · [English](EN-API-UO-BookGetPageText) · [Deutsch](DE-API-UO-BookGetPageText) · [Français](FR-API-UO-BookGetPageText) · [Italiano](IT-API-UO-BookGetPageText) · [Español](ES-API-UO-BookGetPageText) · [繁體中文](ZH-TW-API-UO-BookGetPageText) · [日本語](JA-API-UO-BookGetPageText) · [한국어](KO-API-UO-BookGetPageText)

# UO.BookGetPageText

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.BookGetPageText(object? arg0);
```

마지막으로 펼쳤던 책의 한 페이지 내용을 읽습니다.

## 매개변수

- `Page` — serial 책이 아닌 1의 페이지 번호입니다. 상한은 서버에서 보고하는 페이지 수입니다.

## 반환값

string — 페이지 줄은 개행 문자로 구분되며 끝에 빈 줄이 없습니다. 통합 문서가 열려 있지 않거나, 페이지가 아직 수신되지 않았거나, 숫자가 잘못된 경우에도 빈 문자열이 반환됩니다. 이는 페이지가 존재하거나 쓰기 가능하다는 의미는 아닙니다.

## 동작

- 먼저, 게임 액션을 이용해 원하는 책을 펼쳐보세요. 명령은 마지막으로 열었던 책을 사용합니다. ID 책은 허용되지 않습니다. 책이 여러 권 있는 경우 올바른 책을 선택하세요. Get은 이미 로드된 페이지를 읽고 누락된 페이지를 자체적으로 요청하지 않습니다.
- 관리자에서는 책의 내용이 세션에 저장되어 그래픽 없이도 이용이 가능합니다. 게임 창을 닫으면 책과 초안이 저장되고, 다시 열면 복원됩니다. 통합 문서 자체를 닫으면 열려 있는 통합 문서에서 제거됩니다. 연결을 끊으면 서버 북이 재설정됩니다.
- 변경사항은 편집 중인 책에만 적용됩니다. 잘못된 페이지나 너무 긴 텍스트는 거부됩니다. BookSetText는 첫 번째 제출 전에 모든 페이지를 확인합니다. 잘못된 페이지 지연으로 인해 부분 쓰기가 발생하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 신청 - 직접 스크립트

**매개변수와 실행 흐름:**

- 모든 예에서는 필요한 책이 이미 열려 있고, 필요한 페이지가 수신되었으며, 녹음을 위해 책이 편집되고 있다고 가정합니다. 숫자 1, 2 및 3는 페이지 번호입니다. 그들이 존재하는지 확인하십시오. 텍스트/이름은 데모용입니다.

```csharp
var text = UO.BookGetPageText(1);
if (Truth(text != ""))
{
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 연습 시나리오 - 시나리오 기능

**매개변수와 실행 흐름:**

- 모든 예에서는 필요한 책이 이미 열려 있고, 필요한 페이지가 수신되었으며, 녹음을 위해 책이 편집되고 있다고 가정합니다. 숫자 1, 2 및 3는 페이지 번호입니다. 그들이 존재하는지 확인하십시오. 텍스트/이름은 데모용입니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var firstPage = UO.BookGetPageText(1);
    if (Truth(firstPage != ""))
    {
        UO.BookSetPageText(3, firstPage);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 모든 예에서는 필요한 책이 이미 열려 있고, 필요한 페이지가 수신되었으며, 녹음을 위해 책이 편집되고 있다고 가정합니다. 숫자 1, 2 및 3는 페이지 번호입니다. 그들이 존재하는지 확인하십시오. 텍스트/이름은 데모용입니다.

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
        ReplaceCampNote(2);
        return null;
    }

    void ReplaceCampNote(dynamic page)
    {
        var text = UO.BookGetPageText(page);
        if (Truth(text == "Camp A"))
        {
            UO.BookSetPageText(page, "Camp B");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
