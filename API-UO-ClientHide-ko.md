# UO.ClientHide

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

컨테이너, paperdoll 및 장착된 아이템을 포함하여 ClassicUO 디스플레이에서만 로드된 아이템이나 기타 캐릭터를 serial로 숨깁니다.

## 정확한 구문

```text
UO.ClientHide(ObjID:Any) -> Any
```

## 매개변수

- `ObjID` — 로드된 특정 객체의 Serial: Integer 또는 hex/십진수 문자열. 이것은 graphic/type가 아닙니다. 저장된 이름은 GetSerial(name)를 사용하세요. 매개변수는 필수입니다. 광경은 나타나지 않습니다.

## 반환값

bridge 명령을 보낸 후 Integer 1. 기록 결과는 객체의 존재를 확인하지 않습니다. 알 수 없는 serial 또는 self의 경우에도 bridge는 실패를 출력하고 runtime는 1를 반환합니다. 이 값을 성공적인 숨기기 테스트로 사용하지 마십시오. 호환성 메타데이터에는 Any가 나열되어 있습니다.

## 동작

- 정확히 하나의 인수가 필요합니다. 마우스 선택을 위해서는 UO.Hide()를 사용하세요.
- Hide(serial)는 알려진 로드된 개체에 즉시 작동합니다. graphic/type 대신 특정 스택/항목의 serial를 전달합니다. 선택한 스택은 Amount에 관계없이 완전히 숨겨집니다.
- 항목은 컨테이너에 남아 있습니다. 수량, 소유자, 콘텐츠 및 서버 상태는 변경되지 않습니다. FindType/GetContent는 여전히 찾을 수 있습니다. 숨기기는 검색 필터, 이월, 삭제, Hiding 스킬 또는 서버 투명화가 아닙니다.
- 일반 컨테이너, 거래 창 및 전리품 그리드는 숨겨진 아이템을 그리지 않으며 클릭/드래그를 허용하지 않습니다. 동일한 로드된 개체가 사용 중인 동안 창이 다시 작성되고 다시 열릴 때 플래그가 유지됩니다.
- 장착한 아이템은 paperdoll, 소형 슬롯, 캐릭터 이미지에서 사라집니다. 장착된 상태로 유지됩니다. 서버의 레이어, 갑옷 및 상태는 변경되지 않습니다. 숨겨진 가운이 더 이상 속옷과 겹치지 않습니다. 관리자의 캐릭터 이미지는 동일한 플래그를 사용하여 업데이트됩니다. 실제 장비 목록은 계속 사용 가능합니다.
- Hide는 자신의 캐릭터, 토지 및 정적을 숨기지 않습니다. 존재하지 않는 serial가 메시지를 표시합니다. 가방 자체를 숨겨도 이미 열려 있는 콘텐츠 창은 닫히지 않으며, 포함된 각 아이템이 자동으로 숨겨지지도 않습니다.
- 현재 API에는 별도의 명령어 Unhide가 없습니다. 숨김은 로드된 개체 인스턴스에 속합니다. 클라이언트 세계에서 이를 제거하고 다시 로드하면(예: 다시 연결할 때) 플래그가 재설정됩니다. 단순히 상자를 닫거나 여는 것만으로는 아이템 반환이 보장되지 않습니다.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

clienthide 분기는 ObjID를 변환하고 bridge.ClientHide를 호출합니다.

요청을 전송한 후 bridge의 실패에 관계없이 Integer 1를 반환합니다. 이는 은폐를 확인하는 것이 아닙니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. ClientHide

로드된 오브젝트를 확인하여 자신의 캐릭터를 숨기는 것을 금지합니다.

일치하는 객체에 대한 로컬 플래그를 설정합니다. 아이템 데이터는 클라이언트 세계에 남아 있습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ClientHide`.

#### 3. Contains

마우스로 항목을 선택할 때 플래그를 확인합니다.

숨겨진 항목은 컨테이너 내부의 클릭을 가로채지 않습니다.

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/ItemGump.cs`; функция `Contains`.

#### 4. AddToRenderLists

항목을 그리기 전에 플래그를 읽습니다.

숨겨진 항목은 그리기 명령에 추가되지 않습니다.

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/ItemGump.cs`; функция `AddToRenderLists`.

관찰된 작업은 Hide(serial)와 동일하지만 반환 값 계약이 다릅니다. Hide는 요청을 보낸 후 Unit를 반환하고 ClientHide는 Integer 1를 반환합니다.


## 예제

### 알려진 ID로 항목 숨기기

```vb
# 알려진 ID로 항목 숨기기
#
# 컨테이너, paperdoll 및 장착된 아이템을 포함하여 ClassicUO 디스플레이에서만 로드된 아이템이나 기타 캐릭터를 serial로 숨깁니다.
#
# bridge 명령을 보낸 후 Integer 1. 기록 결과는 객체의 존재를 확인하지 않습니다. 알 수 없는 serial 또는 self의 경우에도 bridge는 실패를
# 출력하고 runtime는 1를 반환합니다. 이 값을 성공적인 숨기기 테스트로 사용하지 마십시오. 호환성 메타데이터에는 Any가 나열되어 있습니다.

SUB Main()
    # ObjID는 그의 type가 아닌 특정 아이템입니다. 디스플레이에서 사라지고 컨테이너에 남아 있습니다.

    # 0x40001234를 로드된 항목의 실제 serial로 바꾸십시오.
    VAR item = 0x40001234
    IF UO.Exists(item) THEN
        UO.ClientHide(item)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- ObjID는 그의 type가 아닌 특정 아이템입니다. 디스플레이에서 사라지고 컨테이너에 남아 있습니다.

### 발견된 스택 숨기기

```vb
# 발견된 스택 숨기기
#
# 컨테이너, paperdoll 및 장착된 아이템을 포함하여 ClassicUO 디스플레이에서만 로드된 아이템이나 기타 캐릭터를 serial로 숨깁니다.
#
# bridge 명령을 보낸 후 Integer 1. 기록 결과는 객체의 존재를 확인하지 않습니다. 알 수 없는 serial 또는 self의 경우에도 bridge는 실패를
# 출력하고 runtime는 1를 반환합니다. 이 값을 성공적인 숨기기 테스트로 사용하지 마십시오. 호환성 메타데이터에는 Any가 나열되어 있습니다.

SUB Main()
    # FindType는 backpack에서 모든 색상의 graphic 0x0EED를 찾고 있습니다. 반환된 serial는 ClientHide로 전송됩니다. 전체 스택이 완전히
    # 숨겨집니다.

    # FindType는 backpack에서 모든 색상의 graphic 0x0EED를 찾고 있습니다. 반환된 serial는 ClientHide로 전송됩니다. 전체 스택이 완전히 숨겨집니다.
    VAR item = UO.FindType(0x0EED, -1, "backpack")
    IF item <> "" THEN
        UO.ClientHide(item)
        UO.Print("Amount is still: " + CStr(UO.GetQuantity(item)))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- FindType는 backpack에서 모든 색상의 graphic 0x0EED를 찾고 있습니다. 반환된 serial는 ClientHide로 전송됩니다. 전체 스택이 완전히 숨겨집니다.

### 명명된 객체 사용

```vb
# 명명된 객체 사용
#
# 컨테이너, paperdoll 및 장착된 아이템을 포함하여 ClassicUO 디스플레이에서만 로드된 아이템이나 기타 캐릭터를 serial로 숨깁니다.
#
# bridge 명령을 보낸 후 Integer 1. 기록 결과는 객체의 존재를 확인하지 않습니다. 알 수 없는 serial 또는 self의 경우에도 bridge는 실패를
# 출력하고 runtime는 1를 반환합니다. 이 값을 성공적인 숨기기 테스트로 사용하지 마십시오. 호환성 메타데이터에는 Any가 나열되어 있습니다.

SUB Main()
    # GetSerial는 이전에 저장된 이름 decoration를 확인합니다. 컨테이너를 여는 등 물품을 먼저 적재해야 합니다.

    VAR item = UO.GetSerial("decoration")
    IF UO.Exists(item) AND item <> UO.GetSerial("self") THEN
        # ClientHide(...) = 1를 확인하지 않습니다. 이는 작업을 확인하는 것이 아닙니다.
        UO.ClientHide(item)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- GetSerial는 이전에 저장된 이름 decoration를 확인합니다. 컨테이너를 여는 등 물품을 먼저 적재해야 합니다.

---

[ru](API-UO-ClientHide) · [en](API-UO-ClientHide-en) · [uk](API-UO-ClientHide-uk) · [de](API-UO-ClientHide-de) · [fr](API-UO-ClientHide-fr) · [it](API-UO-ClientHide-it) · [es](API-UO-ClientHide-es) · [zh-tw](API-UO-ClientHide-zh-tw) · [ja](API-UO-ClientHide-ja) · [ko](API-UO-ClientHide-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
