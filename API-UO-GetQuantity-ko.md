# UO.GetQuantity

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

하나의 항목 스택에 있는 단위 수를 읽습니다.

## 정확한 구문

```text
UO.GetQuantity(ObjID:Any) -> Any
UO.GetQuantity(id:Integer) -> Integer
UO.GetQuantity(id:String) -> Integer
```

## 매개변수

- `id` — graphic/type가 아닌 Serial/ID 개체입니다. 숫자, hex-문자열, 표준 이름 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse 또는 이름 AddObject. 별칭을 설정해야 합니다. 존재 여부는 Exists로 확인됩니다. 인수가 없는 등록 양식은 self를 사용합니다. 이 명령에는 id가 필요합니다.
- `ObjID` — graphic/type가 아닌 Serial/ID 개체입니다. 숫자, hex-문자열, 표준 이름 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse 또는 이름 AddObject. 별칭을 설정해야 합니다. 존재 여부는 Exists로 확인됩니다. 인수가 없는 등록 양식은 self를 사용합니다. 이 명령에는 id가 필요합니다.

## 반환값

Integer — 특정 항목의 Amount 필드입니다. 1000 단위 스택은 일반적으로 1000를 반환합니다. 단일 항목 - 1. 알 수 없는 serial 및 문자의 경우 0가 반환됩니다. 이는 상자에 있는 하위 항목의 개수도 아니고 MassMove 명령의 items 제한도 아닙니다.

## 동작

- 클라이언트에 이미 알려진 최신 데이터를 읽습니다. 업데이트 요청이 서버로 전송되지 않습니다.
- 알 수 없는 개체와 아직 검색되지 않은 속성은 null/빈 값을 가질 수 있습니다. Exists 및 특정 동작의 조건을 확인하세요.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. GetQuantity

하나의 항목 스택에 있는 단위 수를 읽습니다. 클라이언트에 이미 알려진 최신 데이터를 읽습니다. 업데이트 요청이 서버로 전송되지 않습니다. 알 수 없는 개체와 아직 검색되지 않은 속성은 null/빈 값을 가질 수 있습니다. Exists 및 특정 동작의 조건을 확인하세요.

```csharp
public int GetQuantity(string id) => GetQuantity(GetObject(id));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetQuantity`.

#### 2. GetQuantity

`GetQuantity` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `GetQuantity`가 호출됩니다.

```csharp
public int GetQuantity(int id) => bridge.GetQuantity(id);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetQuantity`.

#### 3. ExecuteClientApiCompatibility

`ExecuteClientApiCompatibility` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `GetQuantity`가 호출됩니다.

```csharp
case "getquantity": return new InjectionValue(bridge.GetQuantity(Arg(0)));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 4. GetQuantity

`GetQuantity` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetQuantity(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item && !item.IsDestroyed ? item.Amount : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetQuantity`.

외부 명령의 결과: Integer - 특정 항목의 필드 Amount. 1000 단위 스택은 일반적으로 1000를 반환합니다. 단일 항목 - 1. 알 수 없는 serial 및 문자의 경우 0가 반환됩니다. 이는 상자에 있는 하위 항목의 개수도 아니고 MassMove 명령의 items 제한도 아닙니다.


## 예제

### 발견된 스택의 크기 보기

```vb
# 발견된 스택의 크기 보기
#
# 하나의 항목 스택에 있는 단위 수를 읽습니다.
#
# Integer — 특정 항목의 Amount 필드입니다. 1000 단위 스택은 일반적으로 1000를 반환합니다. 단일 항목 - 1. 알 수 없는 serial 및 문자의
# 경우 0가 반환됩니다. 이는 상자에 있는 하위 항목의 개수도 아니고 MassMove 명령의 items 제한도 아닙니다.

SUB Main()
    # FindType는 배낭에서 모든 색상의 type 금을 찾고 있습니다.
    # gold에는 하나의 serial가 포함되어 있으므로 amount는 발견된 하나의 스택에만 적용됩니다.

    # FindType는 배낭에서 모든 색상의 type 금을 찾고 있습니다.
    VAR gold = UO.FindType(0x0EED, -1, 'backpack')
    IF gold <> '' THEN
        VAR amount = UO.GetQuantity(gold)
        UO.Print('Units in this stack: ' + STR(amount))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- FindType는 배낭에서 모든 색상의 type 금을 찾고 있습니다.
- gold에는 하나의 serial가 포함되어 있으므로 amount는 발견된 하나의 스택에만 적용됩니다.

### 최소 수량 확인

```vb
# 최소 수량 확인
#
# 하나의 항목 스택에 있는 단위 수를 읽습니다.
#
# Integer — 특정 항목의 Amount 필드입니다. 1000 단위 스택은 일반적으로 1000를 반환합니다. 단일 항목 - 1. 알 수 없는 serial 및 문자의
# 경우 0가 반환됩니다. 이는 상자에 있는 하위 항목의 개수도 아니고 MassMove 명령의 items 제한도 아닙니다.

SUB Main()
    # id=sample - 마지막으로 사용한 아이템.
    # 50는 이 스택에 있는 것을 의미합니다. 개별 items의 50는 여기에 계산되지 않습니다.

    # id=sample - 마지막으로 사용한 아이템.
    VAR sample = UO.GetSerial('lastobject')
    IF UO.Exists(sample) THEN
        IF UO.GetQuantity(sample) >= 50 THEN
            UO.Print('At least 50 units in this item')
        END IF
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- id=sample - 마지막으로 사용한 아이템.
- 50는 이 스택에 있는 것을 의미합니다. 개별 items의 50는 여기에 계산되지 않습니다.

### 스택 수와 단위 수 구별

```vb
# 스택 수와 단위 수 구별
#
# 하나의 항목 스택에 있는 단위 수를 읽습니다.
#
# Integer — 특정 항목의 Amount 필드입니다. 1000 단위 스택은 일반적으로 1000를 반환합니다. 단일 항목 - 1. 알 수 없는 serial 및 문자의
# 경우 0가 반환됩니다. 이는 상자에 있는 하위 항목의 개수도 아니고 MassMove 명령의 items 제한도 아닙니다.

SUB Main()
    # FindCount는 마지막 검색 결과를 나타냅니다. GetQuantity - 하나의 serial로.
    # 숫자는 크게 다를 수 있습니다. MassMove quantity는 스택을 포함하여 전체 items를 제한합니다.

    # FindCount는 마지막 검색 결과를 나타냅니다. GetQuantity - 하나의 serial로.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    VAR stacks = UO.FindCount()
    IF item <> '' THEN
        VAR units = UO.GetQuantity(item)
        UO.Print('Matching items: ' + STR(stacks))
        UO.Print('Units in selected item: ' + STR(units))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- FindCount는 마지막 검색 결과를 나타냅니다. GetQuantity - 하나의 serial로.
- 숫자는 크게 다를 수 있습니다. MassMove quantity는 스택을 포함하여 전체 items를 제한합니다.

---

[ru](API-UO-GetQuantity) · [en](API-UO-GetQuantity-en) · [uk](API-UO-GetQuantity-uk) · [de](API-UO-GetQuantity-de) · [fr](API-UO-GetQuantity-fr) · [it](API-UO-GetQuantity-it) · [es](API-UO-GetQuantity-es) · [zh-tw](API-UO-GetQuantity-zh-tw) · [ja](API-UO-GetQuantity-ja) · [ko](API-UO-GetQuantity-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
