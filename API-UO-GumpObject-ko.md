# UO.GumpObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

후속 호출을 위해 기존 서버 gump를 선택합니다.

## 정확한 구문

```text
UO.GumpObject(gumpId:Any) -> Unit
```

## 매개변수

- `id` — Integer: 먼저 LocalSerial 또는 ServerSerial와 일치한 다음 현재 목록 gumps의 0 인덱스와 일치합니다. ID 버튼이 아닙니다.
- `gumpId` — Integer: 먼저 LocalSerial 또는 ServerSerial와 일치한 다음 현재 목록 gumps의 0 인덱스와 일치합니다. ID 버튼이 아닙니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- Bridge.SelectGump는 _selectedServerGump를 저장합니다. serial가 일치하지 않으면 0..countZ-1 인덱스를 사용합니다. 찾을 수 없음 - 선택한 gump가 null가 되고 메시지가 표시됩니다.
- Gump가 열리지 않고 서버에 응답이 전송되지 않습니다. 창이 열리거나 닫힐 때 인덱스가 변경됩니다. stable 선택의 경우 현재 serial/id를 사용합니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteLegacyManualAlias

후속 호출을 위해 기존 서버 gump를 선택합니다.

Bridge.SelectGump는 _selectedServerGump를 저장합니다. serial가 일치하지 않으면 0..countZ-1 인덱스를 사용합니다. 찾을 수 없음 - 선택한 gump가 null가 되고 메시지가 표시됩니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

#### 2. SelectGump

Bridge.SelectGump는 _selectedServerGump를 저장합니다. serial가 일치하지 않으면 0..countZ-1 인덱스를 사용합니다. 찾을 수 없음 - 선택한 gump가 null가 되고 메시지가 표시됩니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `SelectGump`.

Gump가 열리지 않고 서버에 응답이 전송되지 않습니다. 창이 열리거나 닫힐 때 인덱스가 변경됩니다. stable 선택의 경우 현재 serial/id를 사용합니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 후속 호출을 위해 기존 서버 gump를 선택합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 후속 호출을 위해 기존 서버 gump를 선택합니다.

    # 후속 호출을 위해 기존 서버 gump를 선택합니다.
    If UO.GumpExists(0) Then
        UO.GumpObject(0)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 후속 호출을 위해 기존 서버 gump를 선택합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 후속 호출을 위해 기존 서버 gump를 선택합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Bridge.SelectGump는 _selectedServerGump를 저장합니다. serial가 일치하지 않으면 인덱스를 가져옵니다.
    # 0..count-1. 찾을 수 없음 - 선택한 gump가 null가 되고 메시지가 표시됩니다.

    # Bridge.SelectGump는 _selectedServerGump를 저장합니다. serial가 일치하지 않으면 0..countZ-1 인덱스를 사용합니다. 찾을 수 없음 - 선택한 gump가 null가 되고 메시지가 표시됩니다.
    If UO.GetGumpsCount() > 0 Then
        Dim serial = UO.GetGumpSerial(0)
        UO.GumpObject(serial)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- Bridge.SelectGump는 _selectedServerGump를 저장합니다. serial가 일치하지 않으면 0..countZ-1 인덱스를 사용합니다. 찾을 수 없음 - 선택한 gump가 null가 되고 메시지가 표시됩니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 후속 호출을 위해 기존 서버 gump를 선택합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Gump가 열리지 않고 서버에 응답이 전송되지 않습니다. 열거나 닫을 때 인덱스가 변경됩니다.
    # 창문; stable 선택의 경우 현재 serial/id를 사용합니다.

    # Gump가 열리지 않고 서버에 응답이 전송되지 않습니다. 창이 열리거나 닫힐 때 인덱스가 변경됩니다. stable 선택의 경우 현재 serial/id를 사용합니다.
    If UO.GetGumpsCount() > 0 Then
        UO.GumpObject(0)
        UO.Print(UO.LastGump("gumpid"))
    End If
End Sub
```

**매개변수 및 실행 설명:**

- Gump가 열리지 않고 서버에 응답이 전송되지 않습니다. 창이 열리거나 닫힐 때 인덱스가 변경됩니다. stable 선택의 경우 현재 serial/id를 사용합니다.

---

[ru](API-UO-GumpObject) · [en](API-UO-GumpObject-en) · [uk](API-UO-GumpObject-uk) · [de](API-UO-GumpObject-de) · [fr](API-UO-GumpObject-fr) · [it](API-UO-GumpObject-it) · [es](API-UO-GumpObject-es) · [zh-tw](API-UO-GumpObject-zh-tw) · [ja](API-UO-GumpObject-ja) · [ko](API-UO-GumpObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
