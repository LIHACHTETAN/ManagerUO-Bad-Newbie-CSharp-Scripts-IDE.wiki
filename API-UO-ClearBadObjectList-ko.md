# UO.ClearBadObjectList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

현재 runtime에서 SetBadObject에 의해 추가된 모든 type/hue/radius 규칙을 제거합니다.

## 정확한 구문

```text
UO.ClearBadObjectList() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. 이것은 true/false도 아니고 단계 수도 아닙니다.

## 동작

- 매개변수가 없습니다. 목록이 비어 있을 때 다시 전화하는 것이 안전합니다.
- SetBadLocation를 청소하거나 자연적인 장애물을 제거하지 않습니다. 새로운 이동이나 경로 요청은 지워진 목록을 사용합니다. 이전에 시작된 경로는 자체 스냅샷을 저장합니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

현재 runtime에서 SetBadObject에 의해 추가된 모든 type/hue/radius 규칙을 제거합니다. `BadObjects`의 상태를 읽거나 변경합니다. 매개변수가 없습니다. 목록이 비어 있을 때 다시 전화하는 것이 안전합니다. SetBadLocation를 청소하거나 자연적인 장애물을 제거하지 않습니다. 새로운 이동이나 경로 요청은 지워진 목록을 사용합니다. 이전에 시작된 경로는 자체 스냅샷을 저장합니다.

```csharp
case "clearbadobjectlist": state.BadObjects.Clear(); return InjectionValue.Unit;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

외부 명령의 결과: Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. 이것은 true/false도 아니고 단계 수도 아닙니다.


## 예제

### 아이템 규칙 재설정

```vb
# 아이템 규칙 재설정
#
# 현재 runtime에서 SetBadObject에 의해 추가된 모든 type/hue/radius 규칙을 제거합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. 이것은 true/false도 아니고 단계 수도 아닙니다.

SUB Main()
    # 논쟁이 없습니다. 통화는 별도의 회선에 녹음됩니다.
    # true/false 결과가 없으며 삭제된 규칙 수가 없습니다.

    # 논쟁이 없습니다. 통화는 별도의 회선에 녹음됩니다.
    UO.ClearBadObjectList()
END SUB
```

**매개변수 및 실행 설명:**

- 논쟁이 없습니다. 통화는 별도의 회선에 녹음됩니다.
- true/false 결과가 없으며 삭제된 규칙 수가 없습니다.

### 규칙 세트 교체

```vb
# 규칙 세트 교체
#
# 현재 runtime에서 SetBadObject에 의해 추가된 모든 type/hue/radius 규칙을 제거합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. 이것은 true/false도 아니고 단계 수도 아닙니다.

SUB Main()
    # 클리어 후에는 모든 색상의 type=0x398C만 추가됩니다.
    # Radius=2는 다음 경로에서 적합한 항목 주변의 정사각형 5×5를 제거합니다.

    # 클리어 후에는 모든 색상의 type=0x398C만 추가됩니다.
    UO.ClearBadObjectList()
    UO.SetBadObject(0x398C, -1, 2)
END SUB
```

**매개변수 및 실행 설명:**

- 클리어 후에는 모든 색상의 type=0x398C만 추가됩니다.
- Radius=2는 다음 경로에서 적합한 항목 주변의 정사각형 5×5를 제거합니다.

### 응용 프로그램 제한을 완전히 재설정한 후 경로를 다시 계산하세요.

```vb
# 응용 프로그램 제한을 완전히 재설정한 후 경로를 다시 계산하세요.
#
# 현재 runtime에서 SetBadObject에 의해 추가된 모든 type/hue/radius 규칙을 제거합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. 이것은 true/false도 아니고 단계 수도 아닙니다.

SUB Main()
    # 두 목록은 독립적입니다. 두 명령 모두 모두 재설정하기 위해 호출됩니다.
    # 동쪽에 있는 세 개의 사각형은 표적의 예입니다. 지도 통행성, 고도 및 검색 제한은 유지됩니다. 빈 배열은 여전히 ​​유효한 결과입니다.

    # 두 목록은 독립적입니다. 두 명령 모두 모두 재설정하기 위해 호출됩니다.
    UO.ClearBadObjectList()
    UO.ClearBadLocationList()
    VAR path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), TRUE, 0)
    UO.Print(STR(GetArrayLength(path)))
END SUB
```

**매개변수 및 실행 설명:**

- 두 목록은 독립적입니다. 두 명령 모두 모두 재설정하기 위해 호출됩니다.
- 동쪽에 있는 세 개의 사각형은 표적의 예입니다. 지도 통행성, 고도 및 검색 제한은 유지됩니다. 빈 배열은 여전히 ​​유효한 결과입니다.

---

[ru](API-UO-ClearBadObjectList) · [en](API-UO-ClearBadObjectList-en) · [uk](API-UO-ClearBadObjectList-uk) · [de](API-UO-ClearBadObjectList-de) · [fr](API-UO-ClearBadObjectList-fr) · [it](API-UO-ClearBadObjectList-it) · [es](API-UO-ClearBadObjectList-es) · [zh-tw](API-UO-ClearBadObjectList-zh-tw) · [ja](API-UO-ClearBadObjectList-ja) · [ko](API-UO-ClearBadObjectList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
