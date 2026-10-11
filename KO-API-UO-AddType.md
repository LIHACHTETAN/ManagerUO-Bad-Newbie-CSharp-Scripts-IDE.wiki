[Українська](API-UO-AddType) · [Русский](RU-API-UO-AddType) · [English](EN-API-UO-AddType) · [Deutsch](DE-API-UO-AddType) · [Français](FR-API-UO-AddType) · [Italiano](IT-API-UO-AddType) · [Español](ES-API-UO-AddType) · [繁體中文](ZH-TW-API-UO-AddType) · [日本語](JA-API-UO-AddType) · [한국어](KO-API-UO-AddType)

# UO.AddType

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.AddType(object? arg0);
void UO.AddType(object? arg0, object? arg1);
```

항목 또는 본문 그래픽 유형 mobile에 대한 친숙한 이름을 저장합니다. 예를 들어, UO.AddType("bandage", 0x0E21) 뒤에는 각 줄에 숫자 type를 반복하지 않고도 "bandage"라는 이름을 통해 bandages를 검색하거나 사용할 수 있습니다. 이는 이름 설정 → 그래픽 매핑이며, 항목을 생성하거나 특정 항목을 기억하는 것이 아닙니다(ID).

## 매개변수

- `name` - 따옴표로 묶인 필수 문자열 - 유형 이름. 가장자리 공간은 제거되며 대소문자는 중요하지 않습니다. "Bandage"와 "bandage"는 하나의 항목입니다. 빈 문자열, 숫자 이름, 임의의 단어, 문자 | 및 제어 문자는 금지됩니다. 이는 새 변수나 UO 명령이 아닌 매개변수 값입니다. 후속 호출에도 따옴표가 필요합니다.
- `type` - 선택 사항 int 0..65535: 그래픽/type(예: 0x0E21 또는 3617). 10진수/16진수 숫자 또는 이미 저장된 유형의 이름이 포함된 문자열이 허용됩니다. 후자는 현재 번호를 복사하고 이름 간의 연결을 생성하지 않습니다. 0x40001001 형식의 ID, 음수, 분수 및 알 수 없는 이름은 허용되지 않습니다. 인수가 없으면 선택 커서가 나타납니다. 컨테이너 내부를 포함하여 로드된 항목을 클릭하거나 mobile를 클릭합니다. 선택한 개체의 그래픽이 저장됩니다. 지표면과 정적 타일은 적합하지 않습니다.

## 반환값

void - 반환 값이 없습니다. var 결과 = 및 true/1와의 비교 없이 별도의 줄에 작성합니다. 이 명령은 선택한 type, serial 또는 성공 플래그를 반환하지 않습니다. 마우스로 취소하면 이전 항목이 유지됩니다. 이전에 이름이 없으면 정의되지 않은 상태로 유지됩니다. 일반적인 취소 후에 스크립트의 다음 줄이 실행되므로 사용자가 확실히 새 항목을 선택했다고 가정하고 작업을 자동으로 트리거하지 마세요.

## 동작

- AddType(name, type) 형식은 커서나 네트워크 작업 없이 즉시 번호를 저장합니다. 동일한 이름의 반복이 해당 유형을 대체합니다. 잘못된 값은 이전 항목을 파괴하지 않습니다. AddType(이름) 양식이 선택을 기다리고 있습니다. Esc, 커서를 다른 작업으로 바꾸거나 부적절한 대상으로 인해 항목이 변경되지 않고 그대로 유지됩니다. 스크립트를 강제로 중지하면 대기가 중단되고 해당 대기에 속한 커서만 해제됩니다.
- 유형 이름은 AddObject와 별도로 유지됩니다. 동일한 단어가 FindType에서는 type을, UseObject에서는 serial를 나타낼 수 있습니다. AddType("공급", 0x0E21) 자체만으로는 UseObject("공급")이 유효하지 않습니다. 특정 항목의 경우 AddObject/GetSerial를 사용하세요. 항목군 - AddType 및 매개변수 type.
- 이름은 매개변수 type FindType(모든 형식), FindTypeEx, FindTypesArrayEx, FindList, FindNotoriety, GetWorldItems, UseType, UseFromGround, Count, CountGround, CountEx, EquipT, WaitTargetType, WaitTargetGround 및 WaitTargetObjectType. GetMobiles/FindAnyType/WaitTarget 유형의 마스크에서는 |를 통해 이름을 결합할 수 있습니다. 또는 배열; 악명에 대한 규칙은 별도로 유지됩니다. 인간/가까운 단어 및 기타 FindMobile 필터는 재정의되지 않습니다.
- 그래픽만 저장되며 색상, 수량, 컨테이너, 항목 이름, 레이어 또는 속성은 저장되지 않습니다. 색상이 다른 동일한 유형의 두 항목은 검색 시 별도의 색상이 필요합니다. 항목은 항목이 현재 존재하는지, 사용 가능한지 또는 서버가 해당 작업을 허용하는지 확인하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 발견된 금 더미 하나 올리기 - 직접 스크립트

**매개변수와 실행 흐름:**

- gold_stack - 이름; 0x0EED – 그래픽 골드. FindType: -1 - 모든 색상, ground - 지구, 2 - 검색 반경. 문자열 serial 또는 빈 문자열이 반환됩니다.
- MoveItem는 발견된 serial, 전체 스택에 대한 0, 그리고 대상으로 backpack를 받습니다. 이것은 반경 내 모든 스택이 아닌 하나의 스택입니다. 전송 가능 여부와 실제 결과는 서버에 따라 다릅니다. 유형 정의 자체에는 아무것도 포함되지 않습니다.

```csharp
UO.AddType("gold_stack", 0x0EED);
var item = UO.FindType("gold_stack", -1, "ground", 2);
if (Truth(item == ""))
{
    UO.Print("No loaded gold stack within 2 tiles");
    return null;
}
var moved = UO.MoveItem(item, 0, "backpack");
if (Truth(moved == 0))
{
    UO.Print("Move request failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 체력이 낮을 때만 붕대를 사용하세요 - 스크립트 기능

**매개변수와 실행 흐름:**

- 문자열 번호 0x0E21는 int Graphic로 저장됩니다. Life/MaxHP HP 문자를 비교합니다. FindType 배낭에서 반복적으로 색상을 검색합니다. -1 거리에서는 표준 검색 동작을 사용합니다.
- self은 적용 목적이고, FindType 이후의 붕대는 serial로 변수입니다. 아이템을 사용하기 전에 대상의 대기열이 준비됩니다. 스크립트는 사용법을 보내고 처리가 이미 완료되었다고 주장하지 않습니다. 타이머/처리 규칙은 서버에 따라 다릅니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddType("bandage", "0x0E21");
    if (Truth(UO.Life() >= UO.MaxHP()))
    {
        return null;
    }

    var bandage = UO.FindType("bandage", -1, "backpack", -1, true);
    if (Truth(bandage == ""))
    {
        UO.Print("No loaded bandages in backpack");
        return null;
    }

    UO.WaitTargetObject("self");
    UO.UseObject(bandage);
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 도구를 마우스에 할당하고 별도의 절차로 적용 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Main에는 이름만 포함되어 있으므로 커서가 열립니다. 도구 유형은 ID 및 색상이 아닌 저장됩니다. UseSavedTool은 기본 제공 명령이 아닌 일반적인 독립 실행형 절차 C#입니다.
- UseType 배낭에 저장된 모든 색상의 인스턴스를 검색하여 사용합니다. 누락된 경우 int serial 또는 0를 반환합니다. 이름이 정의되지 않은 경우 0의 결과가 아닌 인수 오류입니다. 할당 해제 후 Main은 UseSavedTool를 호출하지 않습니다.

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
        UO.AddType("my_tool");
        return null;
    }

    void UseSavedTool()
    {
        var used = UO.UseType("my_tool", -1, "backpack");
        if (Truth(used == 0))
        {
            UO.Print("No matching loaded tool in backpack");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
