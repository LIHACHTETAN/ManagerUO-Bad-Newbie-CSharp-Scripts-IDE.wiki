# UO.ObjAtLayer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

자신의 캐릭터 장비 중 지정된 레이어에 있는 아이템을 찾습니다.

## 정확한 구문

```text
UO.ObjAtLayer(LayerType:Any) -> Integer
UO.ObjAtLayer(layer:String) -> Any
```

## 매개변수

- `layer` — 필수 인수 1개: 레이어 번호 1..29 또는 아래 목록의 문자열 이름. 숫자 0와 이름 Invalid는 0를 제공합니다. 이름의 대소문자 및 후행 공백은 무시됩니다. 알 수 없는 문자열 이름으로 인해 스크립트 오류가 발생합니다. 숫자 문자열 "1"는 숫자 1를 대체하지 않습니다.
- `LayerType` — 필수 인수 1개: 레이어 번호 1..29 또는 아래 목록의 문자열 이름. 숫자 0와 이름 Invalid는 0를 제공합니다. 이름의 대소문자 및 후행 공백은 무시됩니다. 알 수 없는 문자열 이름으로 인해 스크립트 오류가 발생합니다. 숫자 문자열 "1"는 숫자 1를 대체하지 않습니다.

## 반환값

숫자 형식은 항목에 대해 Integer - serial를 반환하거나 비어 있거나 유효하지 않은 레이어에 대해 0를 반환합니다. 문자열 형식은 항목이 발견되면 "0x40001001" 형식의 String를 반환하고, 그렇지 않으면 Integer 0를 반환합니다. 이는 항목의 ID이며 레이어 번호, graphic/type 또는 수량은 아닙니다. Any 문자열 형식 메타데이터는 두 가지 가능한 결과 유형을 반영합니다.

## 동작

- 로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동하는 일도 없습니다.
- 결과는 읽는 순간을 가리킨다. WAIT 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.
- self 장비 데이터를 확인하는 중입니다. 팀에서는 가방을 개봉하거나, 물품을 올려 놓거나, 검사 요청을 보내지 않습니다.
- 1..29 외부의 숫자는 256로의 모듈로 변환 없이 0를 제공합니다. 예를 들어 257는 오른손을 선택할 수 없습니다.
- 지원되는 모든 숫자 레이어 및 문자열 이름:
- 1 OneHanded/Rhand/RightHand; 2 TwoHanded/Lhand/LeftHand; 3 Shoes; 4 Pants; 5 Shirt; 6 Helmet/Hat; 7 Gloves; 8 Ring; 9 Talisman; 10 Necklace/Neck.
- 11 Hair; 12 Waist; 13 Torso; 14 Bracelet/Brace; 15 Face; 16 Beard; 17 Tunic; 18 Earrings/Ear; 19 Arms; 20 Cloak.
- 21 Backpack/Bpack/BackpackLayer; 22 Robe; 23 Skirt; 24 Legs; 25 Mount; 26 ShopBuyRestock/Rstk; 27 ShopBuy/NRstk; 28 ShopSell/Sell; 29 Bank.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ObjAtLayer

자신의 캐릭터 장비 중 지정된 레이어에 있는 아이템을 찾습니다.

등록된 양식:
```text
UO.ObjAtLayer(layer:String) -> Any
UO.ObjAtLayer(LayerType:Any) -> Integer
```

로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동하는 일도 없습니다.

테스트된 조각 C#:
```csharp
public InjectionValue ObjAtLayer(string layer)
        {
            var id = bridge.ObjAtLayer(ConvertLayer(layer));
            if (id == 0)
                return InjectionValue.Zero;

            return new InjectionValue("0x" + id.ToString("X8"));
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ObjAtLayer`.

#### 2. ExecuteClientApiCompatibility

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

결과는 읽는 순간을 가리킨다. WAIT 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.

테스트된 조각 C#:
```csharp
case "objatlayer":
                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String
                        ? GetObject(ObjAtLayer(Text(0))) : bridge.ObjAtLayer(Arg(0)));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 3. GetObject

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

self 장비 데이터를 확인하는 중입니다. 팀에서는 가방을 개봉하거나, 물품을 올려 놓거나, 검사 요청을 보내지 않습니다.

테스트된 조각 C#:
```csharp
private int GetObject(InjectionValue name)
        {
            if (TryGetObject(name, out int id))
                return id;
            return -1;
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetObject`.

#### 4. GetObject

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

1..29 외부의 숫자는 256로의 모듈로 변환 없이 0를 제공합니다. 예를 들어 257는 오른손을 선택할 수 없습니다.

테스트된 조각 C#:
```csharp
public int GetObject(string name)
        {
            if (!TryGetObject(name, out int id))
                return 0;

            return id;
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetObject`.

#### 5. GetObject

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

지원되는 모든 숫자 레이어 및 문자열 이름:

테스트된 조각 C#:
```csharp
return GetObject(id);
        }

        private int ConvertClientSearchContainer(InjectionValue value)
        {
            int container;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetObject`.

#### 6. GetObject

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

1 OneHanded/Rhand/RightHand; 2 TwoHanded/Lhand/LeftHand; 3 Shoes; 4 Pants; 5 Shirt; 6 Helmet/Hat; 7 Gloves; 8 Ring; 9 Talisman; 10 Necklace/Neck.

테스트된 조각 C#:
```csharp
public int GetObject(string id)
        {
            if (Objects.TryGet(id, out var value))
                return value;

            if (NumberConversions.TryStr2Int(id, out value))
                return value;

            return 0;
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionRuntime.cs`; 기능 `GetObject`.

#### 7. ObjAtLayer

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

11 Hair; 12 Waist; 13 Torso; 14 Bracelet/Brace; 15 Face; 16 Beard; 17 Tunic; 18 Earrings/Ear; 19 Arms; 20 Cloak.

테스트된 조각 C#:
```csharp
public int ObjAtLayer(int layer) => Invoke(() =>
            layer > (int)Layer.Invalid && layer <= (int)Layer.Bank
                ? (int)(_world.Player?.FindItemByLayer((Layer)layer)?.Serial ?? 0)
                : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `ObjAtLayer`.

숫자 형식은 항목에 대해 Integer - serial를 반환하거나 비어 있거나 유효하지 않은 레이어에 대해 0를 반환합니다. 문자열 형식은 항목이 발견되면 "0x40001001" 형식의 String를 반환하고, 그렇지 않으면 Integer 0를 반환합니다. 이는 항목의 ID이며 레이어 번호, graphic/type 또는 수량은 아닙니다. Any 문자열 형식 메타데이터는 두 가지 가능한 결과 유형을 반영합니다.


## 예제

### 레이어 이름별로 오른쪽에 있는 항목

```vb
# 레이어 이름별로 오른쪽에 있는 항목
#
# 자신의 캐릭터 장비 중 지정된 레이어에 있는 아이템을 찾습니다.
#
# 숫자 형식은 항목에 대해 Integer - serial를 반환하거나 비어 있거나 잘못된 레이어에 대해 0를 반환합니다.
# 문자열 형식은 항목이 발견되면 "0x40001001" 형식의 String를 반환하고, 그렇지 않으면 Integer 0를 반환합니다. 이
# 레이어 번호, graphic/type 또는 수량이 아닌 항목의 ID입니다. 메타데이터 Any 문자열 형식
# 두 가지 가능한 결과 유형을 반영합니다.

SUB Main()
    # Rhand는 1 레이어를 선택합니다. 성공하면 hand — hex-string; 없는 경우 숫자 0.
    # STR를 사용하면 가능한 두 가지 유형을 모두 표시할 수 있습니다. 결과는 graphic 무기로 착각할 수 없습니다.

    VAR hand = UO.ObjAtLayer('Rhand')
    IF hand <> 0 THEN
        UO.Print('Right hand serial: ' + STR(hand))
    ELSE
        UO.Print('Right hand is empty or unavailable')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- Rhand는 1 레이어를 선택합니다. 성공하면 hand — hex-string; 없는 경우 숫자 0.
- STR를 사용하면 가능한 두 가지 유형을 모두 표시할 수 있습니다. 결과는 graphic 무기로 착각할 수 없습니다.

### 번호 레이어 및 항목 속성

```vb
# 번호 레이어 및 항목 속성
#
# 자신의 캐릭터 장비 중 지정된 레이어에 있는 아이템을 찾습니다.
#
# 숫자 형식은 항목에 대해 Integer - serial를 반환하거나 비어 있거나 잘못된 레이어에 대해 0를 반환합니다.
# 문자열 형식은 항목이 발견되면 "0x40001001" 형식의 String를 반환하고, 그렇지 않으면 Integer 0를 반환합니다. 이
# 레이어 번호, graphic/type 또는 수량이 아닌 항목의 ID입니다. 메타데이터 Any 문자열 형식
# 두 가지 가능한 결과 유형을 반영합니다.

SUB Main()
    # 숫자 2는 TwoHanded를 선택합니다. 이 양식은 항상 Integer를 반환합니다.
    # Exists는 항목의 속성을 읽을 수 있는지 확인합니다. GetGraphic는 별도의 반환
    # type.

    VAR item = UO.ObjAtLayer(2)
    IF UO.Exists(item) THEN
        UO.Print('Two-handed layer serial: ' + STR(item))
        UO.Print('Graphic: ' + UO.GetGraphic(item))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 숫자 2는 TwoHanded를 선택합니다. 이 양식은 항상 Integer를 반환합니다.
- Exists는 항목의 속성을 읽을 수 있는지 확인합니다. GetGraphic는 별도의 type를 반환합니다.

### 배낭을 챙겨서 유효하지 않은 레이어가 있는지 확인하세요

```vb
# 배낭을 챙겨서 유효하지 않은 레이어가 있는지 확인하세요
#
# 자신의 캐릭터 장비 중 지정된 레이어에 있는 아이템을 찾습니다.
#
# 숫자 형식은 항목에 대해 Integer - serial를 반환하거나 비어 있거나 잘못된 레이어에 대해 0를 반환합니다.
# 문자열 형식은 항목이 발견되면 "0x40001001" 형식의 String를 반환하고, 그렇지 않으면 Integer 0를 반환합니다. 이
# 레이어 번호, graphic/type 또는 수량이 아닌 항목의 ID입니다. 메타데이터 Any 문자열 형식
# 두 가지 가능한 결과 유형을 반영합니다.

SUB Main()
    # 21 - 레이어 Backpack; 결과적으로 장비를 적재하기 전에 0가 가능합니다.
    # 257는 목록 외부에 있으며 항상 0를 제공합니다. 이는 1 레이어에 대한 대체 지정이 아닙니다.

    VAR bag = UO.ObjAtLayer(21)
    VAR invalid = UO.ObjAtLayer(257)
    UO.Print('Backpack serial: ' + STR(bag))
    UO.Print('Invalid layer: ' + STR(invalid))
END SUB
```

**매개변수 및 실행 설명:**

- 21 - 레이어 Backpack; 결과적으로 장비를 적재하기 전에 0가 가능합니다.
- 257는 목록 외부에 있으며 항상 0를 제공합니다. 이는 1 레이어에 대한 대체 지정이 아닙니다.

---

[ru](API-UO-ObjAtLayer) · [en](API-UO-ObjAtLayer-en) · [uk](API-UO-ObjAtLayer-uk) · [de](API-UO-ObjAtLayer-de) · [fr](API-UO-ObjAtLayer-fr) · [it](API-UO-ObjAtLayer-it) · [es](API-UO-ObjAtLayer-es) · [zh-tw](API-UO-ObjAtLayer-zh-tw) · [ja](API-UO-ObjAtLayer-ja) · [ko](API-UO-ObjAtLayer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
