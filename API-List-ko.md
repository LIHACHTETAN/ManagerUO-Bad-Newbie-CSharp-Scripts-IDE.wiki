# List

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

List()는 순서가 있고 길이를 바꿀 수 있는 컬렉션을 만듭니다. 반환 객체를 변수에 저장하세요. items.Add는 객체 메서드이며 전역 List.Add 명령은 없습니다.

## 정확한 구문

```text
List() -> Object
List(source:Any) -> Object
```

## 매개변수

- `source` — source: 생략하면 빈 컬렉션입니다. List는 배열 또는 List, Dictionary는 Dictionary를 받습니다. 외부 컨테이너만 복사하고 중첩 참조는 공유합니다.

## 반환값

생성자는 Object:List를 반환합니다. Item/인덱스는 저장값, Count는 요소 수, IndexOf는 0부터 시작하는 위치 또는 -1을 반환합니다. Contains/Remove는 1=TRUE 또는 0=FALSE, Add/Insert/Set/RemoveAt/Clear는 Unit, ToArray는 새 Array를 반환합니다.

## 동작

- index / key: List 위치는 0부터 시작하는 정수 숫자이며 Insert는 Count()도 허용합니다. Dictionary 키는 텍스트 또는 유한 숫자입니다. 숫자 1과 1.0은 같은 키이고 텍스트 "1"은 다릅니다.
- value: 초기화된 Basic 값으로 배열이나 컬렉션도 가능합니다. Unit은 저장할 수 없습니다. 숫자 값, 대소문자를 구분하는 문자열 또는 배열/객체 참조 동일성으로 비교합니다.
- fallback: 키가 없으면 Get이 이 대체값을 반환하고 삽입하지 않습니다. fallback 식을 포함한 모든 인수는 메서드 호출 전에 계산합니다.
- Add는 끝에 추가하고 Insert는 위치 앞에 삽입하며 Set/인덱스 대입은 기존 요소를 교체합니다. Item/인덱스는 읽습니다. Remove는 첫 번째 같은 값, RemoveAt은 지정 위치, Clear는 모든 요소를 삭제합니다.
- Contains는 존재 여부를, IndexOf는 첫 일치 위치를 찾습니다. 음수, 소수, 텍스트 또는 범위 밖 인덱스는 잡을 수 있는 오류를 내고 목록을 변경하지 않습니다.
- For Each는 순서를 유지합니다. ToArray는 얕은 스냅샷입니다. 원본 목록을 수정할 때 이 스냅샷을 순회하세요.
- 직접 For Each를 실행하는 동안 Set을 포함한 변경을 하면 다음 단계에서 잡을 수 있는 오류가 발생합니다. Try/Finally는 정상적으로 종료합니다. 실패한 수정은 기존 데이터를 유지합니다.
- 별칭과 ByVal 인수는 컬렉션을 공유합니다. 복사와 스냅샷은 외부 컨테이너만 복제합니다. 인덱스 ByRef와 복합 대입은 컨테이너/키를 한 번 계산하며 변수 교체가 저장된 기록 위치를 바꾸지 않습니다.
- 로컬 스크립트 데이터입니다. 메서드는 게임 아이템을 옮기거나 네트워크를 사용하지 않습니다. 하나의 요소로 저장된 아이템 묶음은 한 위치를 차지합니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

List의 생성과 예제의 방법이 분석됩니다. 생성자는 입력 배열 또는 스냅샷 List를 복사합니다. GetAt는 후속 색인 읽기에 사용됩니다.

#### 1. BasicList

List()는 가변 길이의 정렬된 목록을 생성합니다. 결과 개체를 변수에 저장합니다. items.Add는 개체 메서드입니다. 별도의 전역 명령 List.Add는 없습니다. index / key: 위치 List는 0의 정수 숫자 값입니다. Insert는 ​​Count()도 허용합니다. 키 Dictionary - 텍스트 또는 최종 번호. 숫자 1 및 1.0는 ​​하나의 키이고 문자열 "1"는 또 다른 키입니다. value: 배열 및 중첩 컬렉션을 포함하여 Basic의 초기화된 값입니다. Unit는 저장할 수 없습니다. 숫자 값, 대소문자 구분 텍스트 또는 배열/객체 참조의 ID가 비교됩니다. fallback: Get는 키가 없으면 추가하지 않고 이 값을 반환합니다. fallback 표현식을 포함한 모든 인수는 메소드가 호출되기 전에 평가됩니다. Add는 끝에 추가됩니다. Insert는 ​​해당 위치 앞에 삽입됩니다. Set 또는 색인 항목이 기존 요소를 대체합니다. Item 및 인덱스를 읽습니다. Remove는 첫 번째 동일한 값을 제거하고, RemoveAt는 위치별로 요소를 제거하고, Clear는 전체 내용을 제거합니다. Contains는 존재 여부를 확인하고, IndexOf는 첫 번째 일치 항목을 찾습니다. 음수, 분수, 텍스트 또는 범위를 벗어난 인덱스는 목록을 수정하지 않고도 포착 가능한 오류를 발생시킵니다. For Each는 목록의 순서를 유지합니다. ToArray는 ​​얕은 복사본을 생성합니다. 동시에 원본 목록을 변경하는 경우 이를 반복합니다. Set를 포함하여 For Each 자체 중에 컬렉션을 변경하면 다음 단계에서 포착 가능한 오류가 발생합니다. Try/Finally가 올바르게 종료됩니다. 실패한 변경은 원래 데이터를 유지합니다. ByVal 별칭과 인수는 공통 컬렉션을 공유합니다. 복사 생성자와 스냅샷은 외부 컨테이너만 복사합니다. 인덱싱된 ByRef 및 복합 할당은 컨테이너/키를 한 번 평가합니다. 변수를 교체해도 쓰기가 리디렉션되지 않습니다. 이는 로컬 스크립트 데이터입니다. 메서드는 게임 내 아이템을 전송하지 않으며 네트워크에 액세스하지 않습니다. 하나의 요소에 의해 저장된 스택은 하나의 목록 위치를 차지합니다.

```csharp
private static InjectionObject BasicList() => new ListObject();
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 기능 `BasicList`.

#### 2. BasicList

`BasicList` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
private static InjectionObject BasicList(InjectionValue source) => new ListObject(source);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 기능 `BasicList`.

#### 3. ListObject

`ListObject` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
internal ListObject() : base("List")
        {
            Register(new NativeSubrutineDefinition("Add", (Action<InjectionValue>)Add));
            Register(new NativeSubrutineDefinition("Insert", (Action<InjectionValue, InjectionValue>)Insert));
            Register(new NativeSubrutineDefinition("Item", (Func<InjectionValue, InjectionValue>)GetAt));
            Register(new NativeSubrutineDefinition("Set", (Action<InjectionValue, InjectionValue>)SetAt));
            Register(new NativeSubrutineDefinition("Count", (Func<int>)Count));
            Register(new NativeSubrutineDefinition("Contains", (Func<InjectionValue, int>)Contains));
            Register(new NativeSubrutineDefinition("IndexOf", (Func<InjectionValue, int>)IndexOf));
            Register(new NativeSubrutineDefinition("Remove", (Func<InjectionValue, int>)Remove));
            Register(new NativeSubrutineDefinition("RemoveAt", (Action<InjectionValue>)RemoveAt));
            Register(new NativeSubrutineDefinition("Clear", (Action)Clear));
            Register(new NativeSubrutineDefinition("ToArray", (Func<InjectionValue[]>)ToArray));
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/ListObject.cs`; 기능 `ListObject`.

#### 4. ListObject

`ListObject` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 오류 분기에서는 StatementFailedException가 발생합니다. 조건은 코드에 제공됩니다.

```csharp
internal ListObject(InjectionValue source) : this()
        {
            InjectionValue[] values;
            if (source.Kind == InjectionValueKind.Array) values = source.Array;
            else if (source.Object is ListObject list) values = list.Snapshot();
            else throw new StatementFailedException("List(source) requires an array or a List.");
            foreach (var value in values) CollectionArguments.Value(value);
            items.AddRange(values);
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/ListObject.cs`; 기능 `ListObject`.

#### 5. GetAt

`GetAt` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public InjectionValue GetAt(InjectionValue index)
        {
            lock (gate) return items[CollectionArguments.Index(index, items.Count)];
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/ListObject.cs`; 기능 `GetAt`.

#### 6. Snapshot

`Snapshot` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
private InjectionValue[] Snapshot() { lock (gate) return items.ToArray(); }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/ListObject.cs`; 기능 `Snapshot`.

외부 명령의 결과: 생성자는 Object:List를 반환합니다. Item 및 인덱스를 읽으면 저장된 값이 반환됩니다. Count - 요소 수, IndexOf - 0 또는 -1의 위치. Contains/Remove는 1=TRUE 또는 0=FALSE를 반환합니다. Add/Insert/Set/RemoveAt/Clear는 Unit를 반환합니다. ToArray - 새로운 Array.


## 예제

### 목록 생성과 합계

```vb
# 목록 생성과 합계
#
# List()는 순서가 있고 길이를 바꿀 수 있는 컬렉션을 만듭니다. 반환 객체를 변수에 저장하세요. items.Add는 객체 메서드이며 전역 List.Add 명령은
# 없습니다.
#
# 생성자는 Object:List를 반환합니다. Item/인덱스는 저장값, Count는 요소 수, IndexOf는 0부터 시작하는 위치 또는 -1을 반환합니다.
# Contains/Remove는 1=TRUE 또는 0=FALSE, Add/Insert/Set/RemoveAt/Clear는 Unit, ToArray는 새 Array를
# 반환합니다.

Option Explicit On
Sub Main()
    # Add로 [3,7], Insert(1,5)로 [3,5,7], Set(0,2)로 [2,5,7]이 됩니다. For Each가 세 값을 더합니다. Main은 Integer
    # 14를 반환합니다.

    Var items = List()
    items.Add(3)
    items.Add(7)
    items.Insert(1, 5)
    items.Set(0, 2)
    Var total = 0
    For Each item In items
        total += item
    Next
    Return total
End Sub
```

**매개변수 및 실행 설명:**

- Add로 [3,7], Insert(1,5)로 [3,5,7], Set(0,2)로 [2,5,7]이 됩니다. For Each가 세 값을 더합니다. Main은 Integer 14를 반환합니다.

### 독립 복사와 스냅샷

```vb
# 독립 복사와 스냅샷
#
# List()는 순서가 있고 길이를 바꿀 수 있는 컬렉션을 만듭니다. 반환 객체를 변수에 저장하세요. items.Add는 객체 메서드이며 전역 List.Add 명령은
# 없습니다.
#
# 생성자는 Object:List를 반환합니다. Item/인덱스는 저장값, Count는 요소 수, IndexOf는 0부터 시작하는 위치 또는 -1을 반환합니다.
# Contains/Remove는 1=TRUE 또는 0=FALSE, Add/Insert/Set/RemoveAt/Clear는 Unit, ToArray는 새 Array를
# 반환합니다.

Option Explicit On
Sub Main()
    # seed=[4,6]입니다. copied와 snapshot은 값을 유지합니다. 원본은 [9,6]이 되고 Remove(6)는 TRUE=1을 반환합니다.
    # RemoveAt(0)으로 비워지고 Clear 후에도 비어 있습니다. Main은 4*100+6*10+1+0, Integer 461을 반환합니다.

    Dim seed[1]
    seed[0] = 4
    seed[1] = 6
    Var items = List(seed)
    Var copied = List(items)
    Var snapshot = items.ToArray()
    items[0] = 9
    Var removed = items.Remove(6)
    items.RemoveAt(0)
    items.Clear()
    Return snapshot[0]*100 + copied[1]*10 + removed + items.Count()
End Sub
```

**매개변수 및 실행 설명:**

- seed=[4,6]입니다. copied와 snapshot은 값을 유지합니다. 원본은 [9,6]이 되고 Remove(6)는 TRUE=1을 반환합니다. RemoveAt(0)으로 비워지고 Clear 후에도 비어 있습니다. Main은 4*100+6*10+1+0, Integer 461을 반환합니다.

### 검색과 ByRef 수정

```vb
# 검색과 ByRef 수정
#
# List()는 순서가 있고 길이를 바꿀 수 있는 컬렉션을 만듭니다. 반환 객체를 변수에 저장하세요. items.Add는 객체 메서드이며 전역 List.Add 명령은
# 없습니다.
#
# 생성자는 Object:List를 반환합니다. Item/인덱스는 저장값, Count는 요소 수, IndexOf는 0부터 시작하는 위치 또는 -1을 반환합니다.
# Contains/Remove는 1=TRUE 또는 0=FALSE, Add/Insert/Set/RemoveAt/Clear는 Unit, ToArray는 새 Array를
# 반환합니다.

Option Explicit On
Function NextIndex(ByRef calls)
    calls += 1
    Return 0
End Function
Sub Bump(ByRef value)
    value += 1
End Sub
Sub Main()
    # NextIndex는 한 번 실행되어 calls=1, 인덱스 0입니다. Bump가 5를 6으로 바꿉니다. Contains(6)=TRUE, IndexOf(6)=0,
    # Item(0)은 6입니다. Main은 Integer 601을 반환합니다.

    Var items = List()
    items.Add(5)
    Var calls = 0
    Bump(items[NextIndex(calls)])
    If items.Contains(6) AndAlso items.IndexOf(6) = 0 Then
        Return items.Item(0)*100 + calls
    End If
    Return -1
End Sub
```

**매개변수 및 실행 설명:**

- NextIndex는 한 번 실행되어 calls=1, 인덱스 0입니다. Bump가 5를 6으로 바꿉니다. Contains(6)=TRUE, IndexOf(6)=0, Item(0)은 6입니다. Main은 Integer 601을 반환합니다.

---

[ru](API-List) · [en](API-List-en) · [uk](API-List-uk) · [de](API-List-de) · [fr](API-List-fr) · [it](API-List-it) · [es](API-List-es) · [zh-tw](API-List-zh-tw) · [ja](API-List-ja) · [ko](API-List-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
