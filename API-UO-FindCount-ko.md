# UO.FindCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

검색 객체 수 또는 ID로 지정한 스택의 수량을 읽습니다.

## 정확한 구문

```text
UO.FindCount() -> Integer
UO.FindCount(id:Any) -> Integer
```

## 매개변수

- `id` — FindCount에서만 생략할 수 있습니다. 아이템의 serial: Integer, 10진수/16진수 문자열, lasttarget, lastobject, backpack 또는 AddObject 이름입니다. graphic/type이 아닌 ID를 전달합니다. 알 수 없는 이름은 0입니다. self는 캐릭터이므로 여기서는 0입니다. 생략하면 검색 객체 수를 읽습니다.

## 반환값

Integer — FindCount()는 찾은 객체 수이며 스택 하나를 item 하나로 셉니다. FindCount(id)는 해당 아이템의 현재 Amount입니다. 알 수 없거나 삭제된 ID 및 캐릭터는 0입니다. 겹칠 수 없는 물품은 보통 Amount=1입니다. ID, type 또는 Boolean이 아닙니다.

## 동작

- 일반 FindType(인수 1–5개), FindTypeEx 및 Count/CountEx/CountGround는 이 스크립트의 검색 결과를 교체합니다. 일치 항목이 없으면 결과를 비웁니다. 다음 검색 후에도 쓸 값은 먼저 저장하세요.
- 이 호출은 검색, 컨테이너 열기, 아이템 이동, 패킷 전송을 하지 않고 클라이언트에 로드된 데이터를 읽습니다. FindCount(id)는 이전 검색이 필요 없고 검색 결과를 바꾸지 않습니다.
- FindItem/FindCount()/FindFullQuantity는 검색 시점의 기록입니다. FindQuantity와 FindCount(id)는 현재 수량을 읽으므로 검색 후 아이템의 변경이나 소멸을 반영합니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. FindCount

ID가 전달되면 지정된 스택에 있는 1의 수를 읽습니다. 인수가 없는 형식은 마지막 검색의 개체 수라는 별도의 의미를 유지합니다. 이 단계에서는 `FindCount`가 호출됩니다. FindCount(id)는 GetQuantity(id)를 읽는 것과 동일하며 검색을 트리거하지 않으며 FindItem/FindCount()/FindFullQuantity/GetFoundItems를 수정하지 않습니다. ID는 type가 아닌 특정 아이템의 serial를 의미합니다. 수량 변경은 FindCount(id)에 대한 다음 호출에 반영됩니다. 제거된 품목의 수량은 0입니다. 다른 스택을 자동으로 검색하지 않습니다. 인수가 없는 원래 호환성은 유지됩니다. FindCount()는 개체 수를 계산합니다. Stealth 도움말:  ; FindQuantity()는 발견된 하나의 스택을 읽고, FindFullQuantity()는 마지막 검색의 스택을 합산합니다. 데이터는 이 스크립트의 마지막 일반 검색에 속합니다. 1–5 인수를 사용하는 FindType, FindTypeEx, Count/CountEx/CountGround는 ​​결과를 바꿉니다. 이 스냅샷을 변경하는 데는 고급 필터링된 문자 명령이 필요하지 않습니다. 일치하는 항목이 없는 새 검색은 FindItem, FindCount 및 FindFullQuantity를 재설정하고 GetFoundItems를 지웁니다. 결과를 읽는 것만으로는 새로운 검색이 실행되지 않습니다.

```csharp
public int FindCount() => bridge.FindCount();
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `FindCount`.

#### 2. FindCount

`FindCount` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `GetQuantity`가 호출됩니다.

```csharp
public int FindCount(InjectionValue id) => bridge.GetQuantity(GetObject(id));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `FindCount`.

#### 3. FindCount

`FindCount` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int FindCount() => _findCount;
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `FindCount`.

#### 4. GetQuantity

`GetQuantity` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetQuantity(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item && !item.IsDestroyed ? item.Amount : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetQuantity`.

외부 명령의 결과: Integer: FindCount(id) - 지정된 스택(Amount)의 장치 수; 일반적인 단일 항목은 1를 제공하고, 알 수 없거나 제거된 항목, 잘못된 별칭 또는 Mobile는 0를 제공합니다. ID가 없는 FindCount()는 마지막 검색의 개체 수입니다. 하나의 스택은 Amount에 관계없이 하나의 개체로 간주됩니다. 예를 들어 20, 50 및 100의 3개 스택: FindCount()=3, FindCount(두 번째 스택의 ID)=50, FindFullQuantity()=170.


## 예제

### 금화 검색 결과 읽기

```vb
# 금화 검색 결과 읽기
#
# 검색 객체 수 또는 ID로 지정한 스택의 수량을 읽습니다.
#
# Integer — FindCount()는 찾은 객체 수이며 스택 하나를 item 하나로 셉니다. FindCount(id)는 해당 아이템의 현재 Amount입니다. 알 수
# 없거나 삭제된 ID 및 캐릭터는 0입니다. 겹칠 수 없는 물품은 보통 Amount=1입니다. ID, type 또는 Boolean이 아닙니다.

SUB Main()
    # type=0x0EED는 금화, color=-1은 모든 색입니다. 이 FindType 형식에서 backpack은 배낭의 바로 아래 내용물입니다. value에 결과를
    # 저장하고 STR로 표시합니다.

    UO.FindType(0x0EED, -1, 'backpack')
    VAR value = UO.FindCount()
    UO.Print(STR(value))
END SUB
```

**매개변수 및 실행 설명:**

- type=0x0EED는 금화, color=-1은 모든 색입니다. 이 FindType 형식에서 backpack은 배낭의 바로 아래 내용물입니다. value에 결과를 저장하고 STR로 표시합니다.

### 객체, 스택, 합계 비교

```vb
# 객체, 스택, 합계 비교
#
# 검색 객체 수 또는 ID로 지정한 스택의 수량을 읽습니다.
#
# Integer — FindCount()는 찾은 객체 수이며 스택 하나를 item 하나로 셉니다. FindCount(id)는 해당 아이템의 현재 Amount입니다. 알 수
# 없거나 삭제된 ID 및 캐릭터는 0입니다. 겹칠 수 없는 물품은 보통 Amount=1입니다. ID, type 또는 Boolean이 아닙니다.

SUB Main()
    # 네 번 모두 같은 검색 뒤에 읽습니다. 50개짜리 두 스택이면 객체 수=2, 첫 스택=50, 합계=100입니다. FindItem은 첫 스택의 고유 ID이며 type이
    # 아닙니다.

    UO.FindType(0x0EED, -1, 'backpack')
    UO.Print(STR(UO.FindCount()))
    UO.Print(STR(UO.FindQuantity()))
    UO.Print(STR(UO.FindFullQuantity()))
    UO.Print('0x' + Hex(UO.FindItem()))
END SUB
```

**매개변수 및 실행 설명:**

- 네 번 모두 같은 검색 뒤에 읽습니다. 50개짜리 두 스택이면 객체 수=2, 첫 스택=50, 합계=100입니다. FindItem은 첫 스택의 고유 ID이며 type이 아닙니다.

### 다른 검색 전에 값 보관

```vb
# 다른 검색 전에 값 보관
#
# 검색 객체 수 또는 ID로 지정한 스택의 수량을 읽습니다.
#
# Integer — FindCount()는 찾은 객체 수이며 스택 하나를 item 하나로 셉니다. FindCount(id)는 해당 아이템의 현재 Amount입니다. 알 수
# 없거나 삭제된 ID 및 캐릭터는 0입니다. 겹칠 수 없는 물품은 보통 Amount=1입니다. ID, type 또는 Boolean이 아닙니다.

SUB Main()
    # 첫 type은 금화이고 0x0F7A는 다른 시약입니다. 두 번째 FindType은 결과를 교체합니다. saved는 이전 값을 유지하고 마지막 호출은 새 결과를 읽습니다.

    UO.FindType(0x0EED, -1, 'backpack')
    VAR saved = UO.FindCount()
    UO.FindType(0x0F7A, -1, 'backpack')
    UO.Print(STR(saved))
    UO.Print(STR(UO.FindCount()))
END SUB
```

**매개변수 및 실행 설명:**

- 첫 type은 금화이고 0x0F7A는 다른 시약입니다. 두 번째 FindType은 결과를 교체합니다. saved는 이전 값을 유지하고 마지막 호출은 새 결과를 읽습니다.

### ID로 아이템 직접 읽기

```vb
# ID로 아이템 직접 읽기
#
# 검색 객체 수 또는 ID로 지정한 스택의 수량을 읽습니다.
#
# Integer — FindCount()는 찾은 객체 수이며 스택 하나를 item 하나로 셉니다. FindCount(id)는 해당 아이템의 현재 Amount입니다. 알 수
# 없거나 삭제된 ID 및 캐릭터는 0입니다. 겹칠 수 없는 물품은 보통 Amount=1입니다. ID, type 또는 Boolean이 아닙니다.

SUB Main()
    # lasttarget은 게임에서 이미 선택한 아이템을 가리켜야 합니다. 새 타깃 커서는 나타나지 않습니다. FindCount(id)는 현재 스택을 읽고 아이템이 없으면
    # 0을 반환하며 검색 결과를 유지합니다.

    VAR id = lasttarget
    VAR amount = UO.FindCount(id)
    UO.Print(STR(amount))
END SUB
```

**매개변수 및 실행 설명:**

- lasttarget은 게임에서 이미 선택한 아이템을 가리켜야 합니다. 새 타깃 커서는 나타나지 않습니다. FindCount(id)는 현재 스택을 읽고 아이템이 없으면 0을 반환하며 검색 결과를 유지합니다.

---

[ru](API-UO-FindCount) · [en](API-UO-FindCount-en) · [uk](API-UO-FindCount-uk) · [de](API-UO-FindCount-de) · [fr](API-UO-FindCount-fr) · [it](API-UO-FindCount-it) · [es](API-UO-FindCount-es) · [zh-tw](API-UO-FindCount-zh-tw) · [ja](API-UO-FindCount-ja) · [ko](API-UO-FindCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
