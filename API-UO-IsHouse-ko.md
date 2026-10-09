# UO.IsHouse

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

로드된 개체(집, 배 또는 기타 다중 타일 구조)의 multi 속성을 확인합니다.

## 정확한 구문

```text
UO.IsHouse(ObjID:Any) -> Integer
```

## 매개변수

- `ObjID` — 특정 개체의 필수 serial/ID: Integer, hex-문자열 또는 별칭 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 또는 이름 AddObject. 이것은 graphic/type가 아닙니다. 지정되지 않은 이름은 0로 확인됩니다. 이 명령은 새로운 target를 열지 않습니다.

## 반환값

Integer 1는 IsMulti 특성을 가진 아이템입니다. Integer 0는 일반 항목이고, mobile는 알 수 없거나 원격 개체입니다. 이름은 결과를 주택으로 제한하지 않습니다. 배는 1를 제공할 수도 있습니다. 팀은 집주인, 지역 또는 지역을 반환하지 않습니다.

논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

## 동작

- 로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동하는 일도 없습니다.
- 결과는 읽는 순간을 가리킨다. WAIT 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

로드된 개체(집, 배 또는 기타 다중 타일 구조)의 multi 속성을 확인합니다.

등록된 양식:
```text
UO.IsHouse(ObjID:Any) -> Integer
```

로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동하는 일도 없습니다.

테스트된 조각 C#:
```csharp
case "ishouse": return new InjectionValue(bridge.IsHouse(Arg(0)));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. IsHouse

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

결과는 읽는 순간을 가리킨다. WAIT 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.

테스트된 조각 C#:
```csharp
public int IsHouse(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.IsMulti == true ? 1 : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `IsHouse`.

Integer 1는 IsMulti 특성을 가진 아이템입니다. Integer 0는 일반 항목이고, mobile는 알 수 없거나 원격 개체입니다. 이름은 결과를 주택으로 제한하지 않습니다. 배는 1를 제공할 수도 있습니다. 팀은 집주인, 지역 또는 지역을 반환하지 않습니다.


## 예제

### 선택한 디자인을 확인하세요

```vb
# 선택한 디자인을 확인하세요
#
# 로드된 객체(집, 선박 또는 기타 다중 타일)의 multi 속성을 확인합니다.
# 디자인.
#
# Integer 1는 IsMulti 특성을 가진 아이템입니다. Integer 0 - 공통 항목, mobile, 알 수 없음 또는
# 원격 개체. 이름은 결과를 주택으로 제한하지 않습니다. 배는 1를 제공할 수도 있습니다.
# 팀은 집주인, 지역 또는 지역을 반환하지 않습니다.

SUB Main()
    # target에는 별도의 벽의 graphic가 아닌 객체 multi의 serial가 포함되어야 합니다.
    # 1는 클래스 multi를 의미합니다. 이는 해당 구조물이 주거용 건물이라는 증거가 아닙니다.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsHouse(target) THEN
        UO.Print('Loaded multi structure')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- target에는 별도의 벽의 graphic가 아닌 객체 multi의 serial가 포함되어야 합니다.
- 1는 클래스 multi를 의미합니다. 이는 해당 구조물이 주거용 건물이라는 증거가 아닙니다.

### 일반 품목과 multi를 분리하세요

```vb
# 일반 품목과 multi를 분리하세요
#
# 로드된 객체(집, 선박 또는 기타 다중 타일)의 multi 속성을 확인합니다.
# 디자인.
#
# Integer 1는 IsMulti 특성을 가진 아이템입니다. Integer 0 - 공통 항목, mobile, 알 수 없음 또는
# 원격 개체. 이름은 결과를 주택으로 제한하지 않습니다. 배는 1를 제공할 수도 있습니다.
# 팀은 집주인, 지역 또는 지역을 반환하지 않습니다.

SUB Main()
    # 먼저 존재 여부를 확인한 후 mobile를 제외합니다.
    # Exists가 없는 0은 일반 객체가 아니라 객체가 없음을 의미할 수 있습니다.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        IF UO.IsNpc(target) = 0 THEN
            IF UO.IsHouse(target) THEN
                UO.Print('Multi')
            ELSE
                UO.Print('Ordinary item')
            END IF
        END IF
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 먼저 존재 여부를 확인한 후 mobile를 제외합니다.
- Exists가 없는 0은 일반 객체가 아니라 객체가 없음을 의미할 수 있습니다.

### 캐릭터의 위치와 집 개체를 혼동하지 마세요.

```vb
# 캐릭터의 위치와 집 개체를 혼동하지 마세요.
#
# 로드된 객체(집, 선박 또는 기타 다중 타일)의 multi 속성을 확인합니다.
# 디자인.
#
# Integer 1는 IsMulti 특성을 가진 아이템입니다. Integer 0 - 공통 항목, mobile, 알 수 없음 또는
# 원격 개체. 이름은 결과를 주택으로 제한하지 않습니다. 배는 1를 제공할 수도 있습니다.
# 팀은 집주인, 지역 또는 지역을 반환하지 않습니다.

SUB Main()
    # self - mobile이므로 첫 번째 결과는 집 내부에서도 0와 같습니다.
    # 디자인을 테스트하려면 자체 serial를 전달하세요. 팀은 주변에 집을 찾고 있지 않습니다
    # 성격.

    VAR selfIsMulti = UO.IsHouse('self')
    VAR selectedIsMulti = UO.IsHouse('lasttarget')
    UO.Print('Self: ' + STR(selfIsMulti))
    UO.Print('Selected object: ' + STR(selectedIsMulti))
END SUB
```

**매개변수 및 실행 설명:**

- self - mobile이므로 첫 번째 결과는 집 내부에서도 0와 같습니다.
- 디자인을 테스트하려면 자체 serial를 전달하세요. 팀은 캐릭터 주변의 집을 찾고 있지 않습니다.

---

[ru](API-UO-IsHouse) · [en](API-UO-IsHouse-en) · [uk](API-UO-IsHouse-uk) · [de](API-UO-IsHouse-de) · [fr](API-UO-IsHouse-fr) · [it](API-UO-IsHouse-it) · [es](API-UO-IsHouse-es) · [zh-tw](API-UO-IsHouse-zh-tw) · [ja](API-UO-IsHouse-ja) · [ko](API-UO-IsHouse-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
