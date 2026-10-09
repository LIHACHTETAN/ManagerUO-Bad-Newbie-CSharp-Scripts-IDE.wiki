# UO.AddGumpIgnoreBySerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

`UO.GetGumpInfo`에서 사용하는 로컬 제외 목록에 serial gump를 추가합니다.

## 정확한 구문

```text
UO.AddGumpIgnoreBySerial(Serial:Any) -> Unit
```

## 매개변수

- `Serial` — 숫자 serial gump, 이는 `UO.GetGumpInfo`를 반환합니다.

## 반환값

`Unit`. serial를 추가해도 창이 닫히거나 서버가 처리했는지 확인하지 않습니다.

## 동작

- 목록은 현재 상태 BASIC runtime로 저장됩니다. 현재 gump의 serial가 일치하면 후속 `UO.GetGumpInfo(index)`는 빈 배열을 반환합니다. 이 명령은 gump를 닫거나 표시되는 창 목록을 변경하지 않습니다. `UO.ClearGumpsIgnore()`는 serial 및 ID 모두에 대한 예외를 지웁니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

`UO.GetGumpInfo`에서 사용하는 로컬 제외 목록에 serial gump를 추가합니다. `IgnoredGumpSerials`의 상태를 읽거나 변경합니다. 목록은 현재 상태 BASIC runtime로 저장됩니다. 현재 gump의 serial가 일치하면 후속 `UO.GetGumpInfo(index)`는 빈 배열을 반환합니다. 이 명령은 gump를 닫지 않으며 표시되는 창 목록을 변경하지 않습니다. `UO.ClearGumpsIgnore()`는 serial 및 ID 모두에 대한 예외를 지웁니다.

```csharp
case "addgumpignorebyserial": state.IgnoredGumpSerials.Add(Arg(0)); return InjectionValue.Unit;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

외부 명령 결과: `Unit`. serial를 추가해도 창이 닫히거나 서버가 처리했는지 확인하지 않습니다.


## 예제

### UO.GetGumpInfo의 결과에서 serial 1073741824를 포함하는 gump를 제외합니다.

```vb
# UO.GetGumpInfo의 결과에서 serial 1073741824를 포함하는 gump를 제외합니다.
#
# `UO.GetGumpInfo`에서 사용하는 로컬 제외 목록에 serial gump를 추가합니다.
#
# `Unit`. serial를 추가해도 창이 닫히거나 서버가 처리했는지 확인하지 않습니다.

SUB Main()
    # UO.GetGumpInfo의 결과에서 serial 1073741824를 포함하는 gump를 제외합니다.

    # UO.GetGumpInfo의 결과에서 serial 1073741824를 포함하는 gump를 제외합니다.
    UO.AddGumpIgnoreBySerial(1073741824)
END SUB
```

**매개변수 및 실행 설명:**

- UO.GetGumpInfo의 결과에서 serial 1073741824를 포함하는 gump를 제외합니다.

### 변수에서 serial를 전달합니다.

```vb
# 변수에서 serial를 전달합니다.
#
# `UO.GetGumpInfo`에서 사용하는 로컬 제외 목록에 serial gump를 추가합니다.
#
# `Unit`. serial를 추가해도 창이 닫히거나 서버가 처리했는지 확인하지 않습니다.

SUB Main()
    # 변수에서 serial를 전달합니다.

    # 변수에서 serial를 전달합니다.
    VAR ignoredSerial = 1073741824
    UO.AddGumpIgnoreBySerial(ignoredSerial)
END SUB
```

**매개변수 및 실행 설명:**

- 변수에서 serial를 전달합니다.

### GetGumpInfo 발행에서 serial gump 2개를 제외합니다.

```vb
# GetGumpInfo 발행에서 serial gump 2개를 제외합니다.
#
# `UO.GetGumpInfo`에서 사용하는 로컬 제외 목록에 serial gump를 추가합니다.
#
# `Unit`. serial를 추가해도 창이 닫히거나 서버가 처리했는지 확인하지 않습니다.

SUB Main()
    # GetGumpInfo 발행에서 serial gump 2개를 제외합니다.

    # GetGumpInfo 발행에서 serial gump 2개를 제외합니다.
    UO.AddGumpIgnoreBySerial(1073741824)
    UO.AddGumpIgnoreBySerial(1073741825)
END SUB
```

**매개변수 및 실행 설명:**

- GetGumpInfo 발행에서 serial gump 2개를 제외합니다.

---

[ru](API-UO-AddGumpIgnoreBySerial) · [en](API-UO-AddGumpIgnoreBySerial-en) · [uk](API-UO-AddGumpIgnoreBySerial-uk) · [de](API-UO-AddGumpIgnoreBySerial-de) · [fr](API-UO-AddGumpIgnoreBySerial-fr) · [it](API-UO-AddGumpIgnoreBySerial-it) · [es](API-UO-AddGumpIgnoreBySerial-es) · [zh-tw](API-UO-AddGumpIgnoreBySerial-zh-tw) · [ja](API-UO-AddGumpIgnoreBySerial-ja) · [ko](API-UO-AddGumpIgnoreBySerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
