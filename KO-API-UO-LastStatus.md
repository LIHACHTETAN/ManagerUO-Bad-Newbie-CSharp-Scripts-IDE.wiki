[Українська](API-UO-LastStatus) · [Русский](RU-API-UO-LastStatus) · [English](EN-API-UO-LastStatus) · [Deutsch](DE-API-UO-LastStatus) · [Français](FR-API-UO-LastStatus) · [Italiano](IT-API-UO-LastStatus) · [Español](ES-API-UO-LastStatus) · [繁體中文](ZH-TW-API-UO-LastStatus) · [日本語](JA-API-UO-LastStatus) · [한국어](KO-API-UO-LastStatus)

# UO.LastStatus

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.LastStatus();
```

클라이언트가 상태를 수락한 마지막 개체의 serial를 반환합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

int는 32 비트 serial이며, type도 아니고 논리적 결과도 아닙니다. 0: 아직 승인된 상태가 없거나 월드가 클리어되었습니다. 가장 중요한 비트가 유지됩니다. 음수는 serial를 나타낼 수도 있습니다. != 0를 확인하세요. > 0이 아니고 == true가 아닙니다.

## 동작

- 매개변수가 없습니다. 읽기는 패킷을 보내거나 창을 열거나 응답을 기다리지 않습니다. UO.GetStatus(id), RequestStats 및 UpdateObject는 데이터만 요청합니다. 전송은 변경되지 않습니다 LastStatus.
- 수신된 패키지 0x11는 모든 스크립트에 대해 serial 및 클라이언트에 알려진 X/Y를 World에 함께 저장합니다. 알 수 없거나 파괴된 개체 및 불완전한 기본 패키지는 항목을 대체하지 않습니다. 다른 객체의 후속 패키지가 이를 대체할 수 있습니다.
- X/Y는 현재 위치가 아닌 수신 당시 엔터티의 스냅샷입니다. mobile의 경우 이는 월드 셀입니다. 컨테이너 내부 항목의 경우 이는 내용의 좌표가 될 수 있습니다. 상태 패키지 자체는 X/Y를 전송하지 않습니다. 수신 후 물체를 이동/제거해도 이미지는 변경되지 않습니다. World.Clear가 재설정됩니다. 기존 지형지물의 현재 좌표를 보려면 GetX/GetY를 사용하세요.
- 개별 호출은 원자적 스냅샷을 형성하지 않습니다. 서버는 그들 사이의 기록을 업데이트할 수 있습니다. 동등성 serial은 귀하의 쿼리에 대한 새로운 답변을 구체적으로 증명하지 않습니다. 괄호가 없는 laststatus는 스크립트가 변수로 재정의하지 않은 경우 라이브 내장 값입니다. UO.LastStatus()는 등록된 기능입니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 마지막 값 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 값은 한 번 읽혀집니다. serial의 경우 HEX는 편리한 16진수 표기법을 유지합니다. 좌표 Convert.ToString의 경우 숫자를 인쇄합니다. 호출은 개체를 선택하지 않습니다.

```csharp
var value = UO.LastStatus();
UO.Print("Saved value: " + Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 2. 상태 쿼리 및 알려진 데이터 읽기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 제목 — serial self. 500는 밀리초 단위의 일시 중지이며 예시로만 선택되었습니다. 이는 답변을 보장하지 않습니다. 현재 레코드가 표시되며, 이는 오래되었거나 다른 개체에 속할 수 있습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var subject = UO.Self();
    if (Truth(subject != 0))
    {
        UO.GetStatus(subject);
        await Delay(500);
        var value = UO.LastStatus();
        UO.Print("Known value: " + Hex(value));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 전체 도우미 ReadSavedStatus - 스크립트 클래스

**매개변수와 실행 흐름:**

- expectedId - serial, 메인에 저장됨. 도우미는 아래에 완전히 정의되어 있습니다. -1는 선택한 항목이 더 이상 존재하지 않으며 명령 자체의 결과가 아님을 의미합니다. 검사 전/후는 객체가 섞이는 위험을 줄여주지만, 동일한 serial를 업데이트할 때 원자성을 보장하지는 않습니다.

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
        var expectedId = UO.LastStatus();
        if (Truth(expectedId != 0))
        {
            var value = ReadSavedStatus(expectedId);
            UO.Print("Checked value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadSavedStatus(dynamic expectedId)
    {
        if (Truth(expectedId == 0) || Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        var value = UO.LastStatus();
        if (Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
