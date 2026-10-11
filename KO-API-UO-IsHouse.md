[Українська](API-UO-IsHouse) · [Русский](RU-API-UO-IsHouse) · [English](EN-API-UO-IsHouse) · [Deutsch](DE-API-UO-IsHouse) · [Français](FR-API-UO-IsHouse) · [Italiano](IT-API-UO-IsHouse) · [Español](ES-API-UO-IsHouse) · [繁體中文](ZH-TW-API-UO-IsHouse) · [日本語](JA-API-UO-IsHouse) · [한국어](KO-API-UO-IsHouse)

# UO.IsHouse

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.IsHouse(object? arg0);
```

로드된 개체(집, 배 또는 기타 다중 타일 구조)에 대한 다중 플래그를 확인합니다.

## 매개변수

- `ObjID` — 특정 개체의 필수 serial/ID: int, 16진수 문자열 또는 별칭 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 또는 이름 AddObject. 이것은 graphic/type이 아닙니다. 지정되지 않은 이름은 0로 해석됩니다. 이 명령은 새 대상을 열지 않습니다.

## 반환값

int 1 - IsMulti 속성을 가진 아이템. int 0 - 일반 개체, mobile, 알 수 없거나 원격 개체입니다. 이름은 결과를 주택으로 제한하지 않습니다. 배는 1도 제공할 수 있습니다. 팀은 집주인, 지역 또는 지역을 반환하지 않습니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

## 동작

- 로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동할 필요도 없습니다.
- 결과는 읽는 순간을 가리킨다. UO.Wait 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 선택한 디자인 확인 - 다이렉트 스크립트

**매개변수와 실행 흐름:**

- 타겟은 개별 벽의 graphic이 아닌 다중 객체의 serial를 포함해야 합니다.
- 1는 클래스 멀티를 의미합니다. 이는 해당 구조물이 주거용 건물이라는 증거가 아닙니다.

```csharp
var target = UO.GetSerial("lasttarget");
if (Truth(UO.IsHouse(target)))
{
    UO.Print("Loaded multi structure");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 멀티와 일반 아이템 분리 - 스크립트 기능

**매개변수와 실행 흐름:**

- 먼저 존재 여부를 확인한 다음 mobile를 제거합니다.
- Exists가 없는 0은 일반 개체가 아니라 개체가 없음을 의미할 수 있습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(target)))
    {
        if (Truth(UO.IsNPC(target) == 0))
        {
            if (Truth(UO.IsHouse(target)))
            {
                UO.Print("Multi");
            }
            else
            {
                UO.Print("Ordinary item");
            }
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 캐릭터의 위치와 집 개체를 혼동하지 마세요 - 시나리오 클래스

**매개변수와 실행 흐름:**

- self는 mobile이므로 집 안에서도 첫 번째 결과는 0입니다.
- 구문을 테스트하려면 자체 serial를 전달하세요. 팀은 캐릭터 주변의 집을 찾고 있지 않습니다.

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
        var selfIsMulti = UO.IsHouse("self");
        var selectedIsMulti = UO.IsHouse("lasttarget");
        UO.Print("Self: " + Convert.ToString(selfIsMulti));
        UO.Print("Selected object: " + Convert.ToString(selectedIsMulti));
        return null;
    }
}
```
