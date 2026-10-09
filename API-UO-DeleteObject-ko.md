# UO.DeleteObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

runtime 테이블에서 저장된 객체 이름을 제거합니다.

## 정확한 구문

```text
UO.DeleteObject(name:String) -> Unit
```

## 매개변수

- `name` — 테이블 Objects의 String 이름; 이 항목만 삭제됩니다.

## 반환값

Unit - 반환 값이 없습니다.

## 동작

- 이름이 발견되면 항목을 삭제하고 확인 메시지를 인쇄합니다. 이름이 없으면 not found 메시지를 인쇄합니다. 서버 개체와 해당 내용은 삭제되지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. DeleteObject

runtime 테이블에서 저장된 객체 이름을 제거합니다. 이 단계에서는 `TryGet`, `Remove`가 호출됩니다. 이름이 발견되면 항목을 삭제하고 확인 메시지를 인쇄합니다. 이름이 없으면 not found 메시지를 인쇄합니다. 서버 개체와 해당 내용은 삭제되지 않습니다.

```csharp
public void DeleteObject(string name)
        {
            if (objects.TryGet(name, out int value))
            {
                objects.Remove(name);
                SystemMessage($"Object {name} has been deleted");
            }
            else
                SystemMessage($"Object {name} not found");
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `DeleteObject`.

외부 명령의 결과: Unit - 반환 값이 없습니다.


## 예제

### 생성된 이름 삭제

```vb
# 생성된 이름 삭제
#
# runtime 테이블에서 저장된 객체 이름을 제거합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 해당 캐릭터의 temporary와 serial 사이의 연결만 제거됩니다.

    # 해당 캐릭터의 temporary와 serial 사이의 연결만 제거됩니다.
    UO.AddObject('temporary',UO.Self())
    UO.DeleteObject('temporary')
END SUB
```

**매개변수 및 실행 설명:**

- 해당 캐릭터의 temporary와 serial 사이의 연결만 제거됩니다.

### 이름이 누락되었습니다.

```vb
# 이름이 누락되었습니다.
#
# runtime 테이블에서 저장된 객체 이름을 제거합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 이름이 누락되면 진단 메시지가 나타납니다.

    # 이름이 누락되면 진단 메시지가 나타납니다.
    UO.DeleteObject('missing-example-name')
END SUB
```

**매개변수 및 실행 설명:**

- 이름이 누락되면 진단 메시지가 나타납니다.

### 변수에 이름 저장

```vb
# 변수에 이름 저장
#
# runtime 테이블에서 저장된 객체 이름을 제거합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # String 변수는 삭제할 정확한 항목을 지정합니다.

    # String 변수는 삭제할 정확한 항목을 지정합니다.
    VAR name = 'temporary'
    UO.AddObject(name,UO.Self())
    UO.DeleteObject(name)
END SUB
```

**매개변수 및 실행 설명:**

- String 변수는 삭제할 정확한 항목을 지정합니다.

---

[ru](API-UO-DeleteObject) · [en](API-UO-DeleteObject-en) · [uk](API-UO-DeleteObject-uk) · [de](API-UO-DeleteObject-de) · [fr](API-UO-DeleteObject-fr) · [it](API-UO-DeleteObject-it) · [es](API-UO-DeleteObject-es) · [zh-tw](API-UO-DeleteObject-zh-tw) · [ja](API-UO-DeleteObject-ja) · [ko](API-UO-DeleteObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
