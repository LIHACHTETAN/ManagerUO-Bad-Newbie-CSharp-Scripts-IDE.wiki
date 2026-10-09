# UO.Buy

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

현재 프로필 Bad Newbie의 기본 목록 Default에서 자동 구매 규칙을 생성, 업데이트 또는 삭제합니다. 이 명령은 NPC 판매자 제안의 향후 처리를 구성합니다. 그녀 자신은 buy/sell를 발음하지 않고 상점을 열지도 않으며 거래를 확인하지도 않습니다. 전체 절차: [스토어 목록](Shop-Lists).

## 정확한 구문

```text
UO.Buy(type:Any) -> Unit
UO.Buy(type:Any, color:Any) -> Unit
UO.Buy(type:Any, color:Any, quantity:Any) -> Unit
UO.Buy(type:Any, color:Any, quantity:Any, maxPrice:Any) -> Unit
UO.Buy(type:Any, color:Any, quantity:Any, maxPrice:Any, name:Any) -> Unit
```

## 매개변수

- `type` — Graphic 제품 0..65535: 예: 0x0F7A - Black Pearl, 0x0F51 - 단검. 이는 serial 공급업체/아이템 또는 body 캐릭터가 아닙니다. 음수 또는 65535보다 큰 숫자는 거부됩니다. 여기서 0xFFFF는 특정 graphic이며, 모든 제품의 마스크는 아닙니다.
- `color` — 제품의 Hue: 음수 또는 0xFFFF - 모두; 0 - 도색되지 않은 품목만 해당됩니다. 정확한 hue를 얻으려면 0..65534를 사용하세요. 이 범위를 벗어나는 색상을 사용하지 마십시오. 양수 값은 ushort로 변환됩니다. 기본 -1.
- `quantity` — 스택 수나 원하는 배낭 잔액이 아닌 한 매장 제안당 상품 UNITS 수입니다. 양수는 65535로 제한됩니다. 0/negative는 Default에서 일치 규칙 type+color를 제거합니다. 그것은 “전체 수량”이 아닙니다. 기본 1.
- `maxPrice` — 전체 거래가 아닌 한 단위의 최대 가격입니다. 0/negative - 가격 상한선이 없습니다. 플러스 한도보다 비싼 제품은 통과가 허용됩니다. 가격은 서버에서 거래되거나 변경되지 않습니다. 기본값은 0입니다.
- `name` — PRODUCT 이름의 하위 문자열이며 대소문자를 구분하지 않습니다. 가장자리 공백이 제거되고 빈 줄 - 필터가 없습니다. 이는 판매자의 이름이나 목록의 이름이 아닙니다. 예를 들어, "Black Pearl"는 서버가 정확히 그러한 이름을 보낸 경우 매장 위치의 텍스트를 확인합니다. 기본값은 빈 문자열입니다.

## 반환값

Unit - 값이 없습니다. VAR result = 및 IF 없이 별도의 회선으로 호출합니다. 통화 종료는 성공적인 거래가 아닌 설정 종료를 의미합니다. 프로필이 없거나 잘못된 graphic가 있는 경우 규칙이 생성되지 않습니다. 오류에 대한 수치 결과가 없습니다. 백팩 내용, 골드, 서버 응답을 통해 실제 거래를 확인해보세요.

## 동작

- Buy는 1에서 5 인수를 허용합니다. 오른쪽 color=-1, quantity=1, maxPrice=0, name=""에서 누락되었습니다.
- 규칙 키는 graphic이고 Default의 마스크는 hue입니다. 반복 호출은 이 규칙의 수량 및 기타 필드를 대체합니다. 이전 제한 위에 다른 제한을 추가하지 않습니다. 가격/이름이 없으면 이 필드에 대한 이전 제한 사항이 제거됩니다.
- 신규/업데이트된 규칙 Enabled=true. 일반 매수/매도 스위치는 규칙 유무에 따라 설정되며 프로필이 저장됩니다. 비활성화된 Default 목록 자체는 자동으로 켜지지 않습니다. 설정에서 일반 모드와 목록을 모두 활성화해야 합니다. 다른 명명된 목록은 변경되지 않습니다.
- 상품 목록이 도착하면 처리가 시작됩니다. 한도는 하나의 규칙과 일치하는 행 전체에 걸쳐 지출됩니다. 각 위치에 대해 첫 번째로 일치하는 활성화된 규칙이 사용됩니다. 상점을 다시 열면 규칙이 활성화된 동안 새로운 제안과 새로운 한도가 제공됩니다.
- Bad Newbie와 함께 Full에서 작동합니다. Classic에서는 이 자동화가 비활성화됩니다. 매개변수에 NPC 이름이나 저장된 목록 이름을 대체하지 마십시오. [AutoBuyEx](API-UO-AutoBuyEx-ko)는 구매 시 가격/이름 필터를 추가합니다. [ClearShopList](API-UO-ClearShopList-ko)는 두 자동화를 완전히 재설정합니다.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. ExecuteLegacyManualAlias

위치 인수를 읽고 SetAutoBuyRule 또는 SetAutoSellRule에 전달합니다.

스크립트는 Unit를 반환합니다. 말과 기대가 불러일으키지 않습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. SetAutoShopRule

일치하는 규칙 Default를 찾아 업데이트/삭제하고 프로필을 저장합니다.

<=0 수량은 삭제되며 >0에는 규칙이 포함됩니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `SetAutoShopRule`.

#### 3. SelectVendorItems

나중에 NPC에서 받은 문자열을 규칙당 총 한도에 대해 활성화된 규칙과 일치시킵니다.

serial 및 요청할 수량을 선택합니다. 거래 결과는 서버에 의해 결정됩니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BackNewbieAutomationManager.cs`; функция `SelectVendorItems`.

설정과 후속 거래는 서로 다른 단계입니다. 아래 스크립트는 더미 결과 Buy/Sell를 기다리지 않습니다.


## 예제

### 시약 1개 구매 준비

```vb
SUB Main()
    # 표준 type Black Pearl; 팀은 규칙을 유지합니다.
    UO.Buy(0x0F7A)
    # 이제 NPC로 이동하여 메뉴/연설을 통해 Buy를 엽니다.
    # 스크립트를 완료해도 프로필에서 규칙이 제거되지는 않습니다.
END SUB
```

**매개변수 및 실행 설명:**

- 0x0F7A - ID NPC가 아닌 graphic 시약입니다. 수량 - 1; 색상 - 무엇이든. 이 양식에는 가격 상한선이 명시되어 있지 않습니다. 스크립트 자체는 아무 말도 하지 않고 스토어를 열지도 않습니다. 이 규칙은 변경/비활성화할 때까지 후속 문장에 계속 적용됩니다.

### 단일 매장 제안에 대한 시약 공급 설정

```vb
SUB Main()
    # 정확한 hue 0, 적합한 라인에 대해 총 20 단위를 제한합니다.
    UO.Buy(0x0F7A, 0, 20, 5, "Black Pearl")
    # 거래하려면 Buy를 여세요. 그런 다음 금과 배낭을 확인하십시오.
END SUB
```

**매개변수 및 실행 설명:**

- 20 - 매장에서 한 번 응답할 때 최대값이며 "수량을 20로 가져오지" 않습니다. 5는 단위당 가격이고, "Black Pearl"는 제품명의 하위 문자열입니다. 서버가 시약을 다르게 호출하는 경우 필터를 변경하거나 ""를 전달하십시오. 상품 부족, 돈 및 서버 규칙에 따라 결과가 결정됩니다.

### 나머지 목록을 재설정하지 않고 선택한 규칙 삭제

```vb
SUB DisableReagentRule(itemType)
    # 0 — hue의 마스크를 사용하여 이 type의 규칙을 삭제합니다.
    UO.Buy(itemType, -1, 0)
END SUB

SUB Main()
    DisableReagentRule(0x0F7A) # Black Pearl.
    DisableReagentRule(0x0F84) # Garlic.
END SUB
```

**매개변수 및 실행 설명:**

- 어시스턴트는 graphic를 수락합니다. AnyHue가 포함된 규칙 Default만 삭제됩니다. 개별 규칙 hue=0는 유지됩니다. 이미 서버로 전송된 거래는 취소되지 않습니다. 정확한 색상을 제거하려면 규칙을 생성한 것과 동일한 hue를 전달하세요.

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-Buy) · [en](API-UO-Buy-en) · [uk](API-UO-Buy-uk) · [de](API-UO-Buy-de) · [fr](API-UO-Buy-fr) · [it](API-UO-Buy-it) · [es](API-UO-Buy-es) · [zh-tw](API-UO-Buy-zh-tw) · [ja](API-UO-Buy-ja) · [ko](API-UO-Buy-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
