# UO.Ignore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

일반 검색 무시 목록에 serial를 추가하거나 제거합니다.

## 정확한 구문

```text
UO.Ignore(ObjID:Any) -> Unit
UO.Ignore(id:Any, stateValue:Any) -> Unit
UO.Ignore(id:Integer) -> Unit
UO.Ignore(id:String) -> Unit
```

## 매개변수

- `id` — Serial/ID 개체: Integer, 숫자/hex 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.
- `ObjID` — Serial/ID 개체: Integer, 숫자/hex 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.
- `stateValue` — 선택적 모드. 숫자 0가 꺼지고 0이 아닌 숫자가 켜집니다. "off", "false"(대소문자 구분 안 함) 및 정확히 "0" 줄은 꺼집니다. 다른 줄에는 다음이 포함됩니다. 모드 인수 없이 - 추가합니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- Ignore(id)는 bridge.Ignore(serial)를 호출하여 serial를 State.IgnoredSerials에 추가합니다. Ignore(id,stateValue)는 Ignore 또는 Unignore를 선택합니다. 비어 있지 않은 문자열은 참으로 간주될 수 없습니다. 나열된 이스케이프 단어는 별도로 처리됩니다.
- 이는 개체를 숨기거나 삭제하는 것이 아닌 검색 필터입니다. AddIgnoreList 유형의 명명된 필터는 별도로 저장됩니다.
- 일반 클라이언트 host에서 이 상태 데이터는 manager.GetPersistentState에서 오며 같은 세계·프로필의 스크립트, 채팅, 매크로가 공유합니다. 한 스크립트의 전용 데이터가 아닙니다. 별도 프로세스나 명시적으로 독립된 InjectionRuntimeState는 다른 상태를 씁니다. 프로필 로드·정리로 상태가 바뀔 수 있으며 저장한 serial은 현재 세계에서 검증해야 합니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. Ignore

일반 검색 무시 목록에 serial를 추가하거나 제거합니다.

Ignore(id)는 bridge.Ignore(serial)를 호출하여 serial를 State.IgnoredSerials에 추가합니다. Ignore(id,stateValue)는 Ignore 또는 Unignore를 선택합니다. 비어 있지 않은 문자열은 참으로 간주될 수 없습니다. 나열된 이스케이프 단어는 별도로 처리됩니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Ignore`.

#### 2. Ignore

Ignore(id)는 bridge.Ignore(serial)를 호출하여 serial를 State.IgnoredSerials에 추가합니다. Ignore(id,stateValue)는 Ignore 또는 Unignore를 선택합니다. 비어 있지 않은 문자열은 참으로 간주될 수 없습니다. 나열된 이스케이프 단어는 별도로 처리됩니다.

이는 개체를 숨기거나 삭제하는 것이 아닌 검색 필터입니다. AddIgnoreList 유형의 명명된 필터는 별도로 저장됩니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `Ignore`.

#### 3. Unignore

이는 개체를 숨기거나 삭제하는 것이 아닌 검색 필터입니다. AddIgnoreList 유형의 명명된 필터는 별도로 저장됩니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `Unignore`.

이는 개체를 숨기거나 삭제하는 것이 아닌 검색 필터입니다. AddIgnoreList 유형의 명명된 필터는 별도로 저장됩니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 일반 검색 무시 목록에 serial를 추가하거나 제거합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 일반 검색 무시 목록에 serial를 추가하거나 제거합니다.

    # 일반 검색 무시 목록에 serial를 추가하거나 제거합니다.
    UO.Ignore("lasttarget")
End Sub
```

**매개변수 및 실행 설명:**

- 일반 검색 무시 목록에 serial를 추가하거나 제거합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 일반 검색 무시 목록에 serial를 추가하거나 제거합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Ignore(id)는 bridge.Ignore(serial)를 호출하여 serial를 State.IgnoredSerials에 추가합니다.
    # Ignore(id,stateValue)는 Ignore 또는 Unignore를 선택합니다. 비어 있지 않은 문자열은 셀 수 없습니다.
    # true: 나열된 스위치 단어가 별도로 처리됩니다.

    # Ignore(id)는 bridge.Ignore(serial)를 호출하여 serial를 State.IgnoredSerials에 추가합니다. Ignore(id,stateValue)는 Ignore 또는 Unignore를 선택합니다. 비어 있지 않은 문자열은 참으로 간주될 수 없습니다. 나열된 이스케이프 단어는 별도로 처리됩니다.
    UO.Ignore("lasttarget", "off")
End Sub
```

**매개변수 및 실행 설명:**

- Ignore(id)는 bridge.Ignore(serial)를 호출하여 serial를 State.IgnoredSerials에 추가합니다. Ignore(id,stateValue)는 Ignore 또는 Unignore를 선택합니다. 비어 있지 않은 문자열은 참으로 간주될 수 없습니다. 나열된 이스케이프 단어는 별도로 처리됩니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 일반 검색 무시 목록에 serial를 추가하거나 제거합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 이는 개체를 숨기거나 삭제하는 것이 아닌 검색 필터입니다. AddIgnoreList 유형의 명명된 필터
    # 별도로 보관됩니다.

    # 이는 개체를 숨기거나 삭제하는 것이 아닌 검색 필터입니다. AddIgnoreList 유형의 명명된 필터는 별도로 저장됩니다.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.Ignore(id, 1)
        UO.Print(UO.GetIgnoreList())
        UO.Ignore(id, 0)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 이는 개체를 숨기거나 삭제하는 것이 아닌 검색 필터입니다. AddIgnoreList 유형의 명명된 필터는 별도로 저장됩니다.

---

[ru](API-UO-Ignore) · [en](API-UO-Ignore-en) · [uk](API-UO-Ignore-uk) · [de](API-UO-Ignore-de) · [fr](API-UO-Ignore-fr) · [it](API-UO-Ignore-it) · [es](API-UO-Ignore-es) · [zh-tw](API-UO-Ignore-zh-tw) · [ja](API-UO-Ignore-ja) · [ko](API-UO-Ignore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
