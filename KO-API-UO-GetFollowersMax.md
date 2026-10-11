[Українська](API-UO-GetFollowersMax) · [Русский](RU-API-UO-GetFollowersMax) · [English](EN-API-UO-GetFollowersMax) · [Deutsch](DE-API-UO-GetFollowersMax) · [Français](FR-API-UO-GetFollowersMax) · [Italiano](IT-API-UO-GetFollowersMax) · [Español](ES-API-UO-GetFollowersMax) · [繁體中文](ZH-TW-API-UO-GetFollowersMax) · [日本語](JA-API-UO-GetFollowersMax) · [한국어](KO-API-UO-GetFollowersMax)

# UO.GetFollowersMax

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.GetFollowersMax();
```

캐릭터에 다음 길들여지거나 소환되는 생물을 위한 충분한 공간이 있는지 미리 결정하는 데 도움이 됩니다. Followers는 점유된 제어 슬롯을 표시하고, FollowersMax는 총 한도를 나타냅니다. 이것은 근처에 있는 동물의 수나 이동 명령 Follow가 아닙니다.
캐릭터의 상태 카운터(최대 애완동물 제어 슬롯)를 읽습니다.

## 매개변수

매개변수가 없습니다.

## 반환값

int - 클라이언트 모델에서는 최대 애완동물 제어 슬롯, 0..255. 0는 실제 값이거나, 데이터가 없거나, 누락/파괴된 플레이어일 수 있습니다. 이는 bool, ID 또는 type가 아닌 수량입니다. 1는 성공이 아니라 하나의 단위를 의미합니다. 이 명령은 개체를 반복하지 않으며 배열을 반환하지 않습니다.

## 동작

- 예를 들어, 5의 3이 사용 중이고 2 슬롯은 비어 있습니다. 4 값은 한 슬롯에 생물 4개, 4개에 생물 1개 또는 기타 조합을 의미할 수 있습니다. 2에 있는 생물의 경우 "busy < maximum" 체크 슬롯으로는 충분하지 않습니다. 최대 - 현재 >= 2가 필요합니다. 특정 생물의 비용과 한도는 서버에 의해 결정됩니다. FollowersMax를 상수 5로 대체하지 마세요.
- 0는 애완동물이 분실, 사망 또는 석방되었음을 증명하지 않습니다. 애완동물이 비어 있거나 상태가 아직 업데이트되지 않았을 수 있습니다. 카운터의 증가는 제어권 변경의 추가적인 신호일 뿐입니다. 어떤 생물이 길들여졌는지 결정하지 않습니다. 서버와 펫 자체의 메시지도 확인해보세요. 이 슬롯은 마구간의 장소와 동일하지 않습니다.
- 이 명령은 인수를 사용하지 않습니다. 위의 정확한 서명을 사용하세요.
- 게임 스레드에서 읽으면 Player가 필요합니다.FollowersMax 현재 플레이어가 존재하고 파괴되지 않은 경우; 그렇지 않으면 0. 장비가 정렬되지 않고, 보너스가 다시 계산되지 않으며, 상태가 요청되지 않으며, 업데이트를 기다리지 않습니다. 현재 유령은 파괴된 플레이어와 동일하지 않습니다.
- PetsMax/FollowersMax는 여유 슬롯이 아닌 type >= 3 상태에서 서버가 허용하는 총 슬롯 제한을 보고합니다. 한도보다 더 많은 슬롯이 점유되어 있을 수 있습니다. 여유 용량을 최대 전류로 간주하고 음의 결과를 0로 바꿉니다. 팀은 아무것도 공개하지 않으며, 길들이거나 요구하지도 않습니다.
- CharacterStatus는 업데이트하기 전에 필요한 본문을 확인합니다. Weight는 자체 확장 상태인 슬롯 - type 3, Luck - type 4, 서버 WeightMax - type 5에서 사용할 수 있습니다. 선택적 카운터가 없는 컴팩트/오래된 패키지는 이전 캐시를 그대로 유지합니다. 새 플레이어는 처음부터 시작됩니다. 통화는 새로운 상태를 받았다는 것을 증명하지 않습니다.
- RegisterCharacterGetterAliases는 누락된 인수 없는 함수와 필드의 인라인 이름을 추가합니다. 기존 호환성 분기는 동일한 브리지 필드를 읽습니다. 이름의 대소문자는 중요하지 않습니다. 변수로 재정의되지 않으면 괄호 없는 내장 함수를 다시 읽습니다.
- 호출할 때마다 로컬 데이터를 새로 읽습니다. 변수는 스냅샷을 저장합니다. 개별 읽기는 다른 서버 업데이트를 받을 수 있습니다. 0이 아닌 결과는 연결을 테스트하지 않습니다. 0은 값일 수도 있고 데이터가 없을 수도 있습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 종료하기 전에 사용 가능한 슬롯 계산 - 직접 스크립트

**매개변수와 실행 흐름:**

- 현재 - 사용 중, 최대 - 제한, freeSlots - 차이. 알 수 없는/0 제한 또는 일관성 없는 데이터가 있는 경우 공간이 사용 가능하다고 주장하지 않고 예제가 종료됩니다. 이 명령은 최신 상태만 읽고 새 업데이트를 요청하지 않습니다.

```csharp
var current = UO.Followers();
var maximum = UO.GetFollowersMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 동물 길들이기 전 용량 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- 먼저 ID가 lasttarget에 있도록 원하는 동물을 선택하세요. requiredSlots=2 - 예시 설정, 서버에 있는 이 생물의 실제 비용으로 대체하세요. 공간이 부족할 경우 대상이 설정되지 않으며 스킬이 호출되지 않습니다. 그렇지 않으면 대상의 대기열은 단일 인수 UseSkill("동물 길들이기") 이전에 준비됩니다. 시도를 시작한다고 해서 성공이 보장되는 것은 아닙니다. 기술, 범위, 길들임 가능성 및 서버 응답이 중요합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var requiredSlots = 2;
    var current = UO.Followers();
    var maximum = UO.GetFollowersMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 비용이 다른 생물에 대한 재사용 확인 - 시나리오 클래스

**매개변수와 실행 흐름:**

- CanAddFollower는 새로운 UO 명령이 아니라 완전히 선언된 사용자 도우미입니다. 캐시 제한이 충분하면 1/true를 반환하고, 그렇지 않으면 0/false를 반환합니다. extraSlots 매개변수는 type/ID가 아니라 ADDED되는 생물의 비용입니다. 2 - 예; 해당 기능은 길들이거나 소환하지 않습니다. 점검은 조치 직전에 반복되어야 합니다.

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.PetsCurrent();
        var maximum = UO.GetFollowersMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
