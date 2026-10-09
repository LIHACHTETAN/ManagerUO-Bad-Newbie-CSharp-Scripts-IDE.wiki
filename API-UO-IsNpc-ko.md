# UO.IsNpc

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

해당 개체가 mobile:NPC인지, 몬스터인지, self를 포함한 플레이어 캐릭터인지 확인합니다.

## 정확한 구문

```text
UO.IsNpc() -> Integer
UO.IsNpc(ObjID:Any) -> Integer
UO.IsNpc(id:Integer) -> Integer
UO.IsNpc(id:String) -> Integer
```

## 매개변수

- `id` — 특정 개체의 필수 serial/ID: Integer, hex-문자열 또는 별칭 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 또는 이름 AddObject. 이것은 graphic/type가 아닙니다. 지정되지 않은 이름은 0로 확인됩니다. 이 명령은 새로운 target를 열지 않습니다. IsNpc에만 인수가 등록되지 않은 형식도 있습니다. self가 사용됩니다.
- `ObjID` — 특정 개체의 필수 serial/ID: Integer, hex-문자열 또는 별칭 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 또는 이름 AddObject. 이것은 graphic/type가 아닙니다. 지정되지 않은 이름은 0로 확인됩니다. 이 명령은 새로운 target를 열지 않습니다. IsNpc에만 인수가 등록되지 않은 형식도 있습니다. self가 사용됩니다.

## 반환값

Integer 1 - mobile가 삭제되지 않고 로드되었습니다. Integer 0는 serial 또는 원격 개체가 알 수 없는 항목입니다. IsNPC라는 이름은 "비플레이어 캐릭터 전용"을 의미하지 않습니다. 자신의 캐릭터와 다른 플레이어도 1를 제공합니다.

논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

## 동작

- 로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동하는 일도 없습니다.
- 결과는 읽는 순간을 가리킨다. WAIT 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.
- IsNpc 및 IsNPC는 이름이 같고 대소문자를 구분하지 않습니다. 이 결과는 플레이어를 NPC와 확실하게 구별할 수 없습니다. 이 구별 규칙은 서버에 따라 다릅니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. IsNpc

해당 개체가 mobile:NPC인지, 몬스터인지, self를 포함한 플레이어 캐릭터인지 확인합니다.

등록된 양식:
```text
UO.IsNpc() -> Integer
UO.IsNpc(id:Integer) -> Integer
UO.IsNpc(id:String) -> Integer
UO.IsNPC(ObjID:Any) -> Integer
```

로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동하는 일도 없습니다.

테스트된 조각 C#:
```csharp
public int IsNpc() => IsNpc(bridge.Self);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `IsNpc`.

#### 2. IsNpc

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

결과는 읽는 순간을 가리킨다. WAIT 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.

테스트된 조각 C#:
```csharp
public int IsNpc(string id) => IsNpc(GetObject(id));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `IsNpc`.

#### 3. IsNpc

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

IsNpc 및 IsNPC는 이름이 동일하며 대소문자를 구분하지 않습니다. 이 결과는 플레이어를 NPC와 확실하게 구별할 수 없습니다. 이 구별 규칙은 서버에 따라 다릅니다.

테스트된 조각 C#:
```csharp
public int IsNpc(int id) => bridge.IsNpc(id);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `IsNpc`.

#### 4. ExecuteClientApiCompatibility

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

IsNpc 및 IsNPC는 이름이 동일하며 대소문자를 구분하지 않습니다. 이 결과는 플레이어를 NPC와 확실하게 구별할 수 없습니다. 이 구별 규칙은 서버에 따라 다릅니다.

테스트된 조각 C#:
```csharp
case "isnpc": return new InjectionValue(bridge.IsNpc(Arg(0)));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 5. IsNpc

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

IsNpc 및 IsNPC는 이름이 동일하며 대소문자를 구분하지 않습니다. 이 결과는 플레이어를 NPC와 확실하게 구별할 수 없습니다. 이 구별 규칙은 서버에 따라 다릅니다.

테스트된 조각 C#:
```csharp
public int IsNpc(int id) => Invoke(() =>
            _world.Mobiles.Get(unchecked((uint)id)) is Mobile mobile && !mobile.IsDestroyed ? 1 : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `IsNpc`.

Integer 1 - mobile가 삭제되지 않고 로드되었습니다. Integer 0는 serial 또는 원격 개체가 알 수 없는 항목입니다. IsNPC라는 이름은 "비플레이어 캐릭터 전용"을 의미하지 않습니다. 자신의 캐릭터와 다른 플레이어도 1를 제공합니다.


## 예제

### 자신의 성격을 확인해보세요

```vb
# 자신의 성격을 확인해보세요
#
# 해당 개체가 mobile:NPC인지, 몬스터인지, self를 포함한 플레이어 캐릭터인지 확인합니다.
#
# Integer 1 - mobile가 삭제되지 않고 로드되었습니다. Integer 0 - serial에 알려지지 않은 아이템 또는
# 원격 개체. IsNPC라는 이름은 "비플레이어 캐릭터 전용"을 의미하지 않습니다.
# 다른 플레이어도 1를 제공합니다.

SUB Main()
    # 빈 괄호는 self를 선택합니다. mobile는 serial 문자가 아닌 1/0입니다.
    # 이 팀은 캐릭터를 배제하지 않습니다.

    VAR mobile = UO.IsNpc()
    IF mobile THEN
        UO.Print('Self is a loaded mobile')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 빈 괄호는 self를 선택합니다. mobile는 serial 문자가 아닌 1/0입니다.
- 이 팀은 캐릭터를 배제하지 않습니다.

### mobile, 물체와 알 수 없는 표적을 구별

```vb
# mobile, 물체와 알 수 없는 표적을 구별
#
# 해당 개체가 mobile:NPC인지, 몬스터인지, self를 포함한 플레이어 캐릭터인지 확인합니다.
#
# Integer 1 - mobile가 삭제되지 않고 로드되었습니다. Integer 0 - serial에 알려지지 않은 아이템 또는
# 원격 개체. IsNPC라는 이름은 "비플레이어 캐릭터 전용"을 의미하지 않습니다.
# 다른 플레이어도 1를 제공합니다.

SUB Main()
    # lasttarget를 미리 선택해야 합니다. Exists는 먼저 알 수 없는 개체를 분리합니다.
    # 두 번째 검사에서는 serial target를 얻습니다. 플레이어를 적으로 분류하지 않습니다.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) = 0 THEN
        UO.Print('Target is not loaded')
    ELSE
        IF UO.IsNPC(target) THEN
            UO.Print('Mobile: NPC or player')
        ELSE
            UO.Print('Loaded item')
        END IF
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- lasttarget를 미리 선택해야 합니다. Exists는 먼저 알 수 없는 개체를 분리합니다.
- 두 번째 검사에서는 serial target를 얻습니다. 플레이어를 적으로 분류하지 않습니다.

### mobile에서만 적중 읽기

```vb
# mobile에서만 적중 읽기
#
# 해당 개체가 mobile:NPC인지, 몬스터인지, self를 포함한 플레이어 캐릭터인지 확인합니다.
#
# Integer 1 - mobile가 삭제되지 않고 로드되었습니다. Integer 0 - serial에 알려지지 않은 아이템 또는
# 원격 개체. IsNPC라는 이름은 "비플레이어 캐릭터 전용"을 의미하지 않습니다.
# 다른 플레이어도 1를 제공합니다.

SUB Main()
    # 먼저 객체 유형을 확인한 다음 클라이언트에 알려진 HP 필드를 읽습니다.
    # 다른 사람의 조회수는 서버에 의해 정규화될 수 있습니다. IsNpc는 전체 상태를 요청하지 않습니다.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR hits = UO.GetHP(target)
        VAR maximum = UO.GetMaxHP(target)
        UO.Print('Known hits: ' + STR(hits) + '/' + STR(maximum))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 먼저 객체 유형을 확인한 다음 클라이언트에 알려진 HP 필드를 읽습니다.
- 다른 사람의 조회수는 서버에 의해 정규화될 수 있습니다. IsNpc는 전체 상태를 요청하지 않습니다.

---

[ru](API-UO-IsNpc) · [en](API-UO-IsNpc-en) · [uk](API-UO-IsNpc-uk) · [de](API-UO-IsNpc-de) · [fr](API-UO-IsNpc-fr) · [it](API-UO-IsNpc-it) · [es](API-UO-IsNpc-es) · [zh-tw](API-UO-IsNpc-zh-tw) · [ja](API-UO-IsNpc-ja) · [ko](API-UO-IsNpc-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
