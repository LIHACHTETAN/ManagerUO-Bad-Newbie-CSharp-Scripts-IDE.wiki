# UO.AddType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

개체 또는 본체 mobile의 그래픽 유형에 대한 친숙한 이름을 저장합니다. 예를 들어, UO.AddType("bandage", 0x0E21) 뒤에는 각 줄에 숫자 type를 반복하지 않고 "bandage"라는 이름을 통해 붕대를 검색하거나 사용할 수 있습니다. 이름 → Graphic 매핑 설정이며, 항목을 생성하거나 특정 ID 하나를 기억하는 것이 아닙니다.

## 정확한 구문

```text
UO.AddType(name:Any) -> Unit
UO.AddType(name:Any, type:Any) -> Unit
```

## 매개변수

- `name` — 따옴표로 묶인 필수 문자열은 유형 이름입니다. 가장자리 공백이 제거되고 대소문자는 중요하지 않습니다. "Bandage" 및 "bandage"는 하나의 항목입니다. 빈 문자열, 숫자 이름, 단어 any, 문자 | 및 제어 문자는 금지됩니다. 이는 새 변수나 UO 명령이 아닌 매개변수 값입니다. 후속 호출에도 따옴표가 필요합니다.
- `type` — 선택적 Integer 0..65535: Graphic/type(예: 0x0E21 또는 3617). 10진수/16진수 숫자 또는 이미 저장된 유형의 이름이 포함된 문자열이 허용됩니다. 후자는 현재 번호를 복사하고 이름 간의 연결을 생성하지 않습니다. 0x40001001 형식의 ID, 음수, 분수 및 알 수 없는 이름은 허용되지 않습니다. 인수가 없으면 선택 커서가 나타납니다. 컨테이너 내부를 포함하여 로드된 항목을 클릭하거나 mobile를 클릭합니다. 선택한 개체의 Graphic가 저장됩니다. 지표면과 정적 타일은 적합하지 않습니다.

## 반환값

Unit - 반환 값이 없습니다. VAR result = 없이 그리고 True/1와 비교하지 않고 별도의 줄에 씁니다. 이 명령은 선택한 type, serial 또는 성공 플래그를 반환하지 않습니다. 마우스로 취소하면 이전 항목이 유지됩니다. 이전에 이름이 없으면 정의되지 않은 상태로 유지됩니다. 일반적인 취소 후에 스크립트의 다음 줄이 실행되므로 사용자가 확실히 새 항목을 선택했다고 가정하고 작업을 자동으로 트리거하지 마세요.

## 동작

- AddType(name, type) 형식은 커서나 네트워크 작업 없이 즉시 번호를 저장합니다. 동일한 이름의 반복이 해당 유형을 대체합니다. 잘못된 값은 이전 항목을 파괴하지 않습니다. AddType(name) 양식이 선택되기를 기다리고 있습니다. Esc, 커서를 다른 작업으로 바꾸거나 부적절한 대상으로 인해 항목이 변경되지 않습니다. 스크립트를 강제로 중지하면 대기가 중단되고 해당 대기에 속한 커서만 해제됩니다.
- 유형 이름은 AddObject와 별도로 유지됩니다. 동일한 단어가 FindType의 type 및 UseObject의 serial를 나타낼 수 있습니다. AddType("supply", 0x0E21) 자체는 UseObject("supply")를 유효하게 만들지 않습니다. 특정 항목의 경우 AddObject/GetSerial를 사용하세요. 품목군 - AddType 및 매개변수 type.
- 이름은 FindType(모든 형식), FindTypeEx, FindTypesArrayEx, FindList, FindNotoriety, GetWorldItems, UseType, UseFromGround, Count, CountGround, CountEx에 대한 매개변수 type에서 확인됩니다. EquipT, WaitTargetType, WaitTargetGround 및 WaitTargetObjectType. GetMobiles/FindAnyType/WaitTarget 유형의 마스크에서는 |를 통해 이름을 결합할 수 있습니다. 또는 배열; notoriety 규칙은 별도로 유지됩니다. human/near 및 기타 FindMobile 필터라는 단어는 재정의되지 않습니다.
- 그래픽 옵션 MassMove, MassPriceMove, AllPrice, MoveItems, AddIgnoreList/DeleteIgnoreList, SetBadObject, WaitTargetTile, 전체 Target, GetStaticArt 및 Morph도 지원됩니다. 이는 수량, 가격, 색상, 레이어, 좌표, 거리, serial 및 Basic GetType와 같은 숫자 인수를 대체하지 않습니다. 이 표를 읽지 마십시오. 검색 명령의 Wildcard -1 및 0xFFFF는 ​​고유한 의미를 유지합니다. AddType는 검색 조건을 변경하지 않습니다.
- Graphic만 저장되며 색상, 수량, 컨테이너, 항목 이름, 레이어 또는 속성은 저장되지 않습니다. 색상이 다른 동일한 유형의 두 항목은 검색 시 별도의 color가 필요합니다. 항목은 항목이 현재 존재하는지, 사용 가능한지 또는 서버가 해당 작업을 허용하는지 확인하지 않습니다.
- 클라이언트에서 테이블은 이 프로파일의 현재 상태 Basic를 참조하며 프로파일의 일반 저장에 포함됩니다. 새로운 클린 프로필은 다른 사람의 이름을 받지 않습니다. 이 상태를 사용하는 스크립트에 이름을 사용할 수 있습니다. 동시에 읽고 쓰는 동안 사전은 보호됩니다. 번호가 포함된 이전 항목 AddType를 수정하면 자동으로 전송됩니다. 이전 이름 ​​전용 항목에는 선택한 type가 포함되어 있지 않아 복원할 수 없습니다.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. ExecuteLegacyManualAlias

AddType의 한 위치 또는 두 위치를 정확히 처리하여 AddType로 전송합니다.

이 명령은 Unit를 반환합니다. 더 이상 사용되지 않은 행을 일반 목록에 추가하지 않습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. AddType

name 문자열을 확인합니다. 두 번째 형식에서는 숫자/준비된 이름을 허용합니다. 첫 번째는 IApiTypeSelectionBridge.SelectType를 요구합니다.

올바른 값이나 선택 후에만 항목을 저장합니다. 취소해도 이전 Graphic는 지워지지 않습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `AddType`.

#### 3. SelectType

요청에 속하는 커서와 함께 SelectObject를 사용합니다. 게임 스트림에서 선택한 라이브 개체 Entity의 Graphic를 읽습니다.

nullable Integer: Graphic를 반환하거나 선택 사항이 없습니다. 이는 UO.AddType 결과가 아닌 내부 결과입니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `SelectType`.

#### 4. ResolveType

특정 매개변수에서 type는 먼저 state.Types에서 문자열 이름을 찾고, 그렇지 않으면 숫자 변환을 사용합니다.

Graphic를 반환합니다. 숫자, serial 및 Basic 기능의 일반적인 변환은 변경하지 않습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ResolveType`.

#### 5. ParseTypeMask

|를 사용하면 문자열 내부의 이름을 허용합니다. 그런 다음 기존 마스크 구문 분석을 적용합니다.

유형 테이블을 notoriety와 혼합하지 않습니다. 알 수 없는 마스크는 모든 개체에 대한 검색으로 바뀌지 않습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseTypeMask`.

이름은 그래픽 옵션에서 확인되며 해당 명령의 일반 규칙이 적용됩니다. 이름을 만드는 것은 게임 작업을 수행하지 않습니다.


## 예제

### 발견된 금 더미 1개를 집으세요.

```vb
SUB Main()
    # 이름은 단지 하나의 ID가 아니라 이러한 모든 스택의 유형을 나타냅니다.
    UO.AddType("gold_stack", 0x0EED)
    VAR item = UO.FindType("gold_stack", -1, "ground", 2)
    IF item = "" THEN
        UO.Print("No loaded gold stack within 2 tiles")
        RETURN
    END IF
    # 0는 전체 스택을 의미합니다. 검색 결과는 특정 serial입니다.
    VAR moved = UO.MoveItem(item, 0, "backpack")
    IF moved = 0 THEN
        UO.Print("Move request failed")
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- gold_stack - 이름; 0x0EED - Graphic 골드. FindType: -1 - 모든 색상, ground - 지구, 2 - 검색 반경. serial 문자열 또는 빈 문자열이 반환됩니다.
- MoveItem는 발견된 serial, 전체 스택에 대한 0, 대상으로 backpack를 받습니다. 이것은 반경 내 모든 스택이 아닌 하나의 스택입니다. 전송 가능 여부와 실제 결과는 서버에 따라 다릅니다. 유형 정의 자체에는 아무것도 포함되지 않습니다.

### 건강이 좋지 않은 경우에만 붕대를 사용하십시오.

```vb
SUB Main()
    UO.AddType("bandage", "0x0E21")
    IF UO.Life() >= UO.MaxHP() THEN
        RETURN
    END IF
    VAR bandage = UO.FindType("bandage", -1, "backpack", -1, TRUE)
    IF bandage = "" THEN
        UO.Print("No loaded bandages in backpack")
        RETURN
    END IF
    # 먼저 self의 차례이고, 그 다음 찾은 아이템을 사용합니다.
    UO.WaitTargetObject("self")
    UO.UseObject(bandage)
END SUB
```

**매개변수 및 실행 설명:**

- 문자열 번호 0x0E21는 Integer Graphic로 저장됩니다. Life/MaxHP는 HP 문자를 비교합니다. FindType는 배낭에서 재귀적으로 모든 색상을 검색합니다. -1 ~ distance는 표준 검색 동작을 사용합니다.
- self는 적용 목적이고, FindType 이후의 bandage는 serial와 함께 변수입니다. 아이템을 사용하기 전에 대상의 대기열이 준비됩니다. 스크립트는 사용법을 보내고 처리가 이미 완료되었다고 주장하지 않습니다. 타이머/처리 규칙은 서버에 따라 다릅니다.

### 도구를 마우스에 할당하고 별도의 절차로 적용

```vb
SUB Main()
    # 여기서 유일한 설정은 컨테이너의 도구를 클릭하는 것입니다.
    # Esc는 동일한 할당을 유지합니다. 자동 조치가 없습니다.
    UO.AddType("my_tool")
END SUB

SUB UseSavedTool()
    # my_tool를 성공적으로 설정한 후 별도로 실행하세요.
    VAR used = UO.UseType("my_tool", -1, "backpack")
    IF used = 0 THEN
        UO.Print("No matching loaded tool in backpack")
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- Main에는 name만 나열되므로 커서가 열립니다. ID나 색상이 아닌 공구 유형이 저장됩니다. UseSavedTool는 내장 명령이 아닌 일반적인 독립 실행형 프로시저 BASIC입니다.
- UseType는 배낭에 저장된 모든 색상의 인스턴스를 검색하여 사용합니다. 누락된 경우 Integer serial 또는 0를 반환합니다. 이름이 정의되지 않은 경우 이는 0의 결과가 아니라 인수 오류입니다. 할당 해제 후 Main는 UseSavedTool를 호출하지 않습니다.

---

[ru](API-UO-AddType) · [en](API-UO-AddType-en) · [uk](API-UO-AddType-uk) · [de](API-UO-AddType-de) · [fr](API-UO-AddType-fr) · [it](API-UO-AddType-it) · [es](API-UO-AddType-es) · [zh-tw](API-UO-AddType-zh-tw) · [ja](API-UO-AddType-ja) · [ko](API-UO-AddType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
