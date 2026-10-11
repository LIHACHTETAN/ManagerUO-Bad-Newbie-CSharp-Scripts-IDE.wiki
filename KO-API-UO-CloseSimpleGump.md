[Українська](API-UO-CloseSimpleGump) · [Русский](RU-API-UO-CloseSimpleGump) · [English](EN-API-UO-CloseSimpleGump) · [Deutsch](DE-API-UO-CloseSimpleGump) · [Français](FR-API-UO-CloseSimpleGump) · [Italiano](IT-API-UO-CloseSimpleGump) · [Español](ES-API-UO-CloseSimpleGump) · [繁體中文](ZH-TW-API-UO-CloseSimpleGump) · [日本語](JA-API-UO-CloseSimpleGump) · [한국어](KO-API-UO-CloseSimpleGump)

# UO.CloseSimpleGump

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.CloseSimpleGump(object? arg0);
```

엄격한 인덱스에 의해 닫힐 수 있는 서버 검프를 로컬에서 닫습니다.

## 매개변수

- `GumpIndex` — 필수 int — 0부터 GetGumpsCount()-1까지 활성 서버 검프의 인덱스입니다. GumpID/serial가 아닙니다. 목록 외부의 음수와 인덱스는 유효하지 않습니다. 창을 열고 닫고 재정렬하면 색인이 변경될 수 있습니다. 행동하기 전에 GetGumpID/GetGumpSerial를 확인하세요.

## 반환값

void - 아무것도 반환하지 않습니다. 결과는 서버의 확인이나 bool로 해석되어서는 안 됩니다.

## 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- 잘못된 인덱스 및 NoClose는 아무것도 변경하지 않습니다. 이 명령은 버튼 응답을 서버로 보내지 않습니다. 이 답변에는 SendGumpSelect를 사용하세요.
- 닫으면 목록과 인덱스가 수정됩니다. 일괄 종료하려면 마지막 인덱스부터 첫 번째 인덱스까지 목록을 순회하세요.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 첫 번째 창 닫기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0은 ID가 아닌 인덱스입니다. 창을 닫을 수 없으면 열린 상태로 유지됩니다.

```csharp
UO.CloseSimpleGump(0);
```

### 2. 활성화된 모든 창 닫기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 역순회는 마감 후 지수 이동의 영향을 줄입니다. 새 창을 동시에 열 때 목록을 다시 확인하세요.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var i = UO.GetGumpsCount() - 1;
    while (Truth(i >= 0))
    {
        UO.CloseSimpleGump(i);
        i = i - 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 닫기 전 정보 저장 - 스크립트 클래스

**매개변수와 실행 흐름:**

- info[1] - GumpID가 저장되었습니다. 작업은 아무것도 반환하지 않으므로 결과가 변수에 할당되지 않습니다.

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            UO.CloseSimpleGump(0);
            UO.Print(Hex(info[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
