[Українська](API-UO-DropCheckCoord) · [Русский](RU-API-UO-DropCheckCoord) · [English](EN-API-UO-DropCheckCoord) · [Deutsch](DE-API-UO-DropCheckCoord) · [Français](FR-API-UO-DropCheckCoord) · [Italiano](IT-API-UO-DropCheckCoord) · [Español](ES-API-UO-DropCheckCoord) · [繁體中文](ZH-TW-API-UO-DropCheckCoord) · [日本語](JA-API-UO-DropCheckCoord) · [한국어](KO-API-UO-DropCheckCoord)

# UO.DropCheckCoord

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.DropCheckCoord();
dynamic UO.DropCheckCoord(object? arg0);
```

아이템을 땅에 떨어뜨릴 때 좌표 범위 확인을 읽거나 변경합니다.

## 매개변수

- `value` — 선택 값: 0 비활성화, 0이 아닌 int 활성화. 인수가 없으면 상태는 읽기만 됩니다.

## 반환값

int 0/1 — 가능한 녹화 후 현재 상태; 두 형식 모두 숫자를 반환합니다.

## 동작

- MoveItemChecked 지면에 할당되고 플래그가 켜지면 캐릭터로부터 2 셀보다 큰 체비쇼프 X/Y 거리를 거부합니다. 확인은 좌표를 변경하지 않으며 서버 전송 권한을 확인하지 않습니다. 컨테이너 할당은 이 플래그로 제한되지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 플래그 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 읽기는 현재 표준화된 설정을 반환합니다.

```csharp
var enabled = UO.DropCheckCoord();
UO.Print(Convert.ToString(enabled));
```

### 2. 범위 보호 활성화 - 스크립트 기능

**매개변수와 실행 흐름:**

- MoveItemChecked를 통한 지상 이동은 이제 두 개의 사각형으로 제한됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var enabled = UO.DropCheckCoord(1);
    UO.Print(Convert.ToString(enabled));
    return null;
}
```

### 3. 복원 설정 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 원래 값은 명시적으로 저장되고 복원됩니다.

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
        var old = UO.DropCheckCoord();
        var temporary = UO.DropCheckCoord(0);
        var restored = UO.DropCheckCoord(old);
        return null;
    }
}
```
