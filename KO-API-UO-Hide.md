[Українська](API-UO-Hide) · [Русский](RU-API-UO-Hide) · [English](EN-API-UO-Hide) · [Deutsch](DE-API-UO-Hide) · [Français](FR-API-UO-Hide) · [Italiano](IT-API-UO-Hide) · [Español](ES-API-UO-Hide) · [繁體中文](ZH-TW-API-UO-Hide) · [日本語](JA-API-UO-Hide) · [한국어](KO-API-UO-Hide)

# UO.Hide

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.Hide();
void UO.Hide(object? arg0);
```

ClassicUO 화면에서 로드된 아이템이나 기타 캐릭터를 제거합니다. 간섭하는 물체를 제거하는 데 도움이 됩니다. 컨테이너 내부의 아이템 및 무역, 종이 인형에 장착된 아이템 및 작은 장비 슬롯과 함께 작동합니다.

## 매개변수

- `serial` — 숫자 serial 또는 16진수/10진수 문자열. 이것은 type가 아닙니다. 명명된 개체의 경우 먼저 GetSerial(이름)을 통해 숫자 문자열을 얻습니다. 인수가 없으면 로컬 대상이 나타납니다.

## 반환값

void - 반환 값이 없습니다. 결과는 serial, graphic/type, 수량 또는 true/false로 할당될 수 없습니다. 정보는 스크립트로 반환되지 않고 인터페이스/로그로 출력됩니다.

## 동작

- Hide()는 로컬 십자선을 열고 즉시 제어권을 스크립트로 반환합니다. 종이인형에 있는 아이템, 열린 컨테이너에 있는 아이템, 세계에 있는 아이템을 클릭하세요. Esc는 선택을 취소합니다.
- Hide(serial)는 알려진 로드된 객체에 즉시 작동합니다. graphic/type 대신 특정 스택/항목의 serial를 전달하세요. 선택한 스택은 양에 관계없이 완전히 숨겨집니다.
- 항목은 컨테이너에 남아 있습니다. 수량, 소유자, 콘텐츠 및 서버 상태는 변경되지 않습니다. FindType/GetContent에서는 아직 찾을 수 있습니다. 숨기기는 검색 필터, 이월, 삭제, 숨기기 스킬 또는 서버 측 투명화가 아닙니다.
- 일반 컨테이너, 거래 창 및 전리품 그리드는 숨겨진 아이템을 그리지 않으며 클릭/드래그를 허용하지 않습니다. 동일한 로드된 개체가 사용 중인 동안 창이 다시 작성되고 다시 열릴 때 플래그가 유지됩니다.
- 장착한 아이템은 종이인형, 작은 슬롯, 캐릭터 이미지에서 사라집니다. 장착된 상태로 유지됩니다. 서버의 레이어, 갑옷 및 상태는 변경되지 않습니다. 숨겨진 가운이 더 이상 속옷과 겹치지 않습니다. 관리자의 캐릭터 이미지는 동일한 플래그를 사용하여 업데이트됩니다. 실제 장비 목록은 계속 사용 가능합니다.
- Hide는 자신의 캐릭터, 토지, 정적을 숨기지 않습니다. 존재하지 않는 serial는 메시지를 제공합니다. 가방 자체를 숨겨도 이미 열려 있는 콘텐츠 창은 닫히지 않으며, 포함된 각 항목이 자동으로 숨겨지지도 않습니다.
- 현재 API에는 별도의 숨기기 해제 명령이 없습니다. 숨기는 것은 로드된 객체 인스턴스에 속합니다. 클라이언트 세계에서 이를 제거하고 다시 로드하면(예: 다시 연결할 때) 플래그가 재설정됩니다. 단순히 상자를 닫거나 여는 것만으로는 아이템 반환이 보장되지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 열린 상자에 항목 숨기기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 매개변수가 없습니다. 클릭하면 선택한 항목만 사라집니다. 서버에 있는 상자의 내용은 변경되지 않습니다.

```csharp
UO.Hide();
UO.Print("Select an item to hide locally");
```

### 2. 배낭에서 발견된 스택 숨기기 - 스크립트 기능

**매개변수와 실행 흐름:**

- Hide은 검색결과의 ID를 받지만 0x0EED는 받지 않습니다. 결과가 없으면 호출이 실행되지 않습니다. Hide의 단위는 true/false와 비교할 수 없습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item == ""))
    {
        UO.Print("No loaded matching item");
        return null;
    }

    UO.Hide(item);
    UO.Print("Stack amount: " + Convert.ToString(UO.GetQuantity(item)));
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 저장된 개체에서 특정 항목 숨기기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 명명된 객체는 먼저 GetSerial를 통해 해결됩니다. Exists을 확인하는 것은 성공적인 숨김이나 전송 가능 여부가 아니라 메모리에 존재함을 의미합니다.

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
        var item = UO.GetSerial("decoration");
        if (Truth(UO.Exists(item)) && Truth(item != UO.GetSerial("self")))
        {
            UO.Hide(item);
        }
        else
        {
            UO.Print("Select a loaded object other than self");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. 이미지에서 가운을 제거하고 그대로 둡니다 - 직접 스크립트

**매개변수와 실행 흐름:**

- 22는 serial 또는 type가 아닌 레이어 번호입니다. 먼저 ObjAtLayer가 serial를 받은 다음 Hide가 특정 사물의 이미지를 숨깁니다. 항목의 제거 및 전송은 수행되지 않습니다. Paperdoll을 다시 열어도 숨김이 해제되지는 않습니다.

```csharp
var robe = UO.ObjAtLayer(22);
if (Truth(robe == 0))
{
    UO.Print("No robe equipped");
    return null;
}
UO.Hide(robe);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
