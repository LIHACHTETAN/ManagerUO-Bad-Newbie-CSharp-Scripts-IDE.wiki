[Українська](API-UO-DeleteIgnoreList) · [Русский](RU-API-UO-DeleteIgnoreList) · [English](EN-API-UO-DeleteIgnoreList) · [Deutsch](DE-API-UO-DeleteIgnoreList) · [Français](FR-API-UO-DeleteIgnoreList) · [Italiano](IT-API-UO-DeleteIgnoreList) · [Español](ES-API-UO-DeleteIgnoreList) · [繁體中文](ZH-TW-API-UO-DeleteIgnoreList) · [日本語](JA-API-UO-DeleteIgnoreList) · [한국어](KO-API-UO-DeleteIgnoreList)

# UO.DeleteIgnoreList

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.DeleteIgnoreList(object? arg0);
void UO.DeleteIgnoreList(object? arg0, object? arg1);
void UO.DeleteIgnoreList(object? arg0, object? arg1, object? arg2);
```

전체 명명된 필터 또는 그 안에 있는 선택된 규칙을 제거합니다. 다른 예외는 유지하면서 특정 type 또는 hue를 검색에 다시 허용해야 할 때 사용하세요.

## 매개변수

- `list` — 비어 있지 않은 임의의 이름(예: "loot_skip") 이름은 대소문자를 구분하지 않습니다. 이는 아이템의 이름도, serial 컨테이너의 이름도, FindList의 이름도 아닙니다.
- `type` - 아이템의 그래픽/type 또는 body mobile. 예를 들어 0x0EED은 금, 0x0191은 여성 인체입니다. 숫자 또는 숫자 문자열("0x0EED", "3821"); -1/기타 부정/0xFFFF - 모든 type. 65535보다 큰 값은 허용되지 않습니다. 여러 type의 경우 여러 규칙을 추가하세요. 전송되지 않은 경우 전체 목록을 삭제하십시오. 색상 없이 전달되는 경우 모든 규칙은 정확히 이 type입니다.
- `color` - 색조: 0 - 무색만, 0x0044 - 정확한 색상의 예; 부정 또는 0xFFFF - 모두. 65535보다 큰 값은 허용되지 않습니다. 추가에서 기본값은 1입니다. 하나의 규칙 내에서 유형과 hue은 AND 조건으로 연결됩니다. 다른 규칙 - 또는. 삭제 시 정확한 규칙 마스크를 설정합니다. -1는 모든 개별 색상이 아닌 "모든 색상" 규칙을 제거합니다.

## 반환값

void - 값이 없습니다. var 결과 = 및 확인 =true 없이 별도의 줄에 사용하세요. 이 명령은 로컬 필터를 변경합니다. 항목 수를 반환하지 않으며 서버에 아무 것도 보내지 않습니다.

## 동작

- 숫자 3821와 문자열 "0x0EED"는 하나의 type을 나타냅니다. 존재하지 않는 규칙을 삭제해도 아무 것도 변경되지 않습니다. 목록 자체를 삭제하더라도 선택한 목록의 이름은 유지됩니다. 텅 비게 됩니다.
- 명명된 목록에는 graphic/type + hue 규칙이 포함되어 있고 일반 Ignore에는 특정 serial 규칙이 포함되어 있습니다. 이들은 서로 다른 필터입니다. 검색이 지원되면 결합됩니다. 개체는 계속 표시되고 직접 UseObject/MoveItem에 액세스할 수 있습니다. 이는 Hide 또는 행위 금지가 아닙니다.
- 목록 이름은 대소문자를 구분하지 않습니다. 가장자리 공간이 제거됩니다. 하나의 명명된 목록이 활성화되어 있으며 초기에는 기본값입니다. AddIgnoreList는 자동으로 선택되지 않습니다. SelectIgnoreList("")은 명명된 필터만 비활성화합니다.
- 규칙은 추가된 후에 업로드된 항목을 포함하여 새로운 검색에 적용됩니다. 이미 수신된 배열과 이전 결과 FindCount는 새로운 검색이 이루어질 때까지 다시 계산되지 않습니다. 모든 것을 제외하려는 경우가 아니면 -1,-1 규칙이 있는 목록을 선택하지 마세요.
- 필터는 FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx 및 확장 선택 항목 GetMobiles, GetWorldItems, UseType을 고려합니다. WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true(제공된 경우)는 serial 및 type/hue를 모두 우회합니다. 인수가 없는 전체 열거형 GetContent/GetEquipment, GetWorldItems() 및 동사 FindMobile(human,near,...) 는 이러한 규칙을 사용하지 않습니다.
- GetIgnoreList는 명시적으로 추가된 serial만 반환합니다. 명명된 목록의 행은 이 배열에 포함되지 않습니다. IgnoreReset는 전체 serial 필터를 지우고, IgnoreOff(serial)는 하나의 serial-예외를 제거합니다. 명명된 규칙은 유지됩니다. 인수가 없는 ClearIgnoreList()는 두 보기를 모두 지웁니다.
- 상태는 클라이언트 프로필 스크립트의 일반 상태에 속합니다. 변경 사항은 이 상태의 다른 스크립트에 영향을 미칩니다. 설정은 저장된 스냅샷에 포함됩니다. 규칙을 변경한 후 다른 스크립트는 이미 이전에 찍은 스냅샷으로 검색을 수행할 수 있습니다. 다음 검색에서는 업데이트가 표시됩니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 전체 세트 삭제 - 직접 스크립트

**매개변수와 실행 흐름:**

- 임시만 삭제됩니다. 다른 목록과 Ignore(serial)는 유지됩니다.

```csharp
UO.AddIgnoreList("temporary", 0x0EED);
UO.SelectIgnoreList("temporary");
UO.DeleteIgnoreList("temporary");
var gold = UO.FindType(0x0EED, -1, "ground");
```

### 2. 하나의 type 모든 색상 허용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 두 로브 규칙이 모두 제거되었지만 황금 규칙은 그대로 유지됩니다. 일반 규칙 -1,type-다른 유형이 추가되더라도 자체적으로 제거되지는 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddIgnoreList("sort", 0x1F03, 0);
    UO.AddIgnoreList("sort", 0x1F03, 0x0044);
    UO.AddIgnoreList("sort", 0x0EED);
    UO.DeleteIgnoreList("sort", 0x1F03);
    UO.SelectIgnoreList("sort");
    return null;
}
```

### 3. 정확한 색상 규칙만 제거 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 68 = 0x0044: 숫자 형태는 동일합니다. 염색되지 않은 로브는 제외됩니다. hue=-1와 함께 type에 대한 규칙도 있는 경우 색상 68는 계속 제외됩니다.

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
        UO.AddIgnoreList("robes", 0x1F03, 0);
        UO.AddIgnoreList("robes", 0x1F03, 0x0044);
        UO.DeleteIgnoreList("robes", "0x1F03", 68);
        UO.SelectIgnoreList("robes");
        var robe = UO.FindType(0x1F03, 0x0044, "backpack");
        return null;
    }
}
```
