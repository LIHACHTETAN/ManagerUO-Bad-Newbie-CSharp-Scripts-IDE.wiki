# UO.IgnoreOff

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

일반 무시 목록에서 하나의 serial를 제거합니다.

## 정확한 구문

```text
UO.IgnoreOff(ObjID:Any) -> Unit
```

## 매개변수

- `id` — Serial/ID 개체: Integer, 숫자/hex 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.
- `ObjID` — Serial/ID 개체: Integer, 숫자/hex 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.
- `serialOrName` — Serial/ID 개체: Integer, 숫자/hex 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- Bridge.Unignore는 State.IgnoredSerials에서 ID를 제거합니다. 다른 serial 및 명명된 AddIgnoreList 필터는 지워지지 않습니다. 아이템은 월드에서 제거되지 않습니다.
- 검색 필터의 로컬 변경 패킷이 전송되지 않습니다.
- 일반 클라이언트 host에서 이 상태 데이터는 manager.GetPersistentState에서 오며 같은 세계·프로필의 스크립트, 채팅, 매크로가 공유합니다. 한 스크립트의 전용 데이터가 아닙니다. 별도 프로세스나 명시적으로 독립된 InjectionRuntimeState는 다른 상태를 씁니다. 프로필 로드·정리로 상태가 바뀔 수 있으며 저장한 serial은 현재 세계에서 검증해야 합니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

일반 무시 목록에서 하나의 serial를 제거합니다.

Bridge.Unignore는 State.IgnoredSerials에서 ID를 제거합니다. 다른 serial 및 명명된 AddIgnoreList 필터는 지워지지 않습니다. 아이템은 월드에서 제거되지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. Unignore

Bridge.Unignore는 State.IgnoredSerials에서 ID를 제거합니다. 다른 serial 및 명명된 AddIgnoreList 필터는 지워지지 않습니다. 아이템은 월드에서 제거되지 않습니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `Unignore`.

검색 필터의 로컬 변경 패킷이 전송되지 않습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 일반 무시 목록에서 하나의 serial를 제거합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 일반 무시 목록에서 하나의 serial를 제거합니다.

    # 일반 무시 목록에서 하나의 serial를 제거합니다.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.IgnoreOff(id)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 일반 무시 목록에서 하나의 serial를 제거합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 일반 무시 목록에서 하나의 serial를 제거합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Bridge.Unignore는 State.IgnoredSerials에서 ID를 제거합니다. 기타 serial 및 명명된 필터
    # AddIgnoreList는 지워지지 않습니다. 아이템은 월드에서 제거되지 않습니다.

    # Bridge.Unignore는 State.IgnoredSerials에서 ID를 제거합니다. 다른 serial 및 명명된 AddIgnoreList 필터는 지워지지 않습니다. 아이템은 월드에서 제거되지 않습니다.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.IgnoreOff(id)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- Bridge.Unignore는 State.IgnoredSerials에서 ID를 제거합니다. 다른 serial 및 명명된 AddIgnoreList 필터는 지워지지 않습니다. 아이템은 월드에서 제거되지 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 일반 무시 목록에서 하나의 serial를 제거합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 검색 필터의 로컬 변경 패킷이 전송되지 않습니다.

    # 검색 필터의 로컬 변경 패킷이 전송되지 않습니다.
    ApplyToLoaded(UO.GetSerial("lasttarget"))
End Sub

Sub ApplyToLoaded(id)
    # Exists는 로컬 객체 로딩만 확인합니다.
    If UO.Exists(id) Then
        UO.IgnoreOff(id)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 검색 필터의 로컬 변경 패킷이 전송되지 않습니다.

---

[ru](API-UO-IgnoreOff) · [en](API-UO-IgnoreOff-en) · [uk](API-UO-IgnoreOff-uk) · [de](API-UO-IgnoreOff-de) · [fr](API-UO-IgnoreOff-fr) · [it](API-UO-IgnoreOff-it) · [es](API-UO-IgnoreOff-es) · [zh-tw](API-UO-IgnoreOff-zh-tw) · [ja](API-UO-IgnoreOff-ja) · [ko](API-UO-IgnoreOff-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
