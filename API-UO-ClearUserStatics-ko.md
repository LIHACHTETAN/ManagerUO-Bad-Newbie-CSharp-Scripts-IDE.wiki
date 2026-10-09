# UO.ClearUserStatics

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

모든 사용자 static runtime 항목과 로컬 정적 관리자 개체를 삭제합니다.

## 정확한 구문

```text
UO.ClearUserStatics() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 반환 값이 없습니다.

## 동작

- State.UserStatics 및 관리자 개체가 지워집니다. 업로드된 맵 파일과 실제 서버 아이템은 삭제되지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

모든 사용자 static runtime 항목과 로컬 정적 관리자 개체를 삭제합니다. 이 단계에서는 `ClearUserStatics`가 호출됩니다. `UserStatics`의 상태를 읽거나 변경합니다. State.UserStatics 및 관리자 개체가 지워집니다. 업로드된 맵 파일과 실제 서버 아이템은 삭제되지 않습니다.

```csharp
case "clearuserstatics": state.UserStatics.Clear(); bridge.ClearUserStatics(); return InjectionValue.Unit;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. ClearUserStatics

`ClearUserStatics` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void ClearUserStatics() => Invoke(_manager.ClearUserStatics);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `ClearUserStatics`.

외부 명령의 결과: Unit - 반환 값이 없습니다.


## 예제

### 상태 지우기

```vb
# 상태 지우기
#
# 모든 사용자 static runtime 항목과 로컬 정적 관리자 개체를 삭제합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 모든 사용자 static runtime 항목과 로컬 정적 관리자 개체를 삭제합니다.

    # 모든 사용자 static runtime 항목과 로컬 정적 관리자 개체를 삭제합니다.
    UO.ClearUserStatics()
END SUB
```

**매개변수 및 실행 설명:**

- 모든 사용자 static runtime 항목과 로컬 정적 관리자 개체를 삭제합니다.

### 설정 후 지우기

```vb
# 설정 후 지우기
#
# 모든 사용자 static runtime 항목과 로컬 정적 관리자 개체를 삭제합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 현재 셀에 로컬 정적을 추가한 다음 모든 사용자 정의 정적을 제거합니다.

    # 현재 셀에 로컬 정적을 추가한 다음 모든 사용자 정의 정적을 제거합니다.
    VAR localStatic = UO.AddUserStatic(0x0CCA,UO.GetX(),UO.GetY(),UO.GetZ(),0,UO.WorldNum())
    UO.ClearUserStatics()
END SUB
```

**매개변수 및 실행 설명:**

- 현재 셀에 로컬 정적을 추가한 다음 모든 사용자 정의 정적을 제거합니다.

### 재청소

```vb
# 재청소
#
# 모든 사용자 static runtime 항목과 로컬 정적 관리자 개체를 삭제합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 빈 세트를 지우는 것은 허용되며 새 설정을 생성하지 않습니다.

    # 빈 세트를 지우는 것은 허용되며 새 설정을 생성하지 않습니다.
    UO.ClearUserStatics()
    UO.ClearUserStatics()
END SUB
```

**매개변수 및 실행 설명:**

- 빈 세트를 지우는 것은 허용되며 새 설정을 생성하지 않습니다.

---

[ru](API-UO-ClearUserStatics) · [en](API-UO-ClearUserStatics-en) · [uk](API-UO-ClearUserStatics-uk) · [de](API-UO-ClearUserStatics-de) · [fr](API-UO-ClearUserStatics-fr) · [it](API-UO-ClearUserStatics-it) · [es](API-UO-ClearUserStatics-es) · [zh-tw](API-UO-ClearUserStatics-zh-tw) · [ja](API-UO-ClearUserStatics-ja) · [ko](API-UO-ClearUserStatics-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
