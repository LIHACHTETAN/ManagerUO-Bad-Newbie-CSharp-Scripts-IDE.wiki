# UO.ObjAtLayerEx

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

지정된 로드된 캐릭터에 대해 지정된 레이어의 항목/컨테이너를 읽습니다.

## 정확한 구문

```text
UO.ObjAtLayerEx(LayerType:Any, PlayerID:Any) -> Integer
```

## 매개변수

- `LayerType` — 수치 레이어 번호 1..29. 26 또는 "0x1A"와 같은 정수 또는 숫자 문자열을 허용합니다. 여기서 문자열 이름 Rhand/ShopBuyRestock 및 bare 레이어 상수는 숫자로 변환되지 않습니다. 숫자를 사용하세요.
- `PlayerID` — Serial 문자/mobile, 숫자, hex 문자열 또는 "self"/"lasttarget"와 같은 확인 가능한 개체 이름입니다. 아이템의 Graphic/type 또는 용기 자체의 ID는 ​​적합하지 않습니다.

## 반환값

Integer: 레이어에 있는 항목/컨테이너의 serial 또는 레이어가 비어 있거나 알 수 없거나 번호가 유효하지 않거나 로드된 Mobile가 없는 경우 0입니다. 이것은 Boolean 또는 레이어 번호가 아닙니다.

## 동작

- 읽기는 target, 구매, 컨테이너 열기 및 네트워크 요청 없이 로컬입니다.
- 1..29 범위가 확인됩니다. 부적절한 문자열 매개변수를 변환하면 오류가 발생할 수 있습니다. 숫자 대신 임의의 레이어 이름을 전달하면 안 됩니다.
- 문자열 레이어 이름을 가진 자신의 캐릭터의 경우 별도의 UO.ObjAtLayer를 사용할 수 있습니다. layer를 정적 인덱스 또는 검프 좌표인 world Z와 혼동하지 마십시오.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

로컬 Arg를 통해 PlayerID 및 숫자 LayerType를 확인합니다.

이는 ConvertLayer가 아닌 일반 숫자 변환기/serial입니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. ObjAtLayerEx

게임 스트림에서는 1..29 레이어를 확인하고 ID로 Mobile를 검색합니다. FindItemByLayer는 이 mobile의 슬롯을 읽습니다.

슬롯에서 serial를 반환하고, 그렇지 않으면 0를 반환합니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ObjAtLayerEx`.

예제에서는 다양한 저장 레이어와 누락된 결과의 안전한 처리를 보여줍니다.


## 예제

### 상점 컨테이너를 받고 아이템 목록을 작성하세요.

```vb
SUB Main()
    # ShopBuyRestock: vendor layer 26 (0x1A). 그는 스스로 아무것도 사지 않습니다.
    # lasttarget에는 선택한 NPC 판매자의 ID가 포함되어야 합니다.
    VAR vendor = lasttarget
    IF vendor = 0 THEN
        UO.Print("Vendor not selected")
        RETURN
    END IF

    # ShopBuyRestock 문자열이 아닌 숫자 숫자가 ObjAtLayerEx로 전송됩니다.
    VAR shop = UO.ObjAtLayerEx(26, vendor)
    IF shop = 0 THEN
        UO.Print("ShopBuyRestock container is not loaded")
        RETURN
    END IF
    UO.Print("Shop container ID: " + CStr(shop))

    # 직접 로드된 콘텐츠만 해당됩니다. 중첩에는 비용이 들지 않습니다.
    VAR items = UO.GetContent(shop)
    VAR i = 0
    WHILE i < GetArrayLength(items)
        VAR item = items[i]
        UO.Print(UO.GetName(item) + " | ID: " + CStr(item))
        UO.Print("Graphic: " + CStr(UO.GetType(item)))
        i = i + 1
    WEND
    UO.Print("Loaded entries: " + CStr(GetArrayLength(items)))
END SUB
```

**매개변수 및 실행 설명:**

- LayerType=26; PlayerID=vendor; shop - serial 컨테이너. GetContent의 경우 레이어 번호가 아닌 shop가 전송됩니다.
- 배열은 0에서 길이에서 1를 뺀 길이까지 인덱싱됩니다. 각 요소는 serial입니다. 빈 배열은 로드된 직접 요소가 없음을 의미합니다. 구매가 완료되지 않았습니다.

### 원하는 graphic의 제품을 선택하고 단위를 계산합니다.

```vb
SUB Main()
    VAR vendor = lasttarget
    IF vendor = 0 THEN
        UO.Print("Vendor not selected")
        RETURN
    END IF
    VAR shop = UO.ObjAtLayerEx(26, vendor)
    IF shop = 0 THEN
        UO.Print("Shop layer is not loaded")
        RETURN
    END IF
    # 데모 graphic 패브릭. 필요한 graphic/type를 대체하십시오.
    VAR wantedType = 0x1766
    VAR stacks = 0
    VAR units = 0
    VAR items = UO.GetContent(shop)
    VAR i = 0
    WHILE i < GetArrayLength(items)
        VAR item = items[i]
        IF UO.GetType(item) = wantedType THEN
            stacks = stacks + 1
            # GetQuantity는 특정 스택의 장치 수를 읽습니다.
            units = units + UO.GetQuantity(item)
        END IF
        i = i + 1
    WEND
    UO.Print("Stacks: " + CStr(stacks) + " | Units: " + CStr(units))
END SUB
```

**매개변수 및 실행 설명:**

- wantedType는 graphic이고, item는 별도 품목의 ID입니다. stacks는 레코드/스택을 계산합니다. units는 수량을 추가합니다.
- 이는 향후 구매 시 보장되는 잔액이 아니라 이미 받은 수량을 읽는 것입니다. 여기에는 지정된 가격이 없습니다.

### 전체 절차를 통해 3개의 저장소 레이어를 비교합니다.

```vb
SUB Main()
    VAR vendor = lasttarget
    IF vendor = 0 THEN
        UO.Print("Vendor not selected")
        RETURN
    END IF
    # 각 레이어는 별도로 읽혀집니다. 아래 이름은 서명이고 숫자는 매개변수 API입니다.
    ShowVendorLayer(vendor, 26, "ShopBuyRestock / Rstk")
    ShowVendorLayer(vendor, 27, "ShopBuy / NRstk")
    ShowVendorLayer(vendor, 28, "ShopSell / Sell")
END SUB

SUB ShowVendorLayer(vendor, layerNumber, caption)
    VAR container = UO.ObjAtLayerEx(layerNumber, vendor)
    IF container = 0 THEN
        UO.Print(caption + ": not loaded")
        RETURN
    END IF
    VAR items = UO.GetContent(container)
    UO.Print(caption + " | Container ID: " + CStr(container))
    UO.Print("Loaded entries: " + CStr(GetArrayLength(items)))
END SUB
```

**매개변수 및 실행 설명:**

- ShowVendorLayer 전체가 선언되었습니다. vendor - ID NPC, layerNumber - 26/27/28, caption - 서명만 가능합니다.
- 컨테이너가 클라이언트에 알려지지 않았을 수 있습니다. 0는 GetContent 이전에 확인됩니다. 명시적인 GetContent(0)는 지상에 있는 항목을 요청하는 것을 의미하며 여기서는 필요하지 않습니다.

---

[ru](API-UO-ObjAtLayerEx) · [en](API-UO-ObjAtLayerEx-en) · [uk](API-UO-ObjAtLayerEx-uk) · [de](API-UO-ObjAtLayerEx-de) · [fr](API-UO-ObjAtLayerEx-fr) · [it](API-UO-ObjAtLayerEx-it) · [es](API-UO-ObjAtLayerEx-es) · [zh-tw](API-UO-ObjAtLayerEx-zh-tw) · [ja](API-UO-ObjAtLayerEx-ja) · [ko](API-UO-ObjAtLayerEx-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
