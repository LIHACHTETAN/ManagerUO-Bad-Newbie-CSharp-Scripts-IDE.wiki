[Українська](API-UO-ObjAtLayerEx) · [Русский](RU-API-UO-ObjAtLayerEx) · [English](EN-API-UO-ObjAtLayerEx) · [Deutsch](DE-API-UO-ObjAtLayerEx) · [Français](FR-API-UO-ObjAtLayerEx) · [Italiano](IT-API-UO-ObjAtLayerEx) · [Español](ES-API-UO-ObjAtLayerEx) · [繁體中文](ZH-TW-API-UO-ObjAtLayerEx) · [日本語](JA-API-UO-ObjAtLayerEx) · [한국어](KO-API-UO-ObjAtLayerEx)

# UO.ObjAtLayerEx

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.ObjAtLayerEx(object? arg0, object? arg1);
```

지정된 로드된 캐릭터에 대해 지정된 레이어의 항목/컨테이너를 읽습니다.

## 매개변수

- `LayerType` — 레이어의 숫자 번호 1..29. 26 또는 "0x1A"와 같은 정수 또는 숫자 문자열을 허용합니다. 문자열 이름 Rhand/ShopBuyRestock 및 베어 레이어 상수는 여기서 숫자로 변환되지 않습니다. 숫자를 사용하세요.
- `PlayerID` — 문자 일련/mobile, 숫자, 16진수 문자열 또는 "self"/"lasttarget"와 같은 확인 가능한 개체 이름입니다. 아이템의 그래픽/type 또는 용기 자체의 ID는 적합하지 않습니다.

## 반환값

int: 레이어에 있는 항목/컨테이너의 serial 또는 0 레이어가 비어 있거나 알 수 없는 경우 번호가 유효하지 않거나 로드된 모바일이 없습니다. 이는 bool 또는 레이어 번호가 아닙니다.

## 동작

- 읽기는 대상, 구매, 컨테이너 개봉 및 네트워크 요청 없이 로컬입니다.
- 1..29 범위가 확인됩니다. 부적절한 문자열 매개변수를 변환하면 오류가 발생할 수 있습니다. 숫자 대신 임의의 레이어 이름을 전달하면 안 됩니다.
- 문자열 레이어 이름이 있는 사용자 정의 문자에는 별도의 UO.ObjAtLayer을 사용할 수 있습니다. 레이어를 정적 인덱스 또는 검프 좌표인 world Z와 혼동하지 마세요.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 스토어 컨테이너 수신 및 제품 나열 - 직접 스크립트

**매개변수와 실행 흐름:**

- LayerType=26; 플레이어ID=공급업체; 상점 — serial 컨테이너. GetContent의 경우 레이어 번호가 아닌 상점이 전달됩니다.
- 배열은 0부터 길이에서 1를 뺀 길이까지 인덱싱됩니다. 각 요소는 serial입니다. 빈 배열은 로드된 직접 요소가 없음을 의미합니다. 구매가 완료되지 않았습니다.

```csharp
var vendor = UO.GetSerial("lasttarget");
if (Truth(vendor == "0x00000000"))
{
    UO.Print("Vendor not selected");
    return null;
}
var shop = UO.ObjAtLayerEx(26, vendor);
if (Truth(shop == 0))
{
    UO.Print("ShopBuyRestock container is not loaded");
    return null;
}
UO.Print("Shop container ID: " + Convert.ToString(shop));
var items = UO.GetContent(shop);
var i = 0;
while (Truth(i < ArrayLength(items)))
{
    var item = items[i];
    UO.Print(UO.GetName(item) + " | ID: " + Convert.ToString(item));
    UO.Print("Graphic: " + Convert.ToString(UO.GetType(item)));
    i = i + 1;
}
UO.Print("Loaded entries: " + Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 원하는 graphic 상품을 선택하고 수량계산 - 스크립트 기능

**매개변수와 실행 흐름:**

- wantedType는 graphic이고, 아이템은 개별 아이템의 ID입니다. 스택은 레코드/스택 수를 계산합니다. 단위는 숫자를 추가합니다.
- 이는 향후 구매 시 보장되는 잔액이 아니라 이미 받은 수량을 읽는 것입니다. 여기에는 지정된 가격이 없습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var vendor = UO.GetSerial("lasttarget");
    if (Truth(vendor == "0x00000000"))
    {
        UO.Print("Vendor not selected");
        return null;
    }

    var shop = UO.ObjAtLayerEx(26, vendor);
    if (Truth(shop == 0))
    {
        UO.Print("Shop layer is not loaded");
        return null;
    }

    var wantedType = 0x1766;
    var stacks = 0;
    var units = 0;
    var items = UO.GetContent(shop);
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        var item = items[i];
        if (Truth(UO.GetType(item) == wantedType))
        {
            stacks = stacks + 1;
            units = units + UO.GetQuantity(item);
        }

        i = i + 1;
    }

    UO.Print("Stacks: " + Convert.ToString(stacks) + " | Units: " + Convert.ToString(units));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 전체 절차를 통해 3개의 스토어 레이어 비교 - 스크립트 클래스

**매개변수와 실행 흐름:**

- ShowVendorLayer 전체가 선언됩니다. 공급업체 - ID NPC, layerNumber - 26/27/28, 캡션 - 서명만 가능합니다.
- 컨테이너가 클라이언트에 알려지지 않았을 수 있습니다. 0는 GetContent 이전에 확인됩니다. 명시적인 GetContent(0)은 지상에 있는 항목을 요청하는 것을 의미하지만 여기서는 필요하지 않습니다.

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
        var vendor = UO.GetSerial("lasttarget");
        if (Truth(vendor == "0x00000000"))
        {
            UO.Print("Vendor not selected");
            return null;
        }

        ShowVendorLayer(vendor, 26, "ShopBuyRestock / Rstk");
        ShowVendorLayer(vendor, 27, "ShopBuy / NRstk");
        ShowVendorLayer(vendor, 28, "ShopSell / Sell");
        return null;
    }

    void ShowVendorLayer(dynamic vendor, dynamic layerNumber, dynamic caption)
    {
        var container = UO.ObjAtLayerEx(layerNumber, vendor);
        if (Truth(container == 0))
        {
            UO.Print(caption + ": not loaded");
            return;
        }

        var items = UO.GetContent(container);
        UO.Print(caption + " | Container ID: " + Convert.ToString(container));
        UO.Print("Loaded entries: " + Convert.ToString(ArrayLength(items)));
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
