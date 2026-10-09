# UO.EquipT

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

배낭에서 지정된 graphic/type의 아이템을 찾아 지정된 캐릭터 레이어에 올려놓으려고 합니다. 예를 들어 저장된 serial 없이 단검을 장착할 수 있습니다. 팀에서는 캐릭터의 신체를 선택하지 않습니다. 0x0190/0x0191는 여기서 적합한 무기의 예가 아닙니다.

## 레이어 이름 및 번호

| 번호 | 유효한 문자열 이름 |
| ---: | --- |
| 0 | `Invalid` |
| 1 | `Rhand`, `RightHand`, `OneHanded` |
| 2 | `Lhand`, `LeftHand`, `TwoHanded` |
| 3 | `Shoes` |
| 4 | `Pants` |
| 5 | `Shirt` |
| 6 | `Hat`, `Helmet` |
| 7 | `Gloves` |
| 8 | `Ring` |
| 9 | `Talisman` |
| 10 | `Neck`, `Necklace` |
| 11 | `Hair` |
| 12 | `Waist` |
| 13 | `Torso` |
| 14 | `Brace`, `Bracelet` |
| 15 | `Face` |
| 16 | `Beard` |
| 17 | `Tunic` |
| 18 | `Ear`, `Earrings` |
| 19 | `Arms` |
| 20 | `Cloak` |
| 21 | `Bpack`, `Backpack`, `BackpackLayer` |
| 22 | `Robe` |
| 23 | `Skirt` |
| 24 | `Legs` |
| 25 | `Mount` |
| 26 | `Rstk`, `ShopBuyRestock` |
| 27 | `NRstk`, `ShopBuy` |
| 28 | `Sell`, `ShopSell` |
| 29 | `Bank` |

인식 가능한 이름이 어떤 아이템을 착용하기에 적합한 레이어를 만들지는 않습니다. Invalid(0)가 거부되었습니다. 탄창, 은행, 머리카락 및 마운트 레이어는 일반 무기 슬롯이 아닙니다. 아이템을 장착하려면 적절한 데이터 wearable/layer가 있어야 합니다.

## 정확한 구문

```text
UO.EquipT(layer:Any, type:Any) -> Unit
UO.EquipT(layer:Integer, type:Integer) -> Integer
```

## 매개변수

- `layer` — 장비 레이어. 라인 "Rhand" - 오른손(1), "Lhand" - 왼손(2); 숫자도 허용됩니다. 인식된 모든 이름은 레이어 테이블에 나열됩니다. 문자열 "1"는 숫자 1를 대체하지 않습니다. 알 수 없는 문자열 이름으로 인해 오류가 발생합니다. 사물 자체의 실제 레이어를 선택합니다. 명령은 유효한 슬롯을 변경하지 않습니다.
- `type` — graphic 항목 하나(예: 0x0F51) - 단검. 이것은 특정 사물의 serial도 아니고 신체 mobile의 graphic도 아닙니다. 숫자 또는 숫자 hex 문자열입니다. 색상이 지정되지 않았습니다. hue가 검색됩니다. 검색에는 배낭의 로드된 하위 컨테이너가 반복적으로 포함됩니다. 여기에서 wildcard와 같은 -1/0xFFFF 검색은 무기 선택에 사실상 쓸모가 없습니다. 레이어와 일치하지 않을 수 있는 첫 번째 항목이 선택됩니다.

## 반환값

결과는 인수 유형에 따라 다릅니다. 두 개의 정확한 Integer(예: 1, 0x0F51)는 Equipt 형식을 선택하고 클라이언트가 장착 작업을 수락한 경우 Integer 1/TRUE를 반환하고, 그렇지 않으면 0/FALSE를 반환합니다. 문자열 layer 또는 type는 Unit 결과와 함께 일반 형식 EquipT를 사용합니다. 값 없음, 호출을 변수에 할당하지 마십시오. 명령의 대소문자는 형식을 변경하지 않습니다. 서버 확인을 기다리는 양식은 없습니다. 이미 착용하고 있는 아이템은 ObjAtLayer, GetType를 통해 확인할 수 있습니다.

## 동작

- 두 인수가 모두 필요합니다. 먼저, FindType는 배낭에서 아이템을 찾은 다음, Equip는 그 아이템의 적합성을 확인합니다. 검색은 전체 결과 FindItem/FindCount/GetFoundItems를 업데이트합니다. 일치하는 항목이 여러 개인 경우 검색에 적합한 첫 번째 항목이 선택됩니다. 품질이나 hue, 명칭에 따른 별도의 선택은 없습니다.
- 클라이언트는 wearable 플래그, 사물의 실제 레이어(1..29) 및 이를 들어 올리는 능력을 확인합니다. 항목을 로드해야 합니다. 서버는 착용 허용 여부를 추가로 결정합니다. 수락된 로컬 요청이 성공을 증명하지는 않습니다.
- 항목이 없으면 Unit 양식에 No item found 메시지가 표시됩니다. 숫자 형식은 0를 반환합니다. 색상/serial별로 특정 항목을 선택해야 하는 경우에는 FindType와 Equip를 별도로 사용하세요. [UO.Equip](API-UO-Equip-ko)는 발견된 아이템의 ID를 받아들입니다.
- 응답을 기다리는 동안 동시에 다른 항목 전송을 시작하지 마십시오. 동작을 끝없이 반복하기보다는 레이어의 변화를 확인해보세요.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. EquipT

일반 형식은 type를 변환하고 이를 backpack로 조회한 다음 이름/번호를 layer로 변환합니다.

통화는 Unit로 종료됩니다. 결과 bridge.Equip는 스크립트에 전달되지 않습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `EquipT`.

#### 2. ExecuteLegacyManualAlias

Integer/Integer 형식은 동일한 검색을 수행하고 결과 bridge.Equip를 반환합니다.

항목 없음 - 0; 발견된 serial 자체는 이 명령의 결과가 아닙니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 3. Equip

wearable, 아이템 레이어를 확인한 후 장비를 픽업하여 보냅니다.

1는 확인된 서버 응답이 아니라 허용된 로컬 작업을 의미합니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Equip`.

다음은 대기 시간이 제한된 완전한 사용자 정의 기능입니다. 이는 별도의 내장 명령이 아닌 예제 스크립트입니다.


## 예제

### 레이어 문자열 이름으로 단검 장착

```vb
SUB Main()
    IF UO.Connected() THEN
        # Rhand - 레이어 1. 0x0F51 - 배낭에 있는 graphic 단검.
        # 문자열 형식은 Unit: call을 별도의 줄로 반환합니다.
        UO.EquipT("Rhand", 0x0F51)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- Rhand 라인은 오른쪽 레이어를 선택합니다. 단검은 짐을 실은 배낭에 넣어 접근할 수 있어야 합니다. 모든 색상; 인수의 수는 항상 2입니다.

### 번호 양식 오류 처리

```vb
SUB Main()
    # 두 인수 Integer: 결과 1/0를 사용할 수 있습니다.
    VAR accepted = UO.Equipt(1, 0x0F51)
    IF accepted = FALSE THEN
        UO.Print("Dagger equip request was not accepted")
        RETURN
    END IF
    # 서버는 나중에 확인 메시지를 보낼 수도 있습니다.
    WAIT(300)
    VAR worn = UO.ObjAtLayer(1)
    IF worn <> 0 AndAlso UO.GetType(worn) = 0x0F51 THEN
        UO.AddObject("equipped_dagger", worn)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 1 - 레이어, 0x0F51 - type. FALSE는 결과의 숫자 형식에 대해서만 0와 동일합니다. 300 ms - 예를 잠시 기다립니다. 이후에 아무것도 없다고 해서 확실한 서버 오류가 입증되지는 않습니다.

### 전체 기능: 원하는 type를 착용하고 기다립니다.

```vb
FUNCTION EnsureDagger(timeoutMs)
    VAR worn = UO.ObjAtLayer(1)
    IF worn <> 0 AndAlso UO.GetType(worn) = 0x0F51 THEN
        RETURN TRUE
    END IF
    IF NOT UO.Equipt(1, 0x0F51) THEN
        RETURN FALSE
    END IF
    VAR started = Now()
    WHILE Now() - started < timeoutMs
        WAIT(50)
        worn = UO.ObjAtLayer(1)
        IF worn <> 0 AndAlso UO.GetType(worn) = 0x0F51 THEN
            RETURN TRUE
        END IF
    WEND
    RETURN FALSE
END FUNCTION

SUB Main()
    # timeoutMs=2000는 최대 대기 시간을 밀리초 단위로 설정합니다. 50 ms마다 확인하면 재장비가 전송되지 않습니다. 이 사용자 정의 함수의 TRUE는 클라이언트가 이미 레이어에서 원하는 type를 보고 있음을 의미합니다. 이는 Equipt가 요청을 수락하여 반환하는 것보다 더 강력한 확인입니다.
    IF UO.Connected() AndAlso NOT EnsureDagger(2000) THEN
        UO.Print("Dagger was not confirmed within the timeout")
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- timeoutMs=2000는 최대 대기 시간을 밀리초 단위로 설정합니다. 50 ms마다 확인하면 재장비가 전송되지 않습니다. 이 사용자 정의 함수의 TRUE는 클라이언트가 이미 레이어에서 원하는 type를 보고 있음을 의미합니다. 이는 Equipt가 요청을 수락하여 반환하는 것보다 더 강력한 확인입니다.

---

[ru](API-UO-EquipT) · [en](API-UO-EquipT-en) · [uk](API-UO-EquipT-uk) · [de](API-UO-EquipT-de) · [fr](API-UO-EquipT-fr) · [it](API-UO-EquipT-it) · [es](API-UO-EquipT-es) · [zh-tw](API-UO-EquipT-zh-tw) · [ja](API-UO-EquipT-ja) · [ko](API-UO-EquipT-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
