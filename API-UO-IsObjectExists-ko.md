# UO.IsObjectExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

클라이언트의 로컬 세계에 삭제되지 않은 개체가 있는지 확인합니다.

## 정확한 구문

```text
UO.IsObjectExists(ObjID:Any) -> Integer
```

## 매개변수

- `id` — 특정 개체의 필수 serial/ID: Integer, hex-문자열 또는 별칭 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 또는 이름 AddObject. 이것은 graphic/type가 아닙니다. 지정되지 않은 이름은 0로 확인됩니다. 이 명령은 새로운 target를 열지 않습니다.
- `ObjID` — 특정 개체의 필수 serial/ID: Integer, hex-문자열 또는 별칭 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 또는 이름 AddObject. 이것은 graphic/type가 아닙니다. 지정되지 않은 이름은 0로 확인됩니다. 이 명령은 새로운 target를 열지 않습니다.

## 반환값

Integer 1 - serial는 이제 로드된 항목 또는 mobile로 확인됩니다. Integer 0 - 개체가 클라이언트에 알려지지 않았거나 삭제되었거나 별칭이 설정되지 않았습니다. 이는 객체의 존재에 대한 서버 응답이 아닙니다. 가시 영역 외부의 항목이 서버에 존재할 수 있으며 여기에 0를 제공할 수 있습니다.

논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

## 동작

- 로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동하는 일도 없습니다.
- 결과는 읽는 순간을 가리킨다. WAIT 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

클라이언트의 로컬 세계에 삭제되지 않은 개체가 있는지 확인합니다.

등록된 양식:
```text
UO.IsObjectExists(ObjID:Any) -> Integer
```

로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동하는 일도 없습니다.

테스트된 조각 C#:
```csharp
case "isobjectexists": return new InjectionValue(bridge.Exists(Arg(0)));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. Exists

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

결과는 읽는 순간을 가리킨다. WAIT 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.

테스트된 조각 C#:
```csharp
public int Exists(int id) => Invoke(() => _world.Get((uint)id) != null ? 1 : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `Exists`.

Integer 1 - serial는 이제 로드된 항목 또는 mobile로 확인됩니다. Integer 0 - 개체가 클라이언트에 알려지지 않았거나 삭제되었거나 별칭이 설정되지 않았습니다. 이는 객체의 존재에 대한 서버 응답이 아닙니다. 가시 영역 외부의 항목이 서버에 존재할 수 있으며 여기에 0를 제공할 수 있습니다.


## 예제

### 배낭 사용 가능 여부 확인

```vb
# 배낭 사용 가능 여부 확인
#
# 클라이언트의 로컬 세계에 삭제되지 않은 개체가 있는지 확인합니다.
#
# Integer 1 - serial는 이제 로드된 항목 또는 mobile로 확인됩니다. Integer 0 - 물체
# 클라이언트에 알려지지 않았거나 삭제되었거나 별칭이 설치되지 않았습니다. 이것은 존재에 대한 서버 응답이 아닙니다.
# object: 가시 영역 외부의 개체가 서버에 존재할 수 있으며 여기에 0를 제공합니다.

SUB Main()
    # backpack 인수는 자신의 캐릭터 배낭 serial에 대한 별칭입니다.
    # 1는 배낭의 내용물이 이미 완전히 접수되었거나 개봉되었음을 의미하지 않습니다.

    VAR present = UO.IsObjectExists('backpack')
    IF present THEN
        UO.Print('Backpack is loaded')
    ELSE
        UO.Print('Backpack is unavailable')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- backpack 인수는 자신의 캐릭터 배낭 serial에 대한 별칭입니다.
- 1는 배낭의 내용물이 이미 완전히 접수되었거나 개봉되었음을 의미하지 않습니다.

### 저장된 serial를 다시 확인하세요.

```vb
# 저장된 serial를 다시 확인하세요.
#
# 클라이언트의 로컬 세계에 삭제되지 않은 개체가 있는지 확인합니다.
#
# Integer 1 - serial는 이제 로드된 항목 또는 mobile로 확인됩니다. Integer 0 - 물체
# 클라이언트에 알려지지 않았거나 삭제되었거나 별칭이 설치되지 않았습니다. 이것은 존재에 대한 서버 응답이 아닙니다.
# object: 가시 영역 외부의 개체가 서버에 존재할 수 있으며 여기에 0를 제공합니다.

SUB Main()
    # target는 특정 serial를 저장합니다. 새 값 lasttarget는 이를 대체하지 않습니다.
    # 500 ms 동안 일시 중지된 후 개체가 표시되지 않을 수 있으므로 검사가 다시 수행됩니다.

    VAR target = UO.GetSerial('lasttarget')
    WAIT(500)
    IF UO.IsObjectExists(target) THEN
        UO.Print(UO.GetName(target))
    ELSE
        UO.Print('Saved target is no longer loaded')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- target는 특정 serial를 저장합니다. 새 값 lasttarget는 이를 대체하지 않습니다.
- 500 ms 동안 일시 중지된 후 개체가 표시되지 않을 수 있으므로 검사가 다시 수행됩니다.

### ID 형식과 객체 존재 구별

```vb
# ID 형식과 객체 존재 구별
#
# 클라이언트의 로컬 세계에 삭제되지 않은 개체가 있는지 확인합니다.
#
# Integer 1 - serial는 이제 로드된 항목 또는 mobile로 확인됩니다. Integer 0 - 물체
# 클라이언트에 알려지지 않았거나 삭제되었거나 별칭이 설치되지 않았습니다. 이것은 존재에 대한 서버 응답이 아닙니다.
# object: 가시 영역 외부의 개체가 서버에 존재할 수 있으며 여기에 0를 제공합니다.

SUB Main()
    # GetSerial는 개체가 없더라도 숫자 1073746484를 0x40001234로 형식화합니다.
    # 다음 확인에서만 현재 로컬 세계에 이 serial가 있음을 보고합니다.

    VAR serial = UO.GetSerial('1073746484')
    UO.Print('Serial: ' + serial)
    VAR present = UO.IsObjectExists(serial)
    UO.Print('Present 1/0: ' + STR(present))
END SUB
```

**매개변수 및 실행 설명:**

- GetSerial는 개체가 없더라도 숫자 1073746484를 0x40001234로 형식화합니다.
- 다음 확인에서만 현재 로컬 세계에 이 serial가 있음을 보고합니다.

---

[ru](API-UO-IsObjectExists) · [en](API-UO-IsObjectExists-en) · [uk](API-UO-IsObjectExists-uk) · [de](API-UO-IsObjectExists-de) · [fr](API-UO-IsObjectExists-fr) · [it](API-UO-IsObjectExists-it) · [es](API-UO-IsObjectExists-es) · [zh-tw](API-UO-IsObjectExists-zh-tw) · [ja](API-UO-IsObjectExists-ja) · [ko](API-UO-IsObjectExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
