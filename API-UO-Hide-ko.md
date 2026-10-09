# UO.Hide

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

ClassicUO 화면에서 로드된 항목이나 기타 문자를 제거합니다. 간섭하는 물체를 제거하는 데 도움이 됩니다. 컨테이너 내부 아이템, 무역, paperdoll 및 소형 장비 슬롯에 장착된 아이템과 함께 작동합니다.

## 정확한 구문

```text
UO.Hide() -> Unit
UO.Hide(serial:Any) -> Unit
```

## 매개변수

- `serial` — 숫자 serial 또는 해당 hex/십진수 문자열. 이것은 type가 아닙니다. 명명된 객체의 경우 먼저 GetSerial(name)를 통해 숫자 문자열을 얻습니다. 인수가 없으면 로컬 대상이 나타납니다.

## 반환값

Unit - 반환 값이 없습니다. 결과는 serial, graphic/type, 수량 또는 true/false로 할당될 수 없습니다. 정보는 스크립트로 반환되지 않고 인터페이스/로그로 출력됩니다.

## 동작

- Hide()는 로컬 시야를 열고 즉시 스크립트에 제어권을 반환합니다. paperdoll에 있는 아이템, 열린 컨테이너에 있는 아이템, 월드에 있는 아이템을 클릭하세요. Escape는 선택을 취소합니다.
- Hide(serial)는 알려진 로드된 개체에 즉시 작동합니다. graphic/type 대신 특정 스택/항목의 serial를 전달합니다. 선택한 스택은 Amount에 관계없이 완전히 숨겨집니다.
- 항목은 컨테이너에 남아 있습니다. 수량, 소유자, 콘텐츠 및 서버 상태는 변경되지 않습니다. FindType/GetContent는 여전히 찾을 수 있습니다. 숨기기는 검색 필터, 이월, 삭제, Hiding 스킬 또는 서버 투명화가 아닙니다.
- 일반 컨테이너, 거래 창 및 전리품 그리드는 숨겨진 아이템을 그리지 않으며 클릭/드래그를 허용하지 않습니다. 동일한 로드된 개체가 사용 중인 동안 창이 다시 작성되고 다시 열릴 때 플래그가 유지됩니다.
- 장착한 아이템은 paperdoll, 소형 슬롯, 캐릭터 이미지에서 사라집니다. 장착된 상태로 유지됩니다. 서버의 레이어, 갑옷 및 상태는 변경되지 않습니다. 숨겨진 가운이 더 이상 속옷과 겹치지 않습니다. 관리자의 캐릭터 이미지는 동일한 플래그를 사용하여 업데이트됩니다. 실제 장비 목록은 계속 사용 가능합니다.
- Hide는 자신의 캐릭터, 토지 및 정적을 숨기지 않습니다. 존재하지 않는 serial가 메시지를 표시합니다. 가방 자체를 숨겨도 이미 열려 있는 콘텐츠 창은 닫히지 않으며, 포함된 각 아이템이 자동으로 숨겨지지도 않습니다.
- 현재 API에는 별도의 명령어 Unhide가 없습니다. 숨김은 로드된 개체 인스턴스에 속합니다. 클라이언트 세계에서 이를 제거하고 다시 로드하면(예: 다시 연결할 때) 플래그가 재설정됩니다. 단순히 상자를 닫거나 여는 것만으로는 아이템 반환이 보장되지 않습니다.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. Hide

인수 없이 RequestInteractiveHideTarget를 호출합니다. serial로 ClientHide를 호출합니다.

Unit를 반환합니다. 이 명령은 Hiding 기술을 호출하지 않습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Hide`.

#### 2. ClientHide

게임 스레드에서 개체의 존재 여부와 self 금지 여부를 확인합니다.

IsLocallyHiddenByScript를 설정합니다. 객체는 World.Items/World.Mobiles에 남아 있습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ClientHide`.

#### 3. RequestInteractiveHideTarget

선택 핸들러를 사용하여 로컬 십자선을 만듭니다.

선택 후 개체를 확인하고 동일한 플래그를 설정합니다. 호출 자체는 스크립트를 차단하지 않습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `RequestInteractiveHideTarget`.

#### 4. Contains

컨테이너 창은 마우스 적중을 확인할 때 현재 개체의 플래그를 읽습니다.

숨겨진 항목이 선택되지 않았습니다. 개별 핸들러는 또한 늦은 double-click를 거부하고 캡처합니다.

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/ItemGump.cs`; функция `Contains`.

#### 5. AddToRenderLists

그리기 명령을 생성하기 전에 로컬 숨김을 확인합니다.

숨겨지면 false를 반환합니다. 월드 클리핑 AllowedToDraw는 컨테이너 필터로 사용되지 않습니다.

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/ItemGump.cs`; функция `AddToRenderLists`.

#### 6. Contains

전리품 그리드 아이템은 동일한 플래그와 아이템의 존재 여부를 확인합니다.

숨겨졌거나 삭제된 개체는 클릭을 허용하지 않습니다. AddToRenderLists는 렌더링에 동일한 검사를 사용합니다.

Исходник проекта: `src/ClassicUO.Client/Game/UI/Gumps/GridLootGump.cs`; функция `Contains`.

#### 7. HideLocally

지역 플래그를 설정하고 장착된 아이템 소유자의 paperdoll에 업데이트를 요청합니다.

숨겨진 항목은 더 이상 마우스로 선택되지 않습니다. 장비 데이터 및 서버는 변경되지 않습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `HideLocally`.

#### 8. AddToRenderLists

장착된 아이템의 이미지는 마우스를 그리고 조작하기 전에 로컬 플래그를 확인합니다.

숨겨진 항목은 그려지거나 선택되거나 드래그되지 않습니다. 작은 슬롯은 동일한 검사를 사용합니다.

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/PaperDollInteractable.cs`; функция `AddToRenderLists`.

#### 9. IsCovered

아래쪽 레이어와 겹치는 의류를 결정합니다.

로컬로 숨겨진 항목은 가리는 것으로 간주되지 않습니다. FindItemByLayer는 여전히 실제 장착된 장비를 반환합니다.

Исходник проекта: `src/ClassicUO.Client/Game/GameObjects/Views/MobileView.cs`; функция `IsCovered`.

Windows는 숨겨진 serial의 별도의 오래된 목록을 유지하지 않습니다. 개체에 액세스할 때마다 개체에서 플래그를 읽습니다.


## 예제

### 열린 상자에 아이템 숨기기

```vb
# 열린 상자에 아이템 숨기기
#
# ClassicUO 화면에서 로드된 항목이나 기타 문자를 제거합니다. 혼란을 제거하는 데 도움이
# 객체; 컨테이너 내부 아이템 및 무역, paperdoll 및 장착 아이템과 함께 작동합니다.
# 작은 장비 슬롯.
#
# Unit - 반환 값이 없습니다. 결과는 serial, graphic/type,
# 수량 또는 true/false. 정보는 스크립트로 반환되지 않고 인터페이스/로그로 출력됩니다.

SUB Main()
    # 매개변수가 없습니다. 클릭하면 선택한 항목만 사라집니다. 서버에 있는 상자의 내용물
    # 변하지 않습니다.

    # 상자를 열고, 방해가 되는 스택 하나를 목표로 삼으세요.
    # 호출은 클릭을 기다리지 않습니다. 다음 줄은 즉시 실행됩니다.
    UO.Hide()
    UO.Print("Select an item to hide locally")
END SUB
```

**매개변수 및 실행 설명:**

- 매개변수가 없습니다. 클릭하면 선택한 항목만 사라집니다. 서버에 있는 상자의 내용은 변경되지 않습니다.

### 발견한 스택을 배낭에 숨기기

```vb
# 발견한 스택을 배낭에 숨기기
#
# ClassicUO 화면에서 로드된 항목이나 기타 문자를 제거합니다. 혼란을 제거하는 데 도움이
# 객체; 컨테이너 내부 아이템 및 무역, paperdoll 및 장착 아이템과 함께 작동합니다.
# 작은 장비 슬롯.
#
# Unit - 반환 값이 없습니다. 결과는 serial, graphic/type,
# 수량 또는 true/false. 정보는 스크립트로 반환되지 않고 인터페이스/로그로 출력됩니다.

SUB Main()
    # Hide는 0x0EED가 아닌 검색 결과의 ID를 가져옵니다. 결과가 없으면 호출이 실행되지 않습니다.
    # Hide의 Unit는 true/false와 비교할 수 없습니다.

    # 0x0EED - graphic 금; -1 - 모든 색상; backpack - 검색 영역.
    # FindType는 serial를 문자열로 반환합니다. 빈 문자열은 "찾을 수 없음"을 의미합니다.
    VAR item = UO.FindType(0x0EED, -1, "backpack")
    IF item = "" THEN
        UO.Print("No loaded matching item")
        RETURN
    END IF
    UO.Hide(item)
    # 이것은 로컬 디스플레이입니다. 금의 양은 줄어들지 않았습니다.
    UO.Print("Stack amount: " + CStr(UO.GetQuantity(item)))
END SUB
```

**매개변수 및 실행 설명:**

- Hide는 0x0EED가 아닌 검색 결과의 ID를 가져옵니다. 결과가 없으면 호출이 실행되지 않습니다. Hide의 Unit는 true/false와 비교할 수 없습니다.

### 저장된 개체에서 특정 항목 숨기기

```vb
# 저장된 개체에서 특정 항목 숨기기
#
# ClassicUO 화면에서 로드된 항목이나 기타 문자를 제거합니다. 혼란을 제거하는 데 도움이
# 객체; 컨테이너 내부 아이템 및 무역, paperdoll 및 장착 아이템과 함께 작동합니다.
# 작은 장비 슬롯.
#
# Unit - 반환 값이 없습니다. 결과는 serial, graphic/type,
# 수량 또는 true/false. 정보는 스크립트로 반환되지 않고 인터페이스/로그로 출력됩니다.

SUB Main()
    # 명명된 객체는 먼저 GetSerial를 통해 해결됩니다. Exists를 확인하면
    # 성공적인 숨김이나 전달 가능성보다는 기억.

    # 시작하기 전에 decoration부터 AddObject까지 이름으로 개체를 저장합니다.
    VAR item = UO.GetSerial("decoration")
    IF UO.Exists(item) AND item <> UO.GetSerial("self") THEN
        # GetSerial는 숫자 문자열 hex를 제공합니다. Hide는 이를 serial로 받아들입니다.
        UO.Hide(item)
    ELSE
        UO.Print("Select a loaded object other than self")
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 명명된 객체는 먼저 GetSerial를 통해 해결됩니다. Exists를 확인하는 것은 성공적으로 숨기거나 마이그레이션할 수 있는 것이 아니라 메모리에 존재한다는 것을 의미합니다.

### 이미지에서 가운을 제거하고 그대로 둡니다.

```vb
# 이미지에서 가운을 제거하고 그대로 둡니다.
#
# ClassicUO 화면에서 로드된 항목이나 기타 문자를 제거합니다. 혼란을 제거하는 데 도움이
# 객체; 컨테이너 내부 아이템 및 무역, paperdoll 및 장착 아이템과 함께 작동합니다.
# 작은 장비 슬롯.
#
# Unit - 반환 값이 없습니다. 결과는 serial, graphic/type,
# 수량 또는 true/false. 정보는 스크립트로 반환되지 않고 인터페이스/로그로 출력됩니다.

SUB Main()
    # 22는 serial 또는 type가 아닌 레이어 번호입니다. 먼저 ObjAtLayer가 serial를 얻은 다음 Hide가 숨습니다.
    # 바로 이 물건의 이미지입니다. 항목의 제거 및 전송은 수행되지 않습니다. 재개
    # paperdoll는 숨기기를 취소하지 않습니다.

    # 22 (0x16) - 캐릭터의 레이어 Robe입니다.
    # ObjAtLayer는 장착된 아이템의 serial를 반환하고, 레이어가 비어 있으면 0를 반환합니다.
    VAR robe = UO.ObjAtLayer(22)
    IF robe = 0 THEN
        UO.Print("No robe equipped")
        RETURN
    END IF
    # Hide는 ID 물건을 받습니다. 캐릭터 자신과 장비는 서버에서 변경되지 않습니다.
    UO.Hide(robe)
    # paperdoll에서는 이제 속옷을 볼 수 있습니다. 가운은 22 레이어에 남아 있습니다.
END SUB
```

**매개변수 및 실행 설명:**

- 22는 serial 또는 type가 아닌 레이어 번호입니다. 먼저 ObjAtLayer는 serial를 수신한 다음 Hide는 이 특정 사물의 이미지를 숨깁니다. 항목의 제거 및 전송은 수행되지 않습니다. paperdoll를 다시 열어도 숨기기가 해제되지 않습니다.

---

[ru](API-UO-Hide) · [en](API-UO-Hide-en) · [uk](API-UO-Hide-uk) · [de](API-UO-Hide-de) · [fr](API-UO-Hide-fr) · [it](API-UO-Hide-it) · [es](API-UO-Hide-es) · [zh-tw](API-UO-Hide-zh-tw) · [ja](API-UO-Hide-ja) · [ko](API-UO-Hide-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
