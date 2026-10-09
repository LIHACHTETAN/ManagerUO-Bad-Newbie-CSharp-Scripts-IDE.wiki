# UO.Exists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

클라이언트의 로컬 세계에 삭제되지 않은 개체가 있는지 확인합니다.

## 정확한 구문

```text
UO.Exists(id:Integer) -> Integer
UO.Exists(id:String) -> Integer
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

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. Exists

클라이언트의 로컬 세계에 삭제되지 않은 개체가 있는지 확인합니다. 로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동하는 일도 없습니다. 결과는 읽는 순간을 가리킨다. WAIT 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.

```csharp
public int Exists(string id) => Exists(GetObject(id));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Exists`.

#### 2. Exists

`Exists` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `Exists`가 호출됩니다.

```csharp
public int Exists(int id) => bridge.Exists(id);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Exists`.

#### 3. Exists

`Exists` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `Get`가 호출됩니다.

```csharp
public int Exists(int id) => Invoke(() => _world.Get((uint)id) != null ? 1 : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `Exists`.

외부 명령 요약: Integer 1 - serial는 이제 로드된 항목 또는 mobile로 확인됩니다. Integer 0 - 개체가 클라이언트에 알려지지 않았거나 삭제되었거나 별칭이 설정되지 않았습니다. 이는 객체의 존재에 대한 서버 응답이 아닙니다. 가시 영역 외부의 항목이 서버에 존재할 수 있으며 여기에 0를 제공할 수 있습니다.


## 예제

### 배낭 사용 가능 여부 확인

```vb
# 배낭 사용 가능 여부 확인
#
# 클라이언트의 로컬 세계에 삭제되지 않은 개체가 있는지 확인합니다.
#
# Integer 1 - serial는 이제 로드된 항목 또는 mobile로 확인됩니다. Integer 0 - 개체가 클라이언트에 알려지지 않았거나 삭제되었거나 별칭이
# 설정되지 않았습니다. 이는 객체의 존재에 대한 서버 응답이 아닙니다. 가시 영역 외부의 항목이 서버에 존재할 수 있으며 여기에 0를 제공할 수 있습니다.
#
# 논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF
# result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에
# 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

SUB Main()
    # backpack 인수는 자신의 캐릭터 배낭 serial에 대한 별칭입니다.
    # 1는 배낭의 내용물이 이미 완전히 접수되었거나 개봉되었음을 의미하지 않습니다.

    # backpack 인수는 자신의 캐릭터 배낭 serial에 대한 별칭입니다.
    VAR present = UO.Exists('backpack')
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
# Integer 1 - serial는 이제 로드된 항목 또는 mobile로 확인됩니다. Integer 0 - 개체가 클라이언트에 알려지지 않았거나 삭제되었거나 별칭이
# 설정되지 않았습니다. 이는 객체의 존재에 대한 서버 응답이 아닙니다. 가시 영역 외부의 항목이 서버에 존재할 수 있으며 여기에 0를 제공할 수 있습니다.
#
# 논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF
# result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에
# 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

SUB Main()
    # target는 특정 serial를 저장합니다. 새 값 lasttarget는 이를 대체하지 않습니다.
    # 500 ms 동안 일시 중지된 후 개체가 표시되지 않을 수 있으므로 검사가 다시 수행됩니다.

    # target는 특정 serial를 저장합니다. 새 값 lasttarget는 이를 대체하지 않습니다.
    VAR target = UO.GetSerial('lasttarget')
    WAIT(500)
    IF UO.Exists(target) THEN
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
# Integer 1 - serial는 이제 로드된 항목 또는 mobile로 확인됩니다. Integer 0 - 개체가 클라이언트에 알려지지 않았거나 삭제되었거나 별칭이
# 설정되지 않았습니다. 이는 객체의 존재에 대한 서버 응답이 아닙니다. 가시 영역 외부의 항목이 서버에 존재할 수 있으며 여기에 0를 제공할 수 있습니다.
#
# 논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF
# result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에
# 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

SUB Main()
    # GetSerial는 개체가 없더라도 숫자 1073746484를 0x40001234로 형식화합니다.
    # 다음 확인에서만 현재 로컬 세계에 이 serial가 있음을 보고합니다.

    # GetSerial는 개체가 없더라도 숫자 1073746484를 0x40001234로 형식화합니다.
    VAR serial = UO.GetSerial('1073746484')
    UO.Print('Serial: ' + serial)
    VAR present = UO.Exists(serial)
    UO.Print('Present 1/0: ' + STR(present))
END SUB
```

**매개변수 및 실행 설명:**

- GetSerial는 개체가 없더라도 숫자 1073746484를 0x40001234로 형식화합니다.
- 다음 확인에서만 현재 로컬 세계에 이 serial가 있음을 보고합니다.

---

[ru](API-UO-Exists) · [en](API-UO-Exists-en) · [uk](API-UO-Exists-uk) · [de](API-UO-Exists-de) · [fr](API-UO-Exists-fr) · [it](API-UO-Exists-it) · [es](API-UO-Exists-es) · [zh-tw](API-UO-Exists-zh-tw) · [ja](API-UO-Exists-ja) · [ko](API-UO-Exists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
