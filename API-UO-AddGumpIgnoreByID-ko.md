# UO.AddGumpIgnoreByID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

`UO.GetGumpInfo`에서 사용하는 로컬 제외 목록에 숫자 ID gump를 추가합니다.

## 정확한 구문

```text
UO.AddGumpIgnoreByID(ID:Any) -> Unit
```

## 매개변수

- `ID` — 숫자 ID gump, 이는 `UO.GetGumpInfo`를 반환합니다.

## 반환값

`Unit`. ID를 추가해도 창이 닫히거나 서버가 처리했는지 확인하지 않습니다.

## 동작

- 목록은 현재 상태 BASIC runtime로 저장됩니다. 현재 gump의 ID가 일치하면 후속 `UO.GetGumpInfo(index)`는 빈 배열을 반환합니다. 이 명령은 gump를 닫거나 표시되는 창 목록을 변경하지 않습니다. `UO.ClearGumpsIgnore()`는 ID 및 serial 모두에 대한 예외를 지웁니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

`UO.GetGumpInfo`에서 사용하는 로컬 제외 목록에 숫자 ID gump를 추가합니다. `IgnoredGumpIds`의 상태를 읽거나 변경합니다. 목록은 현재 상태 BASIC runtime로 저장됩니다. 현재 gump의 ID가 일치하면 후속 `UO.GetGumpInfo(index)`는 빈 배열을 반환합니다. 이 명령은 gump를 닫지 않으며 표시되는 창 목록을 변경하지 않습니다. `UO.ClearGumpsIgnore()`는 ID 및 serial 모두에 대한 예외를 지웁니다.

```csharp
case "addgumpignorebyid": state.IgnoredGumpIds.Add(Arg(0)); return InjectionValue.Unit;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

외부 명령 결과: `Unit`. ID를 추가해도 창이 닫히거나 서버가 처리했는지 확인하지 않습니다.


## 예제

### UO.GetGumpInfo의 결과에서 ID 123를 포함하는 gump를 제외합니다.

```vb
# UO.GetGumpInfo의 결과에서 ID 123를 포함하는 gump를 제외합니다.
#
# `UO.GetGumpInfo`에서 사용하는 로컬 제외 목록에 숫자 ID gump를 추가합니다.
#
# `Unit`. ID를 추가해도 창이 닫히거나 서버가 처리했는지 확인하지 않습니다.

SUB Main()
    # UO.GetGumpInfo의 결과에서 ID 123를 포함하는 gump를 제외합니다.

    # UO.GetGumpInfo의 결과에서 ID 123를 포함하는 gump를 제외합니다.
    UO.AddGumpIgnoreByID(123)
END SUB
```

**매개변수 및 실행 설명:**

- UO.GetGumpInfo의 결과에서 ID 123를 포함하는 gump를 제외합니다.

### 예외를 추가하기 전에 변수에 ID를 저장하십시오.

```vb
# 예외를 추가하기 전에 변수에 ID를 저장하십시오.
#
# `UO.GetGumpInfo`에서 사용하는 로컬 제외 목록에 숫자 ID gump를 추가합니다.
#
# `Unit`. ID를 추가해도 창이 닫히거나 서버가 처리했는지 확인하지 않습니다.

SUB Main()
    # 예외를 추가하기 전에 변수에 ID를 저장하십시오.

    # 예외를 추가하기 전에 변수에 ID를 저장하십시오.
    VAR ignoredId = 123
    UO.AddGumpIgnoreByID(ignoredId)
END SUB
```

**매개변수 및 실행 설명:**

- 예외를 추가하기 전에 변수에 ID를 저장하십시오.

### ID를 추가하세요. 각 예외는 GetGumpInfo에 영향을 미칩니다.

```vb
# ID를 추가하세요. 각 예외는 GetGumpInfo에 영향을 미칩니다.
#
# `UO.GetGumpInfo`에서 사용하는 로컬 제외 목록에 숫자 ID gump를 추가합니다.
#
# `Unit`. ID를 추가해도 창이 닫히거나 서버가 처리했는지 확인하지 않습니다.

SUB Main()
    # ID를 추가하세요. 각 예외는 GetGumpInfo에 영향을 미칩니다.

    # ID를 추가하세요. 각 예외는 GetGumpInfo에 영향을 미칩니다.
    UO.AddGumpIgnoreByID(123)
    UO.AddGumpIgnoreByID(456)
END SUB
```

**매개변수 및 실행 설명:**

- ID를 추가하세요. 각 예외는 GetGumpInfo에 영향을 미칩니다.

---

[ru](API-UO-AddGumpIgnoreByID) · [en](API-UO-AddGumpIgnoreByID-en) · [uk](API-UO-AddGumpIgnoreByID-uk) · [de](API-UO-AddGumpIgnoreByID-de) · [fr](API-UO-AddGumpIgnoreByID-fr) · [it](API-UO-AddGumpIgnoreByID-it) · [es](API-UO-AddGumpIgnoreByID-es) · [zh-tw](API-UO-AddGumpIgnoreByID-zh-tw) · [ja](API-UO-AddGumpIgnoreByID-ja) · [ko](API-UO-AddGumpIgnoreByID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
