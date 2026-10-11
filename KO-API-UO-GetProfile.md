[Українська](API-UO-GetProfile) · [Русский](RU-API-UO-GetProfile) · [English](EN-API-UO-GetProfile) · [Deutsch](DE-API-UO-GetProfile) · [Français](FR-API-UO-GetProfile) · [Italiano](IT-API-UO-GetProfile) · [Español](ES-API-UO-GetProfile) · [繁體中文](ZH-TW-API-UO-GetProfile) · [日本語](JA-API-UO-GetProfile) · [한국어](KO-API-UO-GetProfile)

# UO.GetProfile

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
string UO.GetProfile(object? arg0);
```

프로필 창에 대해 서버가 보내는 공개 문자 설명을 읽습니다. 메모를 읽거나 선택한 캐릭터의 설명에서 텍스트를 검색하는 데 유용합니다. 이는 관리자 프로필 설정이 아닙니다.

## 매개변수

- `serial` — 연속 문자: 숫자, ID 0x가 포함된 문자열... 또는 "self" 또는 "lasttarget"과 같은 개체 선택기. 이것은 체형도, 파일명도, 관리자 프로필도 아닙니다.

## 반환값

string — 제목과 서명이 없는 기본 설명 텍스트입니다. 빈 설명은 허용됩니다. 3초 동안 응답이 없으면 공백 결과도 가능합니다. 이것은 true/false가 아닙니다. 호출할 때마다 요청이 전송됩니다. 설명이 이미 세션에 저장되어 있는 경우 열려 있는 창의 초안을 포함하여 즉시 반환됩니다. 이는 새로운 서버 응답을 보장하지 않습니다.

## 동작

- 설명과 초안은 세션에 속합니다. 게임 창을 닫으면 게시하지 않고 저장되며, 열면 프로필 창이 복원됩니다. 자신의 프로필을 명시적으로 닫으면 수정된 텍스트가 한 번 전송됩니다. 다른 사람의 문자는 전송되지 않습니다. 새 서버 응답은 이전 데이터를 대체하고 연결을 끊으면 데이터가 지워집니다. GetProfile 자체는 아무것도 편집하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 신청 - 직접 스크립트

**매개변수와 실행 흐름:**

- "self" - 캐릭터에 대한 설명입니다. 계정 구성이 아닙니다. 서버로부터 수신되었거나 이미 세션에 저장된 텍스트가 표시됩니다.

```csharp
var note = UO.GetProfile("self");
if (Truth(note != ""))
{
    UO.Print(note);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 게임 조건 - 시나리오 기능

**매개변수와 실행 흐름:**

- 기존 lasttarget가 필요합니다. FindText 자유 텍스트에서 대소문자를 구분하여 "Healer"라는 단어를 검색합니다. 일치하는 항목이 있으면 AddObject는 선택한 serial를 healerNote라는 이름으로 저장합니다. 이것은 직업 증명이 아닌 사용자 메모입니다 NPC.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (!(Truth(UO.Exists("lasttarget"))))
    {
        return null;
    }

    var note = UO.GetProfile("lasttarget");
    if (Truth(FindText(note, "Healer") > 0))
    {
        UO.AddObject("healerNote", "lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
int FindText(int start, object? text, object? value)
{
    string input = Convert.ToString(text) ?? "";
    return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
}
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 전체 기능 HasPublicNote은 다음과 같습니다. 객체와 하위 문자열의 존재를 테스트하여 true/false를 반환합니다. "길드" - 데모 텍스트; 빈 응답은 서버에 해당 레코드가 없음을 확인하지 않습니다.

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
        if (Truth(HasPublicNote("lasttarget", "Guild")))
        {
            UO.AddObject("guildNote", "lasttarget");
        }

        return null;
    }

    dynamic HasPublicNote(dynamic serial, dynamic phrase)
    {
        if (!(Truth(UO.Exists(serial))))
        {
            return false;
        }

        return FindText(UO.GetProfile(serial), phrase) > 0;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
    int FindText(int start, object? text, object? value)
    {
        string input = Convert.ToString(text) ?? "";
        return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
    }
}
```
