[Українська](API-UO-GetResistPhysical) · [Русский](RU-API-UO-GetResistPhysical) · [English](EN-API-UO-GetResistPhysical) · [Deutsch](DE-API-UO-GetResistPhysical) · [Français](FR-API-UO-GetResistPhysical) · [Italiano](IT-API-UO-GetResistPhysical) · [Español](ES-API-UO-GetResistPhysical) · [繁體中文](ZH-TW-API-UO-GetResistPhysical) · [日本語](JA-API-UO-GetResistPhysical) · [한국어](KO-API-UO-GetResistPhysical)

# UO.GetResistPhysical

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.GetResistPhysical();
```

현재 캐릭터의 저항 필드(물리 방어구/저항)를 읽습니다.

## 매개변수

매개변수가 없습니다.

## 반환값

int는 클라이언트 모델의 서명된 상태 값, -32768..32767입니다. 음수 값이 유지됩니다. 0는 실제 저항, 데이터 부족 또는 플레이어 누락/파괴일 수 있습니다. GetResist는 알 수 없는 선택기에 대해 0도 제공합니다. bool, ID, 스킬 한계나 저항 한계가 아닙니다. 1는 성공이 아닌 1점을 의미합니다.

## 동작

- 이 명령은 인수를 사용하지 않습니다. 위의 정확한 서명을 사용하세요.
- 게임 스레드에서 읽으면 Player가 필요합니다.PhysicalResistance 현재 플레이어가 존재하고 파괴되지 않은 경우; 그렇지 않으면 0. 장비가 정렬되지 않고, 보너스가 다시 계산되지 않으며, 상태가 요청되지 않으며, 업데이트를 기다리지 않습니다. 현재 유령은 파괴된 플레이어와 동일하지 않습니다.
- PhysicalResistance - 서버 갑옷/상태 필드: 클래식 서버는 갑옷 등급을 전송할 수 있으며, 저항이 있는 규칙은 물리적 저항을 전송할 수 있습니다. API는 서로 변환되지 않으며 피해 감소율을 계산하지 않습니다. Armor 및 물리적 별칭은 동일한 필드를 읽습니다.
- CharacterStatus는 이름, 체력, 자신의 특성을 변경하기 전에 필요한 신체를 확인한 다음 각 저항 단어를 서명된 Int16으로 변환합니다. 잘린 필수 본문은 이전 데이터를 변경하지 않습니다. 선택적 꼬리 type 6는 동일한 규칙을 유지합니다. 저항 명령은 최대 한계를 읽지 않습니다.
- 호출할 때마다 로컬 데이터를 새로 읽습니다. 변수는 스냅샷을 저장합니다. 개별 읽기는 다른 서버 업데이트를 받을 수 있습니다. 0이 아닌 결과는 연결을 테스트하지 않습니다. 0은 값일 수도 있고 데이터가 없을 수도 있습니다.
- RegisterCharacterGetterAliases는 누락된 인수 없는 함수와 필드의 인라인 이름을 추가합니다. 기존 호환성 분기는 동일한 브리지 필드를 읽습니다. 이름의 대소문자는 중요하지 않습니다. 변수로 재정의되지 않으면 괄호 없는 내장 함수를 다시 읽습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 저장된 값 인쇄 - 직접 스크립트

**매개변수와 실행 흐름:**

- 값은 한 번의 호출 결과를 저장합니다. Convert.ToString는 로그 번호의 형식을 지정합니다. 논쟁은 없습니다. 자신의 성격을 읽을 수 있습니다.

```csharp
var value = UO.GetResistPhysical();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

### 2. 두 이미지 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- 전후 사이에는 UO.Wait(500) 밀리초가 있습니다. 차이는 음수가 될 수 있습니다. 중간 업데이트가 누락될 수 있습니다. 일시 정지는 지연 API이 아닌 예를 나타냅니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetResistPhysical();
    await Delay(500);
    var after = UO.GetResistPhysical();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

### 3. 최소 저항 테스트 기능 완료 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 최소=50는 클라이언트 제한이 아닌 요구 사항의 예입니다. ResistanceAtLeast는 누락된 플레이어를 거부하고 하나의 값을 읽고 bool를 반환합니다: true 또는 값 >= 최소인 경우 false. 저항 자체는 bool가 아닙니다. 함수는 아래에 완전히 선언되어 있습니다.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResistPhysical();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
