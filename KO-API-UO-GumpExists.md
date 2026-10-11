[Українська](API-UO-GumpExists) · [Русский](RU-API-UO-GumpExists) · [English](EN-API-UO-GumpExists) · [Deutsch](DE-API-UO-GumpExists) · [Français](FR-API-UO-GumpExists) · [Italiano](IT-API-UO-GumpExists) · [Español](ES-API-UO-GumpExists) · [繁體中文](ZH-TW-API-UO-GumpExists) · [日本語](JA-API-UO-GumpExists) · [한국어](KO-API-UO-GumpExists)

# UO.GumpExists

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.GumpExists(object? arg0);
int UO.GumpExists(object? arg0, object? arg1);
```

하나의 선택기 또는 정확한 쌍 serial/GumpID를 사용하여 서버 Gump가 있는지 확인합니다.

## 매개변수

- `id` — 단일 인수 형식: 숫자 serial, GumpID 또는 0가 포함된 인덱스. -1는 여기서 마지막 검프를 선택하지 않습니다.
- `firstId` — 2개 인수 형식: 숫자 32비트 serial(최상위 비트가 있는 음수 int 포함).
- `secondId` — 2인수 형식: 정확한 32비트 GumpID. 0는 와일드카드가 아닌 정확한 숫자입니다. -1만 serial/GumpID/index로 firstId의 단일 인수 확인으로 다시 전환됩니다.

## 반환값

int - 1, 해당 창이 현재 존재하는 경우; 0 그렇지 않으면. 색인, serial 또는 일치 항목 수를 반환하지 않습니다.

## 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- 수표는 창을 선택하지 않으며 예약하지도 않습니다. ID 쌍이 전체적으로 확인됩니다. 최상위 비트가 있는 ID은 필터를 비활성화하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 알려진 ID 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0x87654321 — 원하는 GumpID 또는 serial. 하나의 인수는 이러한 공백 ID을 구별하지 않습니다.

```csharp
var exists = UO.GumpExists(0x87654321);
UO.Print(Convert.ToString(exists));
```

### 2. 정확한 쌍 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- 첫 번째 숫자는 serial이고 두 번째 숫자는 GumpID입니다. 둘 다 부호 있는 int에서는 음수이지만 비교에서는 모든 32 비트가 유지됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var exists = UO.GumpExists(0x87654321, 0x98765432);
    if (Truth(exists))
    {
        UO.Print("Matching pair exists");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 저장된 식별자 확인 - 스크립트 클래스

**매개변수와 실행 흐름:**

- info[0]/info[1]는 동일한 이미지에 속합니다. 존재=1는 현재 쌍이 존재함을 의미합니다. 동일한 쌍으로 다시 열린 창은 이전 창과 다르지 않습니다.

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
            var exists = UO.GumpExists(info[0], info[1]);
            UO.Print(Convert.ToString(exists));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
