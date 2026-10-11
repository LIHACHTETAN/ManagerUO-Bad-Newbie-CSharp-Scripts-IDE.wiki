[Українська](API-UO-InfoTile) · [Русский](RU-API-UO-InfoTile) · [English](EN-API-UO-InfoTile) · [Deutsch](DE-API-UO-InfoTile) · [Français](FR-API-UO-InfoTile) · [Italiano](IT-API-UO-InfoTile) · [Español](ES-API-UO-InfoTile) · [繁體中文](ZH-TW-API-UO-InfoTile) · [日本語](JA-API-UO-InfoTile) · [한국어](KO-API-UO-InfoTile)

# UO.InfoTile

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.InfoTile();
void UO.InfoTile(object? arg0);
void UO.InfoTile(object? arg0, object? arg1);
```

현재 지도의 토지/정적 개체에 대한 정보를 표시합니다.

## 매개변수

- `x` — 세계 좌표 X. 단일 인수 형식에서는 Y가 문자에서 가져옵니다.
- `y` — 세계 좌표 Y. 두 인수는 X/Y를 지정합니다. 이 명령에는 Z 또는 지도 매개변수가 없습니다.

## 반환값

void - 반환 값이 없습니다. 결과는 serial, graphic/type, 수량 또는 true/false로 할당될 수 없습니다. 정보는 스크립트로 반환되지 않고 인터페이스/로그로 출력됩니다.

## 동작

- 인수가 없는 대화형 명령은 접지/정적 범위를 엽니다. 아이템이나 캐릭터 선택이 거부됩니다. 선택한 타일이 창과 일지에 표시됩니다.
- 인수가 없는 일반 스크립트는 범위가 없는 문자의 X/Y을 읽습니다. 좌표 모양은 지정된 셀의 랜드를 구체적으로 찾습니다. Z의 정적 레이어를 선택하지 않습니다.
- 명령 모드에서는 발견한 토지도 창에 표시됩니다. 일반 스크립트에서는 정보가 로그에 출력됩니다. 배열의 정적 레코드를 읽으려면 GetStaticTileData/GetWorldCell를 사용하세요.
- 지도를 로드해야 합니다. 토지가 없으면 반환된 개체가 없습니다. 메시지가 표시됩니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 캐릭터 밑바닥 - 직접 대본

**매개변수와 실행 흐름:**

- 논쟁이 없습니다. 이 과정에서 X/Y는 캐릭터에서 가져옵니다.
- 이는 어레이 또는 레이어 번호가 아닌 정보의 출력입니다.

```csharp
UO.InfoTile();
```

### 2. 주어진 셀은 스크립트 함수입니다.

**매개변수와 실행 흐름:**

- x=1445, y=1690 — 현재 카드의 셀.
- 명령은 이 셀의 접지를 설명합니다. 정적 개체의 경우 대화형 선택이 필요하거나 API 정적 읽기가 필요합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.InfoTile(1445, 1690);
    return null;
}
```

### 3. X의 이웃 셀—시나리오 클래스

**매개변수와 실행 흐름:**

- x만 전송됩니다. Y는 캐릭터의 좌표로 유지됩니다.
- 높이와 지도는 인수로 지정되지 않습니다.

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
        var x = UO.GetX() + 1;
        UO.InfoTile(x);
        return null;
    }
}
```
