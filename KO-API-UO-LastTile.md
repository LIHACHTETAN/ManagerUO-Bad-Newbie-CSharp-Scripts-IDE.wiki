[Українська](API-UO-LastTile) · [Русский](RU-API-UO-LastTile) · [English](EN-API-UO-LastTile) · [Deutsch](DE-API-UO-LastTile) · [Français](FR-API-UO-LastTile) · [Italiano](IT-API-UO-LastTile) · [Español](ES-API-UO-LastTile) · [繁體中文](ZH-TW-API-UO-LastTile) · [日本語](JA-API-UO-LastTile) · [한국어](KO-API-UO-LastTile)

# UO.LastTile

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
string UO.LastTile();
int UO.LastTile(object? arg0);
```

마지막으로 저장된 타일 대상을 읽습니다.

## 매개변수

- `index` - 선택사항 int 0..3: 0=graphic, 1=X, 2=Y, 3=Z. 범위를 벗어났습니다. - 0. 인덱스가 없으면 전체 레코드의 행이 반환됩니다.

## 반환값

인수 없음 string "graphic X Y Z" 십진수 필드 포함; 인덱스 포함 - 한 필드의 int. 누락/짧은 항목은 0으로 채워집니다.

## 동작

- NormalizeLastTile는 누락된 필드를 4개로 완성합니다. 이 줄에는 map/hue/serial가 포함되어 있지 않습니다. 0 값은 실제 graphic/좌표 또는 필드 없음을 의미할 수 있습니다.
- 이 명령은 저장된 타일 대상만 읽습니다. 대상을 생성하거나 새 셀을 선택하지 않습니다. WaitTargetTile("lasttile")은 별도의 레코드 존재 확인을 사용합니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 마지막으로 저장된 타일 대상을 읽습니다.

```csharp
UO.Print(UO.LastTile());
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- NormalizeLastTile는 누락된 필드를 4개로 완성합니다. 이 줄에는 map/hue/serial가 포함되어 있지 않습니다. 0 값은 실제 graphic/좌표 또는 필드 없음을 의미할 수 있습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.LastTile(1));
    UO.Print(UO.LastTile(2));
    UO.Print(UO.LastTile(3));
    return null;
}
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이 명령은 저장된 타일 대상만 읽습니다. 대상을 생성하거나 새 셀을 선택하지 않습니다. WaitTargetTile("lasttile")은 별도의 레코드 존재 확인을 사용합니다.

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
        var graphic = UO.LastTile(0);
        var x = UO.LastTile(1);
        var y = UO.LastTile(2);
        var z = UO.LastTile(3);
        UO.Print(Convert.ToString(graphic) + " " + Convert.ToString(x) + " " + Convert.ToString(y) + " " + Convert.ToString(z));
        return null;
    }
}
```
