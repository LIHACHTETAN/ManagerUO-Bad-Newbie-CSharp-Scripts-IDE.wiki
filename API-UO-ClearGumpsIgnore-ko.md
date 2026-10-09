# UO.ClearGumpsIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

무시된 gump ID 및 gump serial runtime 세트를 모두 지웁니다.

## 정확한 구문

```text
UO.ClearGumpsIgnore() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 반환 값이 없습니다.

## 동작

- 창문을 닫지 않습니다. 삭제 후 GetGumpInfo는 이전에 무시된 gump의 스냅샷을 다시 반환할 수 있습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

무시된 gump ID 및 gump serial runtime 세트를 모두 지웁니다. `IgnoredGumpIds`, `IgnoredGumpSerials`의 상태를 읽거나 변경합니다. 창문을 닫지 않습니다. 삭제 후 GetGumpInfo는 ​​이전에 무시된 gump의 스냅샷을 다시 반환할 수 있습니다.

```csharp
case "cleargumpsignore":
                    state.IgnoredGumpIds.Clear(); state.IgnoredGumpSerials.Clear(); return InjectionValue.Unit;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

외부 명령의 결과: Unit - 반환 값이 없습니다.


## 예제

### 상태 지우기

```vb
# 상태 지우기
#
# 무시된 gump ID 및 gump serial runtime 세트를 모두 지웁니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 무시된 gump ID 및 gump serial runtime 세트를 모두 지웁니다.

    # 무시된 gump ID 및 gump serial runtime 세트를 모두 지웁니다.
    UO.ClearGumpsIgnore()
END SUB
```

**매개변수 및 실행 설명:**

- 무시된 gump ID 및 gump serial runtime 세트를 모두 지웁니다.

### 설정 후 지우기

```vb
# 설정 후 지우기
#
# 무시된 gump ID 및 gump serial runtime 세트를 모두 지웁니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 추가된 무시 규칙을 제거합니다.

    # 추가된 무시 규칙을 제거합니다.
    UO.AddGumpIgnoreByID(0x1234)
    UO.ClearGumpsIgnore()
END SUB
```

**매개변수 및 실행 설명:**

- 추가된 무시 규칙을 제거합니다.

### 재청소

```vb
# 재청소
#
# 무시된 gump ID 및 gump serial runtime 세트를 모두 지웁니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 빈 세트를 지우는 것은 허용되며 새 설정을 생성하지 않습니다.

    # 빈 세트를 지우는 것은 허용되며 새 설정을 생성하지 않습니다.
    UO.ClearGumpsIgnore()
    UO.ClearGumpsIgnore()
END SUB
```

**매개변수 및 실행 설명:**

- 빈 세트를 지우는 것은 허용되며 새 설정을 생성하지 않습니다.

---

[ru](API-UO-ClearGumpsIgnore) · [en](API-UO-ClearGumpsIgnore-en) · [uk](API-UO-ClearGumpsIgnore-uk) · [de](API-UO-ClearGumpsIgnore-de) · [fr](API-UO-ClearGumpsIgnore-fr) · [it](API-UO-ClearGumpsIgnore-it) · [es](API-UO-ClearGumpsIgnore-es) · [zh-tw](API-UO-ClearGumpsIgnore-zh-tw) · [ja](API-UO-ClearGumpsIgnore-ja) · [ko](API-UO-ClearGumpsIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
