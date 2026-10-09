# UO.FindQuantity

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

첫 번째 검색 결과의 현재 수량을 읽습니다.

## 정확한 구문

```text
UO.FindQuantity() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

Integer — FindItem()이 가리키는 아이템의 현재 Amount입니다. 존재하는 캐릭터는 1, 없거나 삭제된 객체는 0입니다. 다른 스택은 합산하지 않으며 호출 시점에 읽습니다.

## 동작

- 일반 FindType(인수 1–5개), FindTypeEx 및 Count/CountEx/CountGround는 이 스크립트의 검색 결과를 교체합니다. 일치 항목이 없으면 결과를 비웁니다. 다음 검색 후에도 쓸 값은 먼저 저장하세요.
- 이 호출은 검색, 컨테이너 열기, 아이템 이동, 패킷 전송을 하지 않고 클라이언트에 로드된 데이터를 읽습니다. FindCount(id)는 이전 검색이 필요 없고 검색 결과를 바꾸지 않습니다.
- FindItem/FindCount()/FindFullQuantity는 검색 시점의 기록입니다. FindQuantity와 FindCount(id)는 현재 수량을 읽으므로 검색 후 아이템의 변경이나 소멸을 반영합니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

첫 번째 검색 결과에서 현재 수량을 읽습니다. 이 단계에서는 `FindQuantity`가 호출됩니다. 데이터는 이 스크립트의 마지막 일반 검색에 속합니다. 1–5 인수를 사용하는 FindType, FindTypeEx, Count/CountEx/CountGround는 결과를 바꿉니다. 이 스냅샷을 변경하는 데는 고급 필터링된 문자 명령이 필요하지 않습니다. 일치하는 항목이 없는 새 검색은 FindItem, FindCount 및 FindFullQuantity를 재설정하고 GetFoundItems를 지웁니다. 결과를 읽는 것만으로는 새로운 검색이 실행되지 않습니다.

```csharp
case "findquantity": return new InjectionValue(bridge.FindQuantity());
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. FindQuantity

`FindQuantity` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int FindQuantity() => Invoke(() =>
        {
            Item item = _world.Items.Get(unchecked((uint)_findItem));
            if (item != null && !item.IsDestroyed)
            {
                return item.Amount;
            }

            Mobile mobile = _world.Mobiles.Get(unchecked((uint)_findItem));
            return mobile != null && !mobile.IsDestroyed ? 1 : 0;
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `FindQuantity`.

외부 명령 요약: Integer - 기존 문자의 경우 serial FindItem, 1, 누락/삭제된 개체의 경우 0가 있는 항목의 현재 Amount입니다. 발견된 다른 스택은 누적되지 않습니다. FindFullQuantity와 달리 호출 시 현재 객체에서 수량을 읽습니다.


## 예제

### 금화 검색 결과 읽기

```vb
# 금화 검색 결과 읽기
#
# 첫 번째 검색 결과의 현재 수량을 읽습니다.
#
# Integer — FindItem()이 가리키는 아이템의 현재 Amount입니다. 존재하는 캐릭터는 1, 없거나 삭제된 객체는 0입니다. 다른 스택은 합산하지 않으며
# 호출 시점에 읽습니다.

SUB Main()
    # type=0x0EED는 금화, color=-1은 모든 색입니다. 이 FindType 형식에서 backpack은 배낭의 바로 아래 내용물입니다. value에 결과를
    # 저장하고 STR로 표시합니다.

    UO.FindType(0x0EED, -1, 'backpack')
    VAR value = UO.FindQuantity()
    UO.Print(STR(value))
END SUB
```

**매개변수 및 실행 설명:**

- type=0x0EED는 금화, color=-1은 모든 색입니다. 이 FindType 형식에서 backpack은 배낭의 바로 아래 내용물입니다. value에 결과를 저장하고 STR로 표시합니다.

### 객체, 스택, 합계 비교

```vb
# 객체, 스택, 합계 비교
#
# 첫 번째 검색 결과의 현재 수량을 읽습니다.
#
# Integer — FindItem()이 가리키는 아이템의 현재 Amount입니다. 존재하는 캐릭터는 1, 없거나 삭제된 객체는 0입니다. 다른 스택은 합산하지 않으며
# 호출 시점에 읽습니다.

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
# 첫 번째 검색 결과의 현재 수량을 읽습니다.
#
# Integer — FindItem()이 가리키는 아이템의 현재 Amount입니다. 존재하는 캐릭터는 1, 없거나 삭제된 객체는 0입니다. 다른 스택은 합산하지 않으며
# 호출 시점에 읽습니다.

SUB Main()
    # 첫 type은 금화이고 0x0F7A는 다른 시약입니다. 두 번째 FindType은 결과를 교체합니다. saved는 이전 값을 유지하고 마지막 호출은 새 결과를 읽습니다.

    UO.FindType(0x0EED, -1, 'backpack')
    VAR saved = UO.FindQuantity()
    UO.FindType(0x0F7A, -1, 'backpack')
    UO.Print(STR(saved))
    UO.Print(STR(UO.FindQuantity()))
END SUB
```

**매개변수 및 실행 설명:**

- 첫 type은 금화이고 0x0F7A는 다른 시약입니다. 두 번째 FindType은 결과를 교체합니다. saved는 이전 값을 유지하고 마지막 호출은 새 결과를 읽습니다.

---

[ru](API-UO-FindQuantity) · [en](API-UO-FindQuantity-en) · [uk](API-UO-FindQuantity-uk) · [de](API-UO-FindQuantity-de) · [fr](API-UO-FindQuantity-fr) · [it](API-UO-FindQuantity-it) · [es](API-UO-FindQuantity-es) · [zh-tw](API-UO-FindQuantity-zh-tw) · [ja](API-UO-FindQuantity-ja) · [ko](API-UO-FindQuantity-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
