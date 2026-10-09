# UO.AllPrice

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

공급업체의 인벤토리에 품목을 배치한 후 자동 가격 입력을 활성화합니다. 팀은 아이템 자체를 가지고 다니지 않습니다. 먼저 모드를 켠 다음 항목을 드래그하세요. 가격은 해당 서버 요청 후에만 전송됩니다. 두 번째 매개변수는 항목의 TYPE를 필터링합니다.

## 정확한 구문

```text
UO.AllPrice() -> Unit
UO.AllPrice(price:Any) -> Unit
UO.AllPrice(price:Any, type:Any) -> Unit
```

## 매개변수

- `price` — 첫 번째 매개변수는 0부터 2147483647까지 노출된 전체 item/스택에 대한 전체 가격입니다. 125는 가격이 125임을 의미합니다. 0 - 확실히 가격이 0이고(서버에서 허용하는 경우 무료) 종료되지 않습니다. 음수 값은 모드를 끕니다. 인수가 없는 UO.AllPrice()를 권장합니다.
- `type` — 두 번째 선택적 매개변수는 0부터 65535까지의 TYPE/Graphic, 숫자 또는 hex 문자열(예: 0x0EED)입니다. 0 또는 부재 - 모든 유형. 아이템의 Serial와 개체 이름이 일치하지 않습니다. 색상이 필터링되지 않습니다.

## 반환값

Unit: 값이 없습니다. Activate AllPrice가 켜짐을 보고합니다. sent price 라인은 서버에서 확인한 가격을 수락한 것이 아니라 전송된 응답을 보고합니다.

## 동작

- 형식: UO.AllPrice(), UO.AllPrice(price), UO.AllPrice(price,type). 채팅에서 표준 접두사: allprice 125 0x0EED. 키에는 Basic Command를 사용합니다.
- 모드는 꺼질 때까지 후속 전송에 적용됩니다. 포함/이전 전에 이미 보류 중인 가격 요청은 자동으로 채워지지 않습니다. 공급업체/매장 이름 변경 요청에 응답하지 않습니다.
- 컨테이너가 클라이언트/NPC에 알려진 다른 문자에 속해야 합니다. 판매자 관리 권한과 가격 수용 여부는 서버에서 확인합니다. 캐릭터의 일반 배낭, 지상의 상자, 대지는 자동 가격을 받지 않습니다.
- 표준 공급업체의 경우 가격 요청 cliloc 1043303는 클라이언트 언어에 관계없이 인식됩니다. Type in a price, Enter a price, Enter the price로 시작하는 시스템 텍스트 프롬프트, 가격 입력 또는 가격 입력도 지원됩니다. 수동 응답을 위해 알 수 없는 초대가 남아 있습니다.
- ASCII 및 Unicode 서버 요청이 지원됩니다. 10초 내에 초대가 도착하지 않으면 지연된 응답이 취소됩니다. 대량 전송 중에는 대기열도 중지됩니다. 이미 보낸 답장은 회수되지 않습니다.
- 다른 TYPE의 아이템은 가격을 받지 않습니다. MassMove가 활성화된 경우 다음 제출은 가격 요청이 처리될 때까지 기다립니다. 알 수 없거나 부적절한 요청은 항목이 섞이는 것을 방지하기 위해 대기열을 중지합니다.
- AllPrice()는 보류 가격을 지우고 모드를 끕니다. TerminateAll(), 종료, 사망, 카드 변경 시에도 자동 가격이 재설정됩니다. 이 명령은 이미 나열된 제품의 가격을 변경하지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteLegacyManualAlias

공급업체의 인벤토리에 품목을 배치한 후 자동 가격 입력을 활성화합니다. 팀은 아이템 자체를 가지고 다니지 않습니다. 먼저 모드를 켠 다음 항목을 드래그하세요. 가격은 해당 서버 요청 후에만 전송됩니다. 두 번째 매개변수는 항목의 TYPE를 필터링합니다. 이 단계에서는 `AllPrice`가 호출됩니다. 형식: UO.AllPrice(), UO.AllPrice(price), UO.AllPrice(price,type). 채팅에서 표준 접두사: allprice 125 0x0EED. 키에는 Basic Command를 사용합니다. 모드는 꺼질 때까지 후속 전송에 적용됩니다. 포함/이전 전에 이미 보류 중인 가격 요청은 자동으로 채워지지 않습니다. 공급업체/매장 이름 변경 요청에 응답하지 않습니다. 컨테이너가 클라이언트/NPC에 알려진 다른 문자에 속해야 합니다. 판매자 관리 권한과 가격 수용 여부는 서버에서 확인합니다. 캐릭터의 일반 배낭, 지상의 상자, 대지는 자동 가격을 받지 않습니다. 표준 공급업체의 경우 가격 요청 cliloc 1043303는 클라이언트의 언어에 관계없이 인식됩니다. Type in a price, Enter a price, Enter the price로 시작하는 시스템 텍스트 프롬프트, 가격 입력 또는 가격 입력도 지원됩니다. 수동 응답을 위해 알 수 없는 초대가 남아 있습니다. ASCII 및 Unicode 서버 요청이 지원됩니다. 10초 이내에 초대장이 도착하지 않으면 지연된 응답이 취소됩니다. 대량 전송 중에는 대기열도 중지됩니다. 이미 보낸 답장은 회수되지 않습니다. 다른 TYPE 품목은 가격을 받지 않습니다. MassMove가 활성화된 경우 다음 제출은 가격 요청이 처리될 때까지 기다립니다. 알 수 없거나 부적절한 요청은 항목이 섞이는 것을 방지하기 위해 대기열을 중지합니다. AllPrice()는 보류 가격을 지우고 모드를 끕니다. TerminateAll(), 종료, 사망, 카드 변경 시에도 자동 가격이 재설정됩니다. 이 명령은 이미 나열된 제품의 가격을 변경하지 않습니다.

```csharp
case "allprice":
                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,
                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);
                    break;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

#### 2. AllPrice

`AllPrice` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void AllPrice(int price, int type)
            => Invoke(() => _manager.VendorPricer.Configure(price, type));
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `AllPrice`.

외부 명령 결과: Unit: 값이 없습니다. Activate AllPrice가 켜짐을 보고합니다. sent price 라인은 서버에서 확인한 가격을 수락한 것이 아니라 전송된 응답을 보고합니다.


## 예제

### 모든 유형의 후속 품목에 대해 단일 가격

```vb
# 모든 유형의 후속 품목에 대해 단일 가격
#
# 공급업체의 인벤토리에 품목을 배치한 후 자동 가격 입력을 활성화합니다. 팀은 아이템 자체를 가지고 다니지 않습니다. 먼저 모드를 켠 다음 항목을 드래그하세요. 가격은
# 해당 서버 요청 후에만 전송됩니다. 두 번째 매개변수는 항목의 TYPE를 필터링합니다.
#
# Unit: 값이 없습니다. Activate AllPrice가 켜짐을 보고합니다. sent price 라인은 서버에서 확인한 가격을 수락한 것이 아니라 전송된 응답을
# 보고합니다.

# price=125 - 각 item 전체의 가격입니다. type가 없습니다. 모든 유형이 적합합니다.
# 출시 후 공급업체의 인벤토리에 항목을 수동으로 추가하세요. 클라이언트는 125를 사용하여 가격 요청에 응답합니다. 각 후속 품목은 꺼질 때까지 동일한 가격을 받습니다.
# Print는 액션만 닮았습니다. 이 절차 자체는 아무것도 전송하지 않습니다.

SUB PriceNewGoods()
    UO.AllPrice(125)
    UO.Print('Drop goods into your vendor inventory')
END SUB
```

**매개변수 및 실행 설명:**

- price=125 - 각 item 전체의 가격입니다. type가 없습니다. 모든 유형이 적합합니다.
- 출시 후 공급업체의 인벤토리에 항목을 수동으로 추가하세요. 클라이언트는 125를 사용하여 가격 요청에 응답합니다. 각 후속 품목은 꺼질 때까지 동일한 가격을 받습니다.
- Print는 액션만 닮았습니다. 이 절차 자체는 아무것도 전송하지 않습니다.

### 특정 유형에 대해서만 자동 가격 책정

```vb
# 특정 유형에 대해서만 자동 가격 책정
#
# 공급업체의 인벤토리에 품목을 배치한 후 자동 가격 입력을 활성화합니다. 팀은 아이템 자체를 가지고 다니지 않습니다. 먼저 모드를 켠 다음 항목을 드래그하세요. 가격은
# 해당 서버 요청 후에만 전송됩니다. 두 번째 매개변수는 항목의 TYPE를 필터링합니다.
#
# Unit: 값이 없습니다. Activate AllPrice가 켜짐을 보고합니다. sent price 라인은 서버에서 확인한 가격을 수락한 것이 아니라 전송된 응답을
# 보고합니다.

# salePrice는 price=250로 전송됩니다. itemType는 별도 제품의 serial가 아닌 type=0x0F7A로 전송됩니다.
# 250 가격은 표시된 전체 스택을 나타냅니다. 이 명령은 가격에 그 안에 포함된 단위 수를 곱하지 않습니다.
# 다른 유형은 자동 응답 없이 유지됩니다. 이러한 경우 가격을 수동으로 입력하거나 다른 필터를 사용하여 AllPrice를 포함하세요.

SUB PriceOnlyOneType()
    VAR itemType = '0x0F7A'
    VAR salePrice = 250
    UO.AllPrice(salePrice, itemType)
END SUB
```

**매개변수 및 실행 설명:**

- salePrice는 price=250로 전송됩니다. itemType는 별도 제품의 serial가 아닌 type=0x0F7A로 전송됩니다.
- 250 가격은 표시된 전체 스택을 나타냅니다. 이 명령은 가격에 그 안에 포함된 단위 수를 곱하지 않습니다.
- 다른 유형은 자동 응답 없이 유지됩니다. 이러한 경우 가격을 수동으로 입력하거나 다른 필터를 사용하여 AllPrice를 포함하세요.

### 항목을 무료로 명시적으로 표시

```vb
# 항목을 무료로 명시적으로 표시
#
# 공급업체의 인벤토리에 품목을 배치한 후 자동 가격 입력을 활성화합니다. 팀은 아이템 자체를 가지고 다니지 않습니다. 먼저 모드를 켠 다음 항목을 드래그하세요. 가격은
# 해당 서버 요청 후에만 전송됩니다. 두 번째 매개변수는 항목의 TYPE를 필터링합니다.
#
# Unit: 값이 없습니다. Activate AllPrice가 켜짐을 보고합니다. sent price 라인은 서버에서 확인한 가격을 수락한 것이 아니라 전송된 응답을
# 보고합니다.

# price=0 — 문자열 0를 가격으로 서버에 보냅니다. 이것은 대화를 취소하거나 종료하는 것이 아닙니다.
# type=0x0F7A는 무료 가격을 이 유형으로 제한합니다. 무료 판매의 동작은 서버 규칙에 따라 다릅니다.

SUB FreeGoods()
    UO.AllPrice(0, '0x0F7A')
END SUB
```

**매개변수 및 실행 설명:**

- price=0 — 문자열 0를 가격으로 서버에 보냅니다. 이것은 대화를 취소하거나 종료하는 것이 아닙니다.
- type=0x0F7A는 무료 가격을 이 유형으로 제한합니다. 무료 판매의 동작은 서버 규칙에 따라 다릅니다.

### 자동 가격 책정 비활성화

```vb
# 자동 가격 책정 비활성화
#
# 공급업체의 인벤토리에 품목을 배치한 후 자동 가격 입력을 활성화합니다. 팀은 아이템 자체를 가지고 다니지 않습니다. 먼저 모드를 켠 다음 항목을 드래그하세요. 가격은
# 해당 서버 요청 후에만 전송됩니다. 두 번째 매개변수는 항목의 TYPE를 필터링합니다.
#
# Unit: 값이 없습니다. Activate AllPrice가 켜짐을 보고합니다. sent price 라인은 서버에서 확인한 가격을 수락한 것이 아니라 전송된 응답을
# 보고합니다.

# 인수 없음: 모드가 꺼지고 보류 중인 응답이 삭제됩니다.
# 서버가 이미 설정한 가격은 변경되지 않습니다. 사용자는 다음 가격 요청을 직접 작성합니다.

SUB StopPricing()
    UO.AllPrice()
END SUB
```

**매개변수 및 실행 설명:**

- 인수 없음: 모드가 꺼지고 보류 중인 응답이 삭제됩니다.
- 서버가 이미 설정한 가격은 변경되지 않습니다. 사용자는 다음 가격 요청을 직접 작성합니다.

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-AllPrice) · [en](API-UO-AllPrice-en) · [uk](API-UO-AllPrice-uk) · [de](API-UO-AllPrice-de) · [fr](API-UO-AllPrice-fr) · [it](API-UO-AllPrice-it) · [es](API-UO-AllPrice-es) · [zh-tw](API-UO-AllPrice-zh-tw) · [ja](API-UO-AllPrice-ja) · [ko](API-UO-AllPrice-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
