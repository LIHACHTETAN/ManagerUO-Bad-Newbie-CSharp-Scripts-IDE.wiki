[Українська](API-UO-ClearIgnoreList) · [Русский](RU-API-UO-ClearIgnoreList) · [English](EN-API-UO-ClearIgnoreList) · [Deutsch](DE-API-UO-ClearIgnoreList) · [Français](FR-API-UO-ClearIgnoreList) · [Italiano](IT-API-UO-ClearIgnoreList) · [Español](ES-API-UO-ClearIgnoreList) · [繁體中文](ZH-TW-API-UO-ClearIgnoreList) · [日本語](JA-API-UO-ClearIgnoreList) · [한국어](KO-API-UO-ClearIgnoreList)

# UO.ClearIgnoreList

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.ClearIgnoreList();
void UO.ClearIgnoreList(object? arg0);
```

검색 예외를 재설정합니다. 이름 포함 - 단 하나의 세트 type/hue. 인수 없음 - 모든 명명된 집합과 Ignore를 통해 추가된 모든 serial. 깨끗한 규칙으로 새로운 정렬을 시작하는 것이 유용합니다.

## 매개변수

- `list` — 비어 있지 않은 임의의 이름(예: "loot_skip") 이름은 대소문자를 구분하지 않습니다. 이는 아이템의 이름도, serial 컨테이너의 이름도, FindList의 이름도 아닙니다. 선택 과목. 이 항목이 없다는 것은 활성 목록뿐만 아니라 일반적인 재설정을 의미합니다.

## 반환값

void - 값이 없습니다. var 결과 = 및 확인 =true 없이 별도의 줄에 사용하세요. 이 명령은 로컬 필터를 변경합니다. 항목 수를 반환하지 않으며 서버에 아무 것도 보내지 않습니다.

## 동작

- ClearIgnoreList("이름")은 결과적으로 DeleteIgnoreList("이름")과 동일합니다. 여기서는 빈 문자열이 허용되지 않습니다. 삭제하지 않고 비활성화하려면 SelectIgnoreList("")를 사용하세요.
- 명명된 목록에는 graphic/type + hue 규칙이 포함되어 있고 일반 Ignore에는 특정 serial 규칙이 포함되어 있습니다. 이들은 서로 다른 필터입니다. 검색이 지원되면 결합됩니다. 개체는 계속 표시되고 직접 UseObject/MoveItem에 액세스할 수 있습니다. 이는 Hide 또는 행위 금지가 아닙니다.
- 목록 이름은 대소문자를 구분하지 않습니다. 가장자리 공간이 제거됩니다. 하나의 명명된 목록이 활성화되어 있으며 초기에는 기본값입니다. AddIgnoreList는 자동으로 선택되지 않습니다. SelectIgnoreList("")은 명명된 필터만 비활성화합니다.
- 규칙은 추가된 후에 업로드된 항목을 포함하여 새로운 검색에 적용됩니다. 이미 수신된 배열과 이전 결과 FindCount는 새로운 검색이 이루어질 때까지 다시 계산되지 않습니다. 모든 것을 제외하려는 경우가 아니면 -1,-1 규칙이 있는 목록을 선택하지 마세요.
- 필터는 FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx 및 확장 선택 항목 GetMobiles, GetWorldItems, UseType을 고려합니다. WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true(제공된 경우)는 serial 및 type/hue를 모두 우회합니다. 인수가 없는 전체 열거형 GetContent/GetEquipment, GetWorldItems() 및 동사 FindMobile(human,near,...) 는 이러한 규칙을 사용하지 않습니다.
- GetIgnoreList는 명시적으로 추가된 serial만 반환합니다. 명명된 목록의 행은 이 배열에 포함되지 않습니다. IgnoreReset는 전체 serial 필터를 지우고, IgnoreOff(serial)는 하나의 serial-예외를 제거합니다. 명명된 규칙은 유지됩니다. 인수가 없는 ClearIgnoreList()는 두 보기를 모두 지웁니다.
- 상태는 클라이언트 프로필 스크립트의 일반 상태에 속합니다. 변경 사항은 이 상태의 다른 스크립트에 영향을 미칩니다. 설정은 저장된 스냅샷에 포함됩니다. 규칙을 변경한 후 다른 스크립트는 이미 이전에 찍은 스냅샷으로 검색을 수행할 수 있습니다. 다음 검색에서는 업데이트가 표시됩니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 임시 세트를 지우고 나머지는 유지 - 직접 스크립트

**매개변수와 실행 흐름:**

- 임시로 제거되었으며, 로브는 계속 제외됩니다. 일반 목록 serial은 지워지지 않습니다.

```csharp
UO.AddIgnoreList("temporary", 0x0EED);
UO.AddIgnoreList("keep", 0x1F03);
UO.ClearIgnoreList("temporary");
UO.SelectIgnoreList("keep");
```

### 2. 이전 예외 없이 검색 시작 - 스크립트 기능

**매개변수와 실행 흐름:**

- 인수가 없으면 두 가지 유형의 예외가 모두 발생합니다. 이전 변수/배열은 지워지지 않습니다. 새로운 FindType는 결과를 재생성합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearIgnoreList();
    var item = UO.FindType(0x0EED, -1, "ground");
    if (Truth(item != ""))
    {
        UO.AddObject("fresh_gold", item);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 세트 내용 바꾸기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 새로운 정렬 규칙이 추가되기 전에 이전 정렬 규칙이 제거되었습니다. 모든 금색과 로브의 0x0044 색상만 추가되었습니다. 별도의 명령 사이에서 다른 스크립트가 중간 상태를 볼 수 있습니다.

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
        UO.ClearIgnoreList("sorting");
        UO.AddIgnoreList("sorting", 0x0EED);
        UO.AddIgnoreList("sorting", 0x1F03, 0x0044);
        UO.SelectIgnoreList("sorting");
        return null;
    }
}
```
