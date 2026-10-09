# UO.IsContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

로드된 항목의 tiledata 그래픽 유형에서 Container 플래그를 확인합니다.

## 정확한 구문

```text
UO.IsContainer(ObjID:Any) -> Integer
```

## 매개변수

- `ObjID` — 특정 개체의 필수 serial/ID: Integer, hex-문자열 또는 별칭 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 또는 이름 AddObject. 이것은 graphic/type가 아닙니다. 지정되지 않은 이름은 0로 확인됩니다. 이 명령은 새로운 target를 열지 않습니다.

## 반환값

Integer 1 - 알려진 항목의 graphic 데이터에 컨테이너 속성이 있습니다. Integer 0 - 해당 기호가 없습니다. 개체는 mobile이며 알 수 없거나 삭제되었습니다. 이는 용기에 담긴 물건의 개수도 아니고, 열린 검프의 표시도 아니며, 내용물에 대한 접근 확인도 아닙니다.

논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

## 동작

- 로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동하는 일도 없습니다.
- 결과는 읽는 순간을 가리킨다. WAIT 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

로드된 항목의 tiledata 그래픽 유형에서 Container 플래그를 확인합니다.

등록된 양식:
```text
UO.IsContainer(ObjID:Any) -> Integer
```

로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동하는 일도 없습니다.

테스트된 조각 C#:
```csharp
case "iscontainer": return new InjectionValue(bridge.IsContainer(Arg(0)));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. IsContainer

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

결과는 읽는 순간을 가리킨다. WAIT 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.

테스트된 조각 C#:
```csharp
public int IsContainer(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.ItemData.IsContainer == true ? 1 : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `IsContainer`.

Integer 1 - 알려진 항목의 graphic 데이터에 컨테이너 속성이 있습니다. Integer 0 - 해당 기호가 없습니다. 개체는 mobile이며 알 수 없거나 삭제되었습니다. 이는 용기에 담긴 물건의 개수도 아니고, 열린 검프의 표시도 아니며, 내용물에 대한 접근 확인도 아닙니다.


## 예제

### 마지막으로 사용한 항목 확인

```vb
# 마지막으로 사용한 항목 확인
#
# 로드된 항목의 tiledata 그래픽 유형에서 Container 플래그를 확인합니다.
#
# Integer 1 - 알려진 항목의 graphic 데이터에 컨테이너 속성이 있습니다. Integer 0 —
# 그러한 표시가 없으면 개체는 mobile이며 알 수 없거나 삭제되었습니다. 안에 있는 물건의 개수가 아니라
# 열린 검프의 표시가 아니며 내용물에 대한 접근 확인이 아닌 용기입니다.

SUB Main()
    # item는 type가 아니라 객체 lastobject의 serial입니다.
    # 이 명령은 컨테이너 속성만 읽고 열지는 않습니다.

    VAR item = UO.GetSerial('lastobject')
    IF UO.IsContainer(item) THEN
        UO.Print('Known container: ' + item)
    ELSE
        UO.Print('Not a known container')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- item는 type가 아니라 객체 lastobject의 serial입니다.
- 이 명령은 컨테이너 속성만 읽고 열지는 않습니다.

### 검색하기 전에 컨테이너를 선택하세요

```vb
# 검색하기 전에 컨테이너를 선택하세요
#
# 로드된 항목의 tiledata 그래픽 유형에서 Container 플래그를 확인합니다.
#
# Integer 1 - 알려진 항목의 graphic 데이터에 컨테이너 속성이 있습니다. Integer 0 —
# 그러한 표시가 없으면 개체는 mobile이며 알 수 없거나 삭제되었습니다. 안에 있는 물건의 개수가 아니라
# 열린 검프의 표시가 아니며 내용물에 대한 접근 확인이 아닌 용기입니다.

SUB Main()
    # bag를 미리 선택해야 하며 그 내용을 클라이언트에게 알려야 합니다.
    # FindType는 type 골드, hue 및 serial 컨테이너를 받습니다. 빈 결과는 증명되지 않습니다
    # 서버 컨테이너가 비어 있다는 것입니다.

    VAR bag = UO.GetSerial('lasttarget')
    IF UO.IsContainer(bag) THEN
        VAR found = UO.FindType(0x0EED, -1, bag)
        UO.Print('Known gold item: ' + found)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- bag를 미리 선택해야 하며 그 내용을 클라이언트에게 알려야 합니다.
- FindType는 type 골드, hue 및 serial 컨테이너를 받습니다. 빈 결과는 서버 컨테이너가 비어 있음을 증명하지 않습니다.

### 가용성 및 분류를 별도로 확인

```vb
# 가용성 및 분류를 별도로 확인
#
# 로드된 항목의 tiledata 그래픽 유형에서 Container 플래그를 확인합니다.
#
# Integer 1 - 알려진 항목의 graphic 데이터에 컨테이너 속성이 있습니다. Integer 0 —
# 그러한 표시가 없으면 개체는 mobile이며 알 수 없거나 삭제되었습니다. 안에 있는 물건의 개수가 아니라
# 열린 검프의 표시가 아니며 내용물에 대한 접근 확인이 아닌 용기입니다.

SUB Main()
    # Exists와 IsContainer는 동일한 serial에 대한 서로 다른 질문에 답합니다.
    # tiledata가 부적합하거나 아직 사용할 수 없는 경우 분류가 예상과 다를 수 있습니다. 아니
    # 가슴에 대한 권리를 확인하는 데 사용하십시오.

    VAR bag = UO.GetSerial('backpack')
    VAR exists = UO.Exists(bag)
    VAR container = UO.IsContainer(bag)
    UO.Print('Loaded: ' + STR(exists))
    UO.Print('Container flag: ' + STR(container))
END SUB
```

**매개변수 및 실행 설명:**

- Exists와 IsContainer는 동일한 serial에 대한 서로 다른 질문에 답합니다.
- tiledata가 부적합하거나 아직 사용할 수 없는 경우 분류가 예상과 다를 수 있습니다. 가슴 권리를 확인하는 데 사용하지 마십시오.

---

[ru](API-UO-IsContainer) · [en](API-UO-IsContainer-en) · [uk](API-UO-IsContainer-uk) · [de](API-UO-IsContainer-de) · [fr](API-UO-IsContainer-fr) · [it](API-UO-IsContainer-it) · [es](API-UO-IsContainer-es) · [zh-tw](API-UO-IsContainer-zh-tw) · [ja](API-UO-IsContainer-ja) · [ko](API-UO-IsContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
