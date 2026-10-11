[Українська](API-UO-ObjAtLayer) · [Русский](RU-API-UO-ObjAtLayer) · [English](EN-API-UO-ObjAtLayer) · [Deutsch](DE-API-UO-ObjAtLayer) · [Français](FR-API-UO-ObjAtLayer) · [Italiano](IT-API-UO-ObjAtLayer) · [Español](ES-API-UO-ObjAtLayer) · [繁體中文](ZH-TW-API-UO-ObjAtLayer) · [日本語](JA-API-UO-ObjAtLayer) · [한국어](KO-API-UO-ObjAtLayer)

# UO.ObjAtLayer

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.ObjAtLayer(object? arg0);
```

자신의 캐릭터 장비 중 지정된 레이어에 있는 아이템을 찾습니다.

## 매개변수

- `layer` — 하나의 필수 인수: 레이어 번호 1..29 또는 아래 목록의 문자열 이름. 숫자 0 및 이름 Invalid는 0를 제공합니다. 이름의 대소문자 및 후행 공백은 무시됩니다. 알 수 없는 문자열 이름으로 인해 스크립트 오류가 발생합니다. 숫자 문자열 "1"은 숫자 1를 대체하지 않습니다.
- `LayerType` — 하나의 필수 인수: 레이어 번호 1..29 또는 아래 목록의 문자열 이름. 숫자 0 및 이름 Invalid는 0를 제공합니다. 이름의 대소문자 및 후행 공백은 무시됩니다. 알 수 없는 문자열 이름으로 인해 스크립트 오류가 발생합니다. 숫자 문자열 "1"은 숫자 1를 대체하지 않습니다.

## 반환값

숫자 형식은 항목의 경우 int - serial를 반환하고, 비어 있거나 유효하지 않은 레이어의 경우 0를 반환합니다. 항목이 발견되면 문자열 형식은 "0x40001001" 형식의 string를 반환하고, 그렇지 않으면 int 0를 반환합니다. 이는 레이어 번호, graphic/type 또는 수량이 아닌 항목의 ID입니다. 메타데이터 object? 문자열 형식은 두 가지 가능한 결과 유형을 반영합니다.

## 동작

- 로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동할 필요도 없습니다.
- 결과는 읽는 순간을 가리킨다. UO.Wait 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.
- 장비 데이터 self를 확인합니다. 팀에서는 가방을 개봉하거나, 물품을 올려 놓거나, 검사 요청을 보내지 않습니다.
- 1..29 외부의 숫자는 모듈로 변환 없이 0 256를 제공합니다. 예를 들어 257는 오른손을 선택할 수 없습니다.
- 지원되는 모든 숫자 레이어 및 문자열 이름:
- 1 OneHanded/Rhand/RightHand; 2 TwoHanded/Lhand/LeftHand; 3 Shoes; 4 Pants; 5 Shirt; 6 Helmet/Hat; 7 Gloves; 8 Ring; 9 Talisman; 10 Necklace/Neck.
- 11 Hair; 12 Waist; 13 Torso; 14 Bracelet/Brace; 15 Face; 16 Beard; 17 Tunic; 18 Earrings/Ear; 19 Arms; 20 Cloak.
- 21 Backpack/Bpack/BackpackLayer; 22 Robe; 23 Skirt; 24 Legs; 25 Mount; 26 ShopBuyRestock/Rstk; 27 ShopBuy/NRstk; 28 ShopSell/Sell; 29 Bank.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 레이어 이름별로 오른쪽에 있는 항목 - 직접 스크립트

**매개변수와 실행 흐름:**

- Rhand는 레이어 1를 선택합니다. 성공하면 hand는 16진수 문자열입니다. 없는 경우 숫자 0.
- Convert.ToString를 사용하면 두 가지 가능한 유형을 모두 출력할 수 있습니다. 결과는 무기의 graphic로 간주할 수 없습니다.

```csharp
object? hand = UO.ObjAtLayer("Rhand");
if (hand is string serial)
{
    UO.Print("Right hand serial: " + serial);
}
else
{
    UO.Print("Right hand is empty or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 번호 레이어 및 항목 속성 - 스크립트 기능

**매개변수와 실행 흐름:**

- 숫자 2는 TwoHanded를 선택합니다. 이 양식은 항상 int를 반환합니다.
- Exists는 항목의 속성을 읽을 수 있는지 확인합니다. GetGraphic는 별도의 type를 반환합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.ObjAtLayer(2);
    if (Truth(UO.Exists(item)))
    {
        UO.Print("Two-handed layer serial: " + Convert.ToString(item));
        UO.Print("Graphic: " + UO.GetGraphic(item));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 배낭을 가져오고 잘못된 레이어가 있는지 확인하세요 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 21—레이어 Backpack; 결과적으로 장비를 적재하기 전에는 0가 가능합니다.
- 257는 목록 외부에 있으며 항상 0을 제공합니다. 이는 1 레이어에 대한 대체 지정이 아닙니다.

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
        var bag = UO.ObjAtLayer(21);
        var invalid = UO.ObjAtLayer(257);
        UO.Print("Backpack serial: " + Convert.ToString(bag));
        UO.Print("Invalid layer: " + Convert.ToString(invalid));
        return null;
    }
}
```
