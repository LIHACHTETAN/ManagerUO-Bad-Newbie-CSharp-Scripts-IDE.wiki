[Українська](API-UO-GetResist) · [Русский](RU-API-UO-GetResist) · [English](EN-API-UO-GetResist) · [Deutsch](DE-API-UO-GetResist) · [Français](FR-API-UO-GetResist) · [Italiano](IT-API-UO-GetResist) · [Español](ES-API-UO-GetResist) · [繁體中文](ZH-TW-API-UO-GetResist) · [日本語](JA-API-UO-GetResist) · [한국어](KO-API-UO-GetResist)

# UO.GetResist

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.GetResist(object? arg0);
```

숫자 또는 문자열 선택기를 사용하여 캐릭터의 저항 중 하나를 읽습니다.

## 매개변수

- `resistance` — 저항이 필요합니다. 숫자: 0=물리적, 1=불, 2=냉기, 3=독, 4=에너지. 라인: 물리/물리/방어구, 불, 냉기, 독, 에너지. 대소문자 및 후행 공백은 무시됩니다. serial, type, hue, 시력 또는 두 번째 인수가 없습니다.

## 반환값

int는 클라이언트 모델의 서명된 상태 값, -32768..32767입니다. 음수 값이 유지됩니다. 0는 실제 저항, 데이터 부족 또는 플레이어 누락/파괴일 수 있습니다. GetResist는 알 수 없는 선택기에 대해 0도 제공합니다. bool, ID, 스킬 한계나 저항 한계가 아닙니다. 1는 성공이 아닌 1점을 의미합니다.

## 동작

- GetResistance는 먼저 값 유형을 구별합니다. 문자열 "1" 및 "0"은 알 수 없는 이름이고 0을 제공하며 숫자 선택기가 아닙니다. 문자열이 아닌 double는 분수를 0으로 버립니다: 1.9 -> 화재, -0.9 -> 물리적. true=1는 불을 선택하고, false=0는 물리를 선택합니다. 배열/null도 0로 변환됩니다. 명시적인 정수 또는 유효한 이름을 사용하십시오. AddObject 이름은 허용되지 않습니다.
- GetResistance는 정확히 하나의 브리지 필드를 선택합니다. 알 수 없는 숫자/이름은 필드를 읽지 않고 int 0를 제공합니다. 이 명령은 5개의 값을 원자적으로 제거하지 않으며 저항을 변경하지 않습니다.
- PhysicalResistance - 서버 갑옷/상태 필드: 클래식 서버는 갑옷 등급을 전송할 수 있으며, 저항이 있는 규칙은 물리적 저항을 전송할 수 있습니다. API는 서로 변환되지 않으며 피해 감소율을 계산하지 않습니다. Armor 및 물리적 별칭은 동일한 필드를 읽습니다.
- 요소 필드는 확장된 CharacterStatus (0x11), type >= 4로 제공됩니다. 명령 자체는 서버 시대를 확인하지 않습니다. 이러한 필드가 없는 압축/이전 상태는 이전 캐시를 그대로 유지합니다. 새 플레이어는 처음에는 0입니다. 독 저항은 Poisoned 플래그가 아닙니다. 또한 주문 저항 스킬도 아닙니다.
- CharacterStatus는 이름, 체력, 자신의 특성을 변경하기 전에 필요한 신체를 확인한 다음 각 저항 단어를 서명된 Int16으로 변환합니다. 잘린 필수 본문은 이전 데이터를 변경하지 않습니다. 선택적 꼬리 type 6는 동일한 규칙을 유지합니다. 저항 명령은 최대 한계를 읽지 않습니다.
- Invoke는 스크립트로 대기를 취소하는 기능을 통해 게임 스트림에서 읽기를 수행합니다. 상태를 쿼리하지 않으며, 대상을 열지 않으며, 패킷을 보내지 않으며, 특성을 변경하지 않으며 지연을 추가하지 않습니다.
- 호출할 때마다 로컬 데이터를 새로 읽습니다. 변수는 스냅샷을 저장합니다. 개별 읽기는 다른 서버 업데이트를 받을 수 있습니다. 0이 아닌 결과는 연결을 테스트하지 않습니다. 0은 값일 수도 있고 데이터가 없을 수도 있습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 대소문자가 다른 이름으로 선택 - 직접 스크립트

**매개변수와 실행 흐름:**

- resistance=" FiRe "는 후행 공백을 제거한 후 화재를 선택하며 대소문자를 구분하지 않습니다. 값은 부호 있는 숫자로 유지됩니다. 광경은 나타나지 않습니다.

```csharp
var value = UO.GetResist(" FiRe ");
UO.Print("Fire resistance: " + Convert.ToString(value));
```

### 2. 숫자 선택기와 문자열 선택기 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- 2는 차가운 것을 선택합니다. "독" - 독. 이는 serial가 아닌 선택기입니다. 두 스냅샷을 비교하면 bool; 독 저항은 캐릭터가 중독되었는지 여부를 알려주지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var cold = UO.GetResist(2);
    var poison = UO.GetResist("poison");
    if (Truth(cold < poison))
    {
        UO.Print("Cold resistance is lower");
    }
    else
    {
        UO.Print("Cold resistance is equal or higher");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 최소 저항 테스트 기능 완료 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 최소=50는 클라이언트 제한이 아닌 요구 사항의 예입니다. ResistanceAtLeast는 누락된 플레이어를 거부하고 하나의 값을 읽고 bool를 반환합니다: true 또는 값 >= 최소인 경우 false. 저항 자체는 bool가 아닙니다. 함수는 아래에 완전히 선언되어 있습니다.
- 선택기는 변경 없이 함수에서 GetResist로 전달됩니다. 이 예에서는 "fire"를 사용합니다. 이 함수는 Player의 존재 여부를 확인하지만 임의 선택기의 유효성을 검사하지 않으며 상태의 최신성을 확인하지 않습니다. 위 목록에서 선택기를 사용하세요.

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
        if (Truth(Truth(ResistanceAtLeast("fire", 50)) == true))
        {
            UO.Print("Local fire resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic selector, dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResist(selector);
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
