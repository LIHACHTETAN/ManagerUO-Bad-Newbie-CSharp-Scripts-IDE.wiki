[Українська](API-UO-BookSetText) · [Русский](RU-API-UO-BookSetText) · [English](EN-API-UO-BookSetText) · [Deutsch](DE-API-UO-BookSetText) · [Français](FR-API-UO-BookSetText) · [Italiano](IT-API-UO-BookSetText) · [Español](ES-API-UO-BookSetText) · [繁體中文](ZH-TW-API-UO-BookSetText) · [日本語](JA-API-UO-BookSetText) · [한국어](KO-API-UO-BookSetText)

# UO.BookSetText

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.BookSetText(object? arg0);
```

열려 있는 편집 가능한 책의 첫 번째 페이지에서 텍스트를 씁니다.

## 매개변수

- `Text` — 텍스트. 줄은 Chr(10)로 구분됩니다. Chr(13)이 제거되었습니다. 페이지당 최대 10 줄, 줄당 최대 53 문자. 널 문자는 금지됩니다.

## 반환값

void - 값이 없습니다. 이는 true/false 또는 서버 확인이 아닌 쓰기 요청입니다. 서버에서 편집을 금지할 수 있습니다.

## 동작

- 먼저, 게임 액션을 이용해 원하는 책을 펼쳐보세요. 명령은 마지막으로 열었던 책을 사용합니다. ID 책은 허용되지 않습니다. 책이 여러 권 있는 경우 올바른 책을 선택하세요. Get은 이미 로드된 페이지를 읽고 누락된 페이지를 자체적으로 요청하지 않습니다.
- 관리자에서는 책의 내용이 세션에 저장되어 그래픽 없이도 이용이 가능합니다. 게임 창을 닫으면 책과 초안이 저장되고, 다시 열면 복원됩니다. 통합 문서 자체를 닫으면 열려 있는 통합 문서에서 제거됩니다. 연결을 끊으면 서버 북이 재설정됩니다.
- 변경사항은 편집 중인 책에만 적용됩니다. 잘못된 페이지나 너무 긴 텍스트는 거부됩니다. BookSetText는 첫 번째 제출 전에 모든 페이지를 확인합니다. 잘못된 페이지 지연으로 인해 부분 쓰기가 발생하지 않습니다.
- BookSetText: Chr(12)은 명시적으로 페이지를 구분합니다. Chr(12)이 없으면 모든 10 줄이 페이지를 구성합니다. 나머지 이전 페이지는 지워지지 않습니다. 완전히 교체하려면 먼저 BookClearText를 별도로 호출하세요. 빈 텍스트는 첫 번째 페이지만 대체합니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 신청 - 직접 스크립트

**매개변수와 실행 흐름:**

- 모든 예에서는 필요한 책이 이미 열려 있고, 필요한 페이지가 수신되었으며, 녹음을 위해 책이 편집되고 있다고 가정합니다. 숫자 1, 2 및 3는 페이지 번호입니다. 그들이 존재하는지 확인하십시오. 텍스트/이름은 데모용입니다.

```csharp
UO.BookSetText("Mining route" + Chr(10) + "Start at camp");

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

### 2. 연습 시나리오 - 시나리오 기능

**매개변수와 실행 흐름:**

- 모든 예에서는 필요한 책이 이미 열려 있고, 필요한 페이지가 수신되었으며, 녹음을 위해 책이 편집되고 있다고 가정합니다. 숫자 1, 2 및 3는 페이지 번호입니다. 그들이 존재하는지 확인하십시오. 텍스트/이름은 데모용입니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.BookSetText("Camp A" + Chr(12) + "Camp B" + Chr(12) + "Return home");
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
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
        WriteRoute("Northern mine", "Bring bandages");
        return null;
    }

    void WriteRoute(dynamic destination, dynamic supplies)
    {
        var firstPage = "Destination" + Chr(10) + destination;
        var secondPage = "Supplies" + Chr(10) + supplies;
        UO.BookSetText(firstPage + Chr(12) + secondPage);
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
}
```
