# UO.ReqProfile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

잘 알려진 profile 문자 텍스트를 인쇄합니다.

## 정확한 구문

```text
UO.ReqProfile() -> Unit
UO.ReqProfile(mobile:Any) -> Unit
```

## 매개변수

- `mobile` — 선택적 serial/별칭. 인수 없음 - "lasttarget". 이것은 로컬 ClassicUO 설정 프로필이 아닙니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- ExecuteLegacyManualAlias는 GetProfile를 호출한 다음 SystemMessage를 호출합니다. Bridge.GetProfile는 RequestProfile를 보낸 다음 25 ms를 일시 중지하면서 최대 3초 동안 CharacterPanels.Profile.CurrentText를 확인합니다. 이미 존재하는 텍스트는 즉시 반환될 수 있습니다. timeout를 사용하면 메시지를 표시하고 빈 줄을 제공합니다. 이 명령은 텍스트를 인쇄하지만 반환하지는 않습니다.
- String 값의 경우 UO.GetProfile를 사용합니다. 텍스트의 존재는 성공적인 이름 변경이나 캐릭터 상태의 증거가 아닙니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteLegacyManualAlias

잘 알려진 profile 문자 텍스트를 인쇄합니다.

ExecuteLegacyManualAlias는 GetProfile를 호출한 다음 SystemMessage를 호출합니다. Bridge.GetProfile는 RequestProfile를 보낸 다음 25 ms를 일시 중지하면서 최대 3초 동안 CharacterPanels.Profile.CurrentText를 확인합니다. 이미 존재하는 텍스트는 즉시 반환될 수 있습니다. timeout를 사용하면 메시지를 표시하고 빈 줄을 제공합니다. 이 명령은 텍스트를 인쇄하지만 반환하지는 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

#### 2. GetProfile

ExecuteLegacyManualAlias는 GetProfile를 호출한 다음 SystemMessage를 호출합니다. Bridge.GetProfile는 RequestProfile를 보낸 다음 25 ms를 일시 중지하면서 최대 3초 동안 CharacterPanels.Profile.CurrentText를 확인합니다. 이미 존재하는 텍스트는 즉시 반환될 수 있습니다. timeout를 사용하면 메시지를 표시하고 빈 줄을 제공합니다. 이 명령은 텍스트를 인쇄하지만 반환하지는 않습니다.

String 값의 경우 UO.GetProfile를 사용합니다. 텍스트의 존재는 성공적인 이름 변경이나 캐릭터 상태의 증거가 아닙니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetProfile`.

#### 3. GetProfile

String 값의 경우 UO.GetProfile를 사용합니다. 텍스트의 존재는 성공적인 이름 변경이나 캐릭터 상태의 증거가 아닙니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetProfile`.

String 값의 경우 UO.GetProfile를 사용합니다. 텍스트의 존재는 성공적인 이름 변경이나 캐릭터 상태의 증거가 아닙니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 잘 알려진 profile 문자 텍스트를 인쇄합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 잘 알려진 profile 문자 텍스트를 인쇄합니다.

    # 잘 알려진 profile 문자 텍스트를 인쇄합니다.
    UO.ReqProfile()
End Sub
```

**매개변수 및 실행 설명:**

- 잘 알려진 profile 문자 텍스트를 인쇄합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 잘 알려진 profile 문자 텍스트를 인쇄합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # ExecuteLegacyManualAlias는 GetProfile를 호출한 다음 SystemMessage를 호출합니다. Bridge.GetProfile
    # RequestProfile를 보낸 다음 최대 3초까지 CharacterPanels.Profile.CurrentText를 확인합니다.
    # 25 ms를 일시 중지합니다. 이미 존재하는 텍스트는 즉시 반환될 수 있습니다. timeout가 메시지를 표시하고
    # 빈 줄. 이 명령은 텍스트를 인쇄하지만 반환하지는 않습니다.

    # ExecuteLegacyManualAlias는 GetProfile를 호출한 다음 SystemMessage를 호출합니다. Bridge.GetProfile는 RequestProfile를 보낸 다음 25 ms를 일시 중지하면서 최대 3초 동안 CharacterPanels.Profile.CurrentText를 확인합니다. 이미 존재하는 텍스트는 즉시 반환될 수 있습니다. timeout를 사용하면 메시지를 표시하고 빈 줄을 제공합니다. 이 명령은 텍스트를 인쇄하지만 반환하지는 않습니다.
    UO.ReqProfile("self")
End Sub
```

**매개변수 및 실행 설명:**

- ExecuteLegacyManualAlias는 GetProfile를 호출한 다음 SystemMessage를 호출합니다. Bridge.GetProfile는 RequestProfile를 보낸 다음 25 ms를 일시 중지하면서 최대 3초 동안 CharacterPanels.Profile.CurrentText를 확인합니다. 이미 존재하는 텍스트는 즉시 반환될 수 있습니다. timeout를 사용하면 메시지를 표시하고 빈 줄을 제공합니다. 이 명령은 텍스트를 인쇄하지만 반환하지는 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 잘 알려진 profile 문자 텍스트를 인쇄합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # String 값의 경우 UO.GetProfile를 사용합니다. 텍스트의 존재는 증거가 아닙니다.
    # 성공적인 이름 변경 또는 캐릭터 상태.

    # String 값의 경우 UO.GetProfile를 사용합니다. 텍스트의 존재는 성공적인 이름 변경이나 캐릭터 상태의 증거가 아닙니다.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.ReqProfile(id)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- String 값의 경우 UO.GetProfile를 사용합니다. 텍스트의 존재는 성공적인 이름 변경이나 캐릭터 상태의 증거가 아닙니다.

---

[ru](API-UO-ReqProfile) · [en](API-UO-ReqProfile-en) · [uk](API-UO-ReqProfile-uk) · [de](API-UO-ReqProfile-de) · [fr](API-UO-ReqProfile-fr) · [it](API-UO-ReqProfile-it) · [es](API-UO-ReqProfile-es) · [zh-tw](API-UO-ReqProfile-zh-tw) · [ja](API-UO-ReqProfile-ja) · [ko](API-UO-ReqProfile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
