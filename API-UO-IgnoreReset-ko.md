# UO.IgnoreReset

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

무시된 serial의 일반 목록을 지웁니다.

## 정확한 구문

```text
UO.IgnoreReset() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- Bridge.IgnoreReset는 State.IgnoredSerials.Clear를 호출합니다. 일반 bridge 세션의 다른 검색에 의해 추가된 것을 포함하여 이 필터에서 모든 serial를 제거합니다.
- 명명된 AddIgnoreList를 지우거나 객체를 삭제하거나 FindType 결과를 재설정하지 않습니다.
- 일반 클라이언트 host에서 이 상태 데이터는 manager.GetPersistentState에서 오며 같은 세계·프로필의 스크립트, 채팅, 매크로가 공유합니다. 한 스크립트의 전용 데이터가 아닙니다. 별도 프로세스나 명시적으로 독립된 InjectionRuntimeState는 다른 상태를 씁니다. 프로필 로드·정리로 상태가 바뀔 수 있으며 저장한 serial은 현재 세계에서 검증해야 합니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. IgnoreReset

무시된 serial의 일반 목록을 지웁니다.

Bridge.IgnoreReset는 State.IgnoredSerials.Clear를 호출합니다. 일반 bridge 세션의 다른 검색에 의해 추가된 것을 포함하여 이 필터에서 모든 serial를 제거합니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `IgnoreReset`.

#### 2. IgnoreReset

Bridge.IgnoreReset는 State.IgnoredSerials.Clear를 호출합니다. 일반 bridge 세션의 다른 검색에 의해 추가된 것을 포함하여 이 필터에서 모든 serial를 제거합니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `IgnoreReset`.

명명된 AddIgnoreList를 지우거나 객체를 삭제하거나 FindType 결과를 재설정하지 않습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 무시된 serial의 일반 목록을 지웁니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 무시된 serial의 일반 목록을 지웁니다.

    # 무시된 serial의 일반 목록을 지웁니다.
    UO.IgnoreReset()
End Sub
```

**매개변수 및 실행 설명:**

- 무시된 serial의 일반 목록을 지웁니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 무시된 serial의 일반 목록을 지웁니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Bridge.IgnoreReset는 State.IgnoredSerials.Clear를 호출합니다. 이 필터에서 모든 serial를 제거합니다.
    # 일반 bridge 세션에서 다른 검색으로 추가된 항목도 포함됩니다.

    # Bridge.IgnoreReset는 State.IgnoredSerials.Clear를 호출합니다. 일반 bridge 세션의 다른 검색에 의해 추가된 것을 포함하여 이 필터에서 모든 serial를 제거합니다.
    UO.Print(UO.GetIgnoreList())
    UO.IgnoreReset()
End Sub
```

**매개변수 및 실행 설명:**

- Bridge.IgnoreReset는 State.IgnoredSerials.Clear를 호출합니다. 일반 bridge 세션의 다른 검색에 의해 추가된 것을 포함하여 이 필터에서 모든 serial를 제거합니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 무시된 serial의 일반 목록을 지웁니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 명명된 AddIgnoreList를 지우거나 객체를 삭제하거나 FindType 결과를 재설정하지 않습니다.

    # 명명된 AddIgnoreList를 지우거나 객체를 삭제하거나 FindType 결과를 재설정하지 않습니다.
    UO.Ignore("lasttarget")
    UO.IgnoreReset()
    UO.Print(UO.GetIgnoreList())
End Sub
```

**매개변수 및 실행 설명:**

- 명명된 AddIgnoreList를 지우거나 객체를 삭제하거나 FindType 결과를 재설정하지 않습니다.

---

[ru](API-UO-IgnoreReset) · [en](API-UO-IgnoreReset-en) · [uk](API-UO-IgnoreReset-uk) · [de](API-UO-IgnoreReset-de) · [fr](API-UO-IgnoreReset-fr) · [it](API-UO-IgnoreReset-it) · [es](API-UO-IgnoreReset-es) · [zh-tw](API-UO-IgnoreReset-zh-tw) · [ja](API-UO-IgnoreReset-ja) · [ko](API-UO-IgnoreReset-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
