# UO.GetType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

항목의 숫자 graphic 또는 문자의 body를 읽습니다.

## 정확한 구문

```text
UO.GetType(ObjID:Any) -> Any
```

## 매개변수

- `ObjID` — 필수 serial/ID 게임 개체 또는 문자열 별칭 "self", "backpack", "lasttarget" 또는 이름 AddObject. 이것은 graphic/type 또는 Basic와 같은 이름이 아닙니다. 자신을 읽으려면 "self"를 명시적으로 전달하십시오. 인수가 없으면 형식도 없습니다.

## 반환값

Integer - 아이템의 graphic/type 또는 캐릭터의 body(예: 골드의 경우 0x0EED(3821)) 객체를 찾을 수 없으면 0 값이 반환됩니다. GetType는 serial 또는 "0x…" 텍스트를 반환하지 않습니다. 문자열 형식은 GetGraphic에 의해 제공됩니다.

## 동작

- 이 명령은 클라이언트의 로컬 데이터를 읽습니다. target를 보내지 않으며 서버의 개체를 변경하지 않습니다.
- 0라는 숫자는 유효한 데이터 값일 수 있습니다. 해당 속성 값뿐만 아니라 Exists(serial)로 개체가 없는지 확인합니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

항목의 숫자 graphic 또는 문자의 body를 읽습니다.

등록된 양식:
```text
UO.GetType(ObjID:Any) -> Any
```

이 명령은 클라이언트의 로컬 데이터를 읽습니다. target를 보내지 않으며 서버의 개체를 변경하지 않습니다.

테스트된 조각 C#:
```csharp
case "gettype": return new InjectionValue(bridge.GetGraphics(Arg(0)));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. GetGraphics

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

숫자 0는 유효한 데이터 값일 수 있습니다. 해당 속성 값뿐만 아니라 Exists(serial)로 개체가 없는지 확인합니다.

테스트된 조각 C#:
```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetGraphics`.

Integer - 아이템의 graphic/type 또는 캐릭터의 body(예: 골드의 경우 0x0EED(3821)) 객체를 찾을 수 없으면 0 값이 반환됩니다. GetType는 serial 또는 "0x…" 텍스트를 반환하지 않습니다. 문자열 형식은 GetGraphic에 의해 제공됩니다.


## 예제

### 숫자 type를 상수와 비교

```vb
# 숫자 type를 상수와 비교
#
# 항목의 숫자 graphic 또는 문자의 body를 읽습니다.
#
# Integer - 아이템의 graphic/type 또는 캐릭터의 body(예: 골드의 경우 0x0EED(3821))
# 객체를 찾을 수 없으면 0 값이 반환됩니다. GetType는 serial 또는 "0x…" 텍스트를 반환하지 않습니다.
# 문자열 형식은 GetGraphic에 의해 제공됩니다.

SUB Main()
    # ObjID="lastobject" - 특정 개체의 별칭입니다.
    # 0x0EED는 graphic의 수입니다. 비교에서는 그러한 serial가 있는 객체를 찾지 않습니다.

    VAR graphic = UO.GetType('lastobject')
    IF graphic = 0x0EED THEN
        UO.Print('Gold graphic')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- ObjID="lastobject" - 특정 개체의 별칭입니다.
- 0x0EED는 graphic의 수입니다. 비교에서는 그러한 serial가 있는 객체를 찾지 않습니다.

### type 나만의 백팩을 구매하세요

```vb
# type 나만의 백팩을 구매하세요
#
# 항목의 숫자 graphic 또는 문자의 body를 읽습니다.
#
# Integer - 아이템의 graphic/type 또는 캐릭터의 body(예: 골드의 경우 0x0EED(3821))
# 객체를 찾을 수 없으면 0 값이 반환됩니다. GetType는 serial 또는 "0x…" 텍스트를 반환하지 않습니다.
# 문자열 형식은 GetGraphic에 의해 제공됩니다.

SUB Main()
    # ObjID="backpack" - 현재 배낭.
    # CStr는 출력을 위해 반환된 숫자의 형식을 지정합니다.

    VAR graphic = UO.GetType('backpack')
    UO.Print('Backpack type: ' + CStr(graphic))
END SUB
```

**매개변수 및 실행 설명:**

- ObjID="backpack" - 현재 배낭.
- CStr는 출력을 위해 반환된 숫자의 형식을 지정합니다.

### type를 읽기 전에 객체 존재 여부를 확인하세요.

```vb
# type를 읽기 전에 객체 존재 여부를 확인하세요.
#
# 항목의 숫자 graphic 또는 문자의 body를 읽습니다.
#
# Integer - 아이템의 graphic/type 또는 캐릭터의 body(예: 골드의 경우 0x0EED(3821))
# 객체를 찾을 수 없으면 0 값이 반환됩니다. GetType는 serial 또는 "0x…" 텍스트를 반환하지 않습니다.
# 문자열 형식은 GetGraphic에 의해 제공됩니다.

SUB Main()
    # 빈 문자열 FindType는 Exists 이전에 확인됩니다.
    # Exists는 부울 1/0를 반환합니다. GetType는 숫자 graphic를 반환합니다.

    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        IF UO.Exists(item) THEN
            UO.Print('Type: ' + CStr(UO.GetType(item)))
        END IF
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 빈 문자열 FindType는 Exists 이전에 확인됩니다.
- Exists는 부울 1/0를 반환합니다. GetType는 숫자 graphic를 반환합니다.

---

[ru](API-UO-GetType) · [en](API-UO-GetType-en) · [uk](API-UO-GetType-uk) · [de](API-UO-GetType-de) · [fr](API-UO-GetType-fr) · [it](API-UO-GetType-it) · [es](API-UO-GetType-es) · [zh-tw](API-UO-GetType-zh-tw) · [ja](API-UO-GetType-ja) · [ko](API-UO-GetType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
