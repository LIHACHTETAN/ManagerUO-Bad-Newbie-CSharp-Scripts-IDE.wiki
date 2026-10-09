# UO.AutoSell

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

현재 프로필 Bad Newbie의 기본 목록 Default에서 자동 판매 규칙을 생성, 업데이트 또는 삭제합니다. 이 명령은 NPC 판매자 제안의 향후 처리를 구성합니다. 그녀 자신은 buy/sell를 발음하지 않고 상점을 열지도 않으며 거래를 확인하지도 않습니다. 전체 절차: [스토어 목록](Shop-Lists).

## 정확한 구문

```text
UO.AutoSell(ItemType:Any, ItemColor:Any, Quantity:Any) -> Unit
```

## 매개변수

- `ItemType` — Graphic 제품 0..65535: 예: 0x0F7A - Black Pearl, 0x0F51 - 단검. 이는 serial 공급업체/아이템 또는 body 캐릭터가 아닙니다. 음수 또는 65535보다 큰 숫자는 거부됩니다. 여기서 0xFFFF는 특정 graphic이며, 모든 제품의 마스크는 아닙니다.
- `ItemColor` — 제품의 Hue: 음수 또는 0xFFFF - 모두; 0 - 도색되지 않은 품목만 해당됩니다. 정확한 hue를 얻으려면 0..65534를 사용하세요. 이 범위를 벗어나는 색상을 사용하지 마십시오. 양수 값은 ushort로 변환됩니다. 필수의.
- `Quantity` — 스택 수나 원하는 배낭 잔액이 아닌 한 매장 제안당 상품 UNITS 수입니다. 양수는 65535로 제한됩니다. 0/negative는 Default에서 일치 규칙 type+color를 제거합니다. 그것은 “전체 수량”이 아닙니다. 필수의.

## 반환값

Unit - 값이 없습니다. VAR result = 및 IF 없이 별도의 회선으로 호출합니다. 통화 종료는 성공적인 거래가 아닌 설정 종료를 의미합니다. 프로필이 없거나 잘못된 graphic가 있는 경우 규칙이 생성되지 않습니다. 오류에 대한 수치 결과가 없습니다. 백팩 내용, 골드, 서버 응답을 통해 실제 거래를 확인해보세요.

## 동작

- 모든 3 인수가 필요합니다. 이는 대기 기능이 아닌 규칙 설정입니다.
- 규칙 키는 graphic이고 Default의 마스크는 hue입니다. 반복 호출은 이 규칙의 수량 및 기타 필드를 대체합니다. 이전 제한 위에 다른 제한을 추가하지 않습니다. 가격/이름이 없으면 이 필드에 대한 이전 제한 사항이 제거됩니다.
- 신규/업데이트된 규칙 Enabled=true. 일반 매수/매도 스위치는 규칙 유무에 따라 설정되며 프로필이 저장됩니다. 비활성화된 Default 목록 자체는 자동으로 켜지지 않습니다. 설정에서 일반 모드와 목록을 모두 활성화해야 합니다. 다른 명명된 목록은 변경되지 않습니다.
- 상품 목록이 도착하면 처리가 시작됩니다. 한도는 하나의 규칙과 일치하는 행 전체에 걸쳐 지출됩니다. 각 위치에 대해 첫 번째로 일치하는 활성화된 규칙이 사용됩니다. 상점을 다시 열면 규칙이 활성화된 동안 새로운 제안과 새로운 한도가 제공됩니다.
- Bad Newbie와 함께 Full에서 작동합니다. Classic에서는 이 자동화가 비활성화됩니다. 매개변수에 NPC 이름이나 저장된 목록 이름을 대체하지 마십시오. [AutoBuyEx](API-UO-AutoBuyEx-ko)는 구매 시 가격/이름 필터를 추가합니다. [ClearShopList](API-UO-ClearShopList-ko)는 두 자동화를 완전히 재설정합니다.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

위치 인수를 읽고 SetAutoBuyRule 또는 SetAutoSellRule에 전달합니다.

스크립트는 Unit를 반환합니다. 말과 기대가 불러일으키지 않습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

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

### 단검 1개 판매 허용

```vb
SUB Main()
    # 전원을 켜기 전에 제품을 확인하십시오. 규칙은 프로필에 저장됩니다.
    UO.AutoSell(0x0F51, -1, 1)
    # 이제 이 아이템을 구매하고 있는 NPC로부터 Sell를 열어보세요.
END SUB
```

**매개변수 및 실행 설명:**

- 0x0F51 - graphic 단검, 모든 hue, 1 - 제안당 하나. 팀은 특정 serial를 선택하지 않으며 항목의 유용성/가치를 테스트하지 않습니다. 아이템의 정확한 type/color를 선택하세요.

### 특정 색상의 로브만 판매

```vb
SUB Main()
    # Graphic 로브, 정확한 hue 0x0044, 제안당 최대 5 단위.
    UO.AutoSell(0x1F03, 0x0044, 5)
    # Sell를 엽니다. 다른 hue의 로브는 이 규칙에 맞지 않습니다.
END SUB
```

**매개변수 및 실행 설명:**

- 0x1F03는 표준 graphic 로브의 예이고, 0x0044는 hue의 예입니다. 둘 다 귀하의 제품으로 교체하십시오. 5 - 가격이 아닌 단위; 최소 가격 및 이름 매개변수 Sell/AutoSell는 허용되지 않습니다. 서버는 판매 제안에 해당 품목을 포함해야 합니다.

### NPC로 이동하기 전에 두 가지 유형의 판매를 비활성화합니다.

```vb
SUB RemoveSaleRule(itemType, hue)
    # 0의 개수는 정확히 일치하는 규칙을 제거합니다.
    UO.AutoSell(itemType, hue, 0)
END SUB

SUB Main()
    RemoveSaleRule(0x0F51, -1)     # hue의 단검.
    RemoveSaleRule(0x1F03, 0x0044) # 지정된 가운 색상만 사용 가능합니다.
END SUB
```

**매개변수 및 실행 설명:**

- 프로시저 이름은 임의적입니다. itemType 및 hue는 해당 매개변수입니다. 기타 규칙, 구매 및 사용자 지정 명명 목록은 유지됩니다. 활성화된 다른 목록에서도 이러한 항목을 판매하는 경우 설정을 통해 해당 목록의 해당 규칙을 비활성화하세요.

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-AutoSell) · [en](API-UO-AutoSell-en) · [uk](API-UO-AutoSell-uk) · [de](API-UO-AutoSell-de) · [fr](API-UO-AutoSell-fr) · [it](API-UO-AutoSell-it) · [es](API-UO-AutoSell-es) · [zh-tw](API-UO-AutoSell-zh-tw) · [ja](API-UO-AutoSell-ja) · [ko](API-UO-AutoSell-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
