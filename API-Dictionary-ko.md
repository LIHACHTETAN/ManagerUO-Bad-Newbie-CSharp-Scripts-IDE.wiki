# Dictionary

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

Dictionary()는 키 → 값 컬렉션을 만듭니다. 반환 객체의 메서드를 사용합니다. 숫자 키와 문자열 키, "ore"와 "Ore"는 서로 다릅니다.

## 정확한 구문

```text
Dictionary() -> Object
Dictionary(source:Any) -> Object
```

## 매개변수

- `source` — source: 생략하면 빈 컬렉션입니다. List는 배열 또는 List, Dictionary는 Dictionary를 받습니다. 외부 컨테이너만 복사하고 중첩 참조는 공유합니다.

## 반환값

생성자는 Object:Dictionary를 반환합니다. Item/인덱스/Get은 값, Count는 키 수를 반환합니다. ContainsKey/Remove는 1=TRUE 또는 0=FALSE, Add/Set/Clear는 Unit, Keys/Values는 새 Array를 반환합니다. For Each는 항목 객체를 내보내며 Key()는 키, Value()는 값을 반환합니다.

## 동작

- index / key: List 위치는 0부터 시작하는 정수 숫자이며 Insert는 Count()도 허용합니다. Dictionary 키는 텍스트 또는 유한 숫자입니다. 숫자 1과 1.0은 같은 키이고 텍스트 "1"은 다릅니다.
- value: 초기화된 Basic 값으로 배열이나 컬렉션도 가능합니다. Unit은 저장할 수 없습니다. 숫자 값, 대소문자를 구분하는 문자열 또는 배열/객체 참조 동일성으로 비교합니다.
- fallback: 키가 없으면 Get이 이 대체값을 반환하고 삽입하지 않습니다. fallback 식을 포함한 모든 인수는 메서드 호출 전에 계산합니다.
- Add는 기존 키를 덮어쓰지 않고 거부합니다. Set/인덱스 대입은 생성 또는 교체하며 Item/인덱스 읽기에는 기존 키가 필요합니다. Get은 대체값을 사용합니다. Remove는 키가 없으면 0을 반환하고 Clear는 비웁니다.
- NaN, 무한대, 배열, 객체, Unit은 키가 될 수 없습니다. 키 순서는 보장되지 않습니다. 각 항목은 자신의 키/값 쌍을 유지하며 다음 반복으로 넘어가도 바뀌지 않습니다.
- Keys/Values는 얕은 스냅샷을 만듭니다. 삭제/교체하려면 Keys()를 순회하세요. 사전을 직접 순회하면 항목 객체를 얻습니다.
- 직접 For Each를 실행하는 동안 Set을 포함한 변경을 하면 다음 단계에서 잡을 수 있는 오류가 발생합니다. Try/Finally는 정상적으로 종료합니다. 실패한 수정은 기존 데이터를 유지합니다.
- 별칭과 ByVal 인수는 컬렉션을 공유합니다. 복사와 스냅샷은 외부 컨테이너만 복제합니다. 인덱스 ByRef와 복합 대입은 컨테이너/키를 한 번 계산하며 변수 교체가 저장된 기록 위치를 바꾸지 않습니다.
- 로컬 스크립트 데이터입니다. 메서드는 게임 아이템을 옮기거나 네트워크를 사용하지 않습니다. 하나의 요소로 저장된 아이템 묶음은 한 위치를 차지합니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

Dictionary 생성과 예제의 개체 메서드에 대한 후속 명시적 호출이 분석됩니다. 생성자는 빈 사전을 생성하거나 항목을 복사합니다. Add 및 색인화된 GetAt는 결과 객체에 대해 별도의 작업으로 수행됩니다.

#### 1. BasicDictionary

Dictionary()는 키 → 값 사전을 생성합니다. 수신된 객체에 대해 메서드가 호출됩니다. 숫자 키와 텍스트 키는 다릅니다. "ore"와 "Ore"는 다른 키입니다. index / key: 위치 List는 0의 정수 숫자 값입니다. Insert는 ​​Count()도 허용합니다. 키 Dictionary - 텍스트 또는 최종 번호. 숫자 1 및 1.0는 하나의 키이고 문자열 "1"는 또 다른 키입니다. value: 배열 및 중첩 컬렉션을 포함하여 Basic의 초기화된 값입니다. Unit는 저장할 수 없습니다. 숫자 값, 대소문자 구분 텍스트 또는 배열/객체 참조의 ID가 비교됩니다. fallback: Get는 키가 없으면 추가하지 않고 이 값을 반환합니다. fallback 표현식을 포함한 모든 인수는 메소드가 호출되기 전에 평가됩니다. Add는 기존 키를 덮어쓰지 않지만 오류를 생성합니다. Set 및 키 항목은 값을 추가하거나 대체합니다. Item/index에는 키가 필요하고, Get는 대체 값을 허용합니다. 키가 없으면 Remove는 0를 반환합니다. Clear는 사전을 지웁니다. NaN, 무한대, 배열, 객체 및 Unit는 키로 허용되지 않습니다. 키의 순서는 보장되지 않습니다. 각 검색 항목은 자체 쌍을 저장합니다. 저장된 레코드는 다음 반복에서 변경되지 않습니다. Keys/Values는 얕은 복사본을 반환합니다. 반복할 때 제거/교체하려면 Keys()를 사용하십시오. For Each는 사전 자체를 사용하여 레코드 객체를 생성합니다. Set를 포함하여 즉시 For Each 중에 컬렉션을 변경하면 다음 단계에서 포착 가능한 오류가 발생합니다. Try/Finally가 올바르게 종료됩니다. 실패한 변경은 원래 데이터를 유지합니다. ByVal 별칭과 인수는 공통 컬렉션을 공유합니다. 복사 생성자와 스냅샷은 외부 컨테이너만 복사합니다. 인덱싱된 ByRef 및 복합 할당은 컨테이너/키를 한 번 평가합니다. 변수를 교체해도 쓰기가 리디렉션되지 않습니다. 이는 로컬 스크립트 데이터입니다. 메서드는 게임 내 아이템을 전송하지 않으며 네트워크에 액세스하지 않습니다. 하나의 요소에 의해 저장된 스택은 하나의 목록 위치를 차지합니다.

```csharp
private static InjectionObject BasicDictionary() => new DictionaryObject();
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 기능 `BasicDictionary`.

#### 2. BasicDictionary

`BasicDictionary` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
private static InjectionObject BasicDictionary(InjectionValue source) => new DictionaryObject(source);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 기능 `BasicDictionary`.

#### 3. DictionaryObject

`DictionaryObject` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
internal DictionaryObject() : base("Dictionary")
        {
            Register(new NativeSubrutineDefinition("Add", (Action<InjectionValue, InjectionValue>)Add));
            Register(new NativeSubrutineDefinition("Item", (Func<InjectionValue, InjectionValue>)GetAt));
            Register(new NativeSubrutineDefinition("Set", (Action<InjectionValue, InjectionValue>)SetAt));
            Register(new NativeSubrutineDefinition("Get", (Func<InjectionValue, InjectionValue, InjectionValue>)Get));
            Register(new NativeSubrutineDefinition("Count", (Func<int>)Count));
            Register(new NativeSubrutineDefinition("ContainsKey", (Func<InjectionValue, int>)ContainsKey));
            Register(new NativeSubrutineDefinition("Remove", (Func<InjectionValue, int>)Remove));
            Register(new NativeSubrutineDefinition("Clear", (Action)Clear));
            Register(new NativeSubrutineDefinition("Keys", (Func<InjectionValue[]>)Keys));
            Register(new NativeSubrutineDefinition("Values", (Func<InjectionValue[]>)Values));
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; 기능 `DictionaryObject`.

#### 4. DictionaryObject

`DictionaryObject` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 오류 분기에서는 StatementFailedException가 발생합니다. 조건은 코드에 제공됩니다.

```csharp
internal DictionaryObject(InjectionValue source) : this()
        {
            if (!(source.Object is DictionaryObject dictionary))
                throw new StatementFailedException("Dictionary(source) requires a Dictionary.");
            lock (dictionary.gate)
                foreach (var entry in dictionary.items) items.Add(entry.Key, entry.Value);
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; 기능 `DictionaryObject`.

#### 5. Add

`Add` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 오류 분기에서는 StatementFailedException가 발생합니다. 조건은 코드에 제공됩니다.

```csharp
public void Add(InjectionValue key, InjectionValue value)
        {
            CollectionArguments.Key(key);
            CollectionArguments.Value(value);
            lock (gate)
            {
                if (items.ContainsKey(key)) throw new StatementFailedException($"Dictionary already contains key '{key}'.");
                items.Add(key, value);
                version++;
            }
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; 기능 `Add`.

#### 6. GetAt

`GetAt` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 오류 분기에서는 StatementFailedException가 발생합니다. 조건은 코드에 제공됩니다.

```csharp
public InjectionValue GetAt(InjectionValue key)
        {
            CollectionArguments.Key(key);
            lock (gate)
            {
                if (items.TryGetValue(key, out var value)) return value;
                throw new StatementFailedException($"Dictionary key '{key}' was not found.");
            }
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; 기능 `GetAt`.

외부 명령의 결과: 생성자는 Object:Dictionary를 반환합니다. Item, 인덱스 읽기 및 Get 반환 값; Count — 키 수. ContainsKey/Remove는 1=TRUE 또는 0=FALSE를 반환합니다. Add/Set/Clear는 Unit를 반환합니다. Keys/Values - 새로운 Array. For Each는 ​​레코드를 생성합니다. Key()는 키를 반환하고, Value()는 값을 반환합니다.


## 예제

### 키 형식과 대체값

```vb
# 키 형식과 대체값
#
# Dictionary()는 키 → 값 컬렉션을 만듭니다. 반환 객체의 메서드를 사용합니다. 숫자 키와 문자열 키, "ore"와 "Ore"는 서로 다릅니다.
#
# 생성자는 Object:Dictionary를 반환합니다. Item/인덱스/Get은 값, Count는 키 수를 반환합니다. ContainsKey/Remove는 1=TRUE
# 또는 0=FALSE, Add/Set/Clear는 Unit, Keys/Values는 새 Array를 반환합니다. For Each는 항목 객체를 내보내며 Key()는 키,
# Value()는 값을 반환합니다.

Option Explicit On
Sub Main()
    # "ore"는 5에서 8로 바뀝니다. 숫자 키 1은 2, 텍스트 "1"은 3을 저장합니다. Get("wood",7)은 삽입하지 않고 7을 반환합니다. Main은
    # 8*100+2*10+3+7, Integer 830을 반환합니다.

    Var values = Dictionary()
    values.Add("ore", 5)
    values.Set("ore", 8)
    values[1] = 2
    values["1"] = 3
    Return values.Item("ore")*100 + values[1]*10 + values["1"] + values.Get("wood", 7)
End Sub
```

**매개변수 및 실행 설명:**

- "ore"는 5에서 8로 바뀝니다. 숫자 키 1은 2, 텍스트 "1"은 3을 저장합니다. Get("wood",7)은 삽입하지 않고 7을 반환합니다. Main은 8*100+2*10+3+7, Integer 830을 반환합니다.

### 항목, 스냅샷, 삭제

```vb
# 항목, 스냅샷, 삭제
#
# Dictionary()는 키 → 값 컬렉션을 만듭니다. 반환 객체의 메서드를 사용합니다. 숫자 키와 문자열 키, "ore"와 "Ore"는 서로 다릅니다.
#
# 생성자는 Object:Dictionary를 반환합니다. Item/인덱스/Get은 값, Count는 키 수를 반환합니다. ContainsKey/Remove는 1=TRUE
# 또는 0=FALSE, Add/Set/Clear는 Unit, Keys/Values는 새 Array를 반환합니다. For Each는 항목 객체를 내보내며 Key()는 키,
# Value()는 값을 반환합니다.

Option Explicit On
Sub Main()
    # 두 값의 합은 5입니다. Keys()로 순회 중 삭제할 수 있습니다. copied는 ore=2, snapshot은 두 값을 유지합니다. Clear 후
    # Count()=0입니다. Main은 5*100+2*10+2+0, Integer 522를 반환합니다.

    Var values = Dictionary()
    values.Add("ore", 2)
    values.Add("wood", 3)
    Var copied = Dictionary(values)
    Var snapshot = values.Values()
    Var total = 0
    For Each entry In values
        If values.ContainsKey(entry.Key()) Then
            total += entry.Value()
        End If
    Next
    For Each key In values.Keys()
        values.Remove(key)
    Next
    values.Clear()
    Return total*100 + copied["ore"]*10 + GetArrayLength(snapshot) + values.Count()
End Sub
```

**매개변수 및 실행 설명:**

- 두 값의 합은 5입니다. Keys()로 순회 중 삭제할 수 있습니다. copied는 ore=2, snapshot은 두 값을 유지합니다. Clear 후 Count()=0입니다. Main은 5*100+2*10+2+0, Integer 522를 반환합니다.

### 중복 키 처리

```vb
# 중복 키 처리
#
# Dictionary()는 키 → 값 컬렉션을 만듭니다. 반환 객체의 메서드를 사용합니다. 숫자 키와 문자열 키, "ore"와 "Ore"는 서로 다릅니다.
#
# 생성자는 Object:Dictionary를 반환합니다. Item/인덱스/Get은 값, Count는 키 수를 반환합니다. ContainsKey/Remove는 1=TRUE
# 또는 0=FALSE, Add/Set/Clear는 Unit, Keys/Values는 새 Array를 반환합니다. For Each는 항목 객체를 내보내며 Key()는 키,
# Value()는 값을 반환합니다.

Option Explicit On
Sub Main()
    # 첫 Add가 ore=4를 저장합니다. 두 번째 값 7은 오류가 되어 Catch가 caught=1을 설정합니다. ore=4는 보존됩니다. Main은 4*10+1,
    # Integer 41을 반환합니다.

    Var values = Dictionary()
    values.Add("ore", 4)
    Var caught = 0
    Try
        values.Add("ore", 7)
    Catch problem
        caught = 1
    End Try
    Return values["ore"]*10 + caught
End Sub
```

**매개변수 및 실행 설명:**

- 첫 Add가 ore=4를 저장합니다. 두 번째 값 7은 오류가 되어 Catch가 caught=1을 설정합니다. ore=4는 보존됩니다. Main은 4*10+1, Integer 41을 반환합니다.

---

[ru](API-Dictionary) · [en](API-Dictionary-en) · [uk](API-Dictionary-uk) · [de](API-Dictionary-de) · [fr](API-Dictionary-fr) · [it](API-Dictionary-it) · [es](API-Dictionary-es) · [zh-tw](API-Dictionary-zh-tw) · [ja](API-Dictionary-ja) · [ko](API-Dictionary-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
