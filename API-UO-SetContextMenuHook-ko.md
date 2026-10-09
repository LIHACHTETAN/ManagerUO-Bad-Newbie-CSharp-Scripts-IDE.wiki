# UO.SetContextMenuHook

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

상황에 맞는 메뉴 항목의 일회성 선택을 등록합니다.

## 정확한 구문

```text
UO.SetContextMenuHook(MenuID:Any, EntryNumber:Any) -> Unit
```

## 매개변수

- `MenuID` — Serial 메뉴 객체, uint로 캐스트; 0는 모든 serial에 맞습니다. 이것은 server gump ID가 아닙니다.
- `EntryNumber` — 0부터 시작하는 항목 인덱스이며 음수는 대기 중인 context hook을 끕니다. 0..GetArrayLength(UO.GetContextMenu())-1.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- Bridge는 _contextMenuSerial/_contextMenuEntry가 저장되는 _manager.SetContextMenuHook로 데이터를 전송합니다. ProcessMenuHooks 핸들러는 기존 일치 context menu를 기다리고 있습니다.
- SelectYokoItem가 성공하면 필드가 0/-1로 지워집니다. 이 setter에서는 메뉴를 요청하지 않습니다. RequestContextMenu만 사용하세요. 호출 자체는 서버 작업을 차단하거나 확인하지 않습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

상황에 맞는 메뉴 항목의 일회성 선택을 등록합니다.

Bridge는 _contextMenuSerial/_contextMenuEntry가 저장되는 _manager.SetContextMenuHook로 데이터를 전송합니다. ProcessMenuHooks 핸들러는 기존 일치 context menu를 기다리고 있습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. SetContextMenuHook

Bridge는 _contextMenuSerial/_contextMenuEntry가 저장되는 _manager.SetContextMenuHook로 데이터를 전송합니다. ProcessMenuHooks 핸들러는 기존 일치 context menu를 기다리고 있습니다.

SelectYokoItem가 성공하면 필드가 0/-1로 지워집니다. 이 setter에서는 메뉴를 요청하지 않습니다. RequestContextMenu만 사용하세요. 호출 자체는 서버 작업을 차단하거나 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `SetContextMenuHook`.

#### 3. SetContextMenuHook

SelectYokoItem가 성공하면 필드가 0/-1로 지워집니다. 이 setter에서는 메뉴를 요청하지 않습니다. RequestContextMenu만 사용하세요. 호출 자체는 서버 작업을 차단하거나 확인하지 않습니다.

SelectYokoItem가 성공하면 필드가 0/-1로 지워집니다. 이 setter에서는 메뉴를 요청하지 않습니다. RequestContextMenu만 사용하세요. 호출 자체는 서버 작업을 차단하거나 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 기능 `SetContextMenuHook`.

#### 4. ProcessMenuHooks

SelectYokoItem가 성공하면 필드가 0/-1로 지워집니다. 이 setter에서는 메뉴를 요청하지 않습니다. RequestContextMenu만 사용하세요. 호출 자체는 서버 작업을 차단하거나 확인하지 않습니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 기능 `ProcessMenuHooks`.

SelectYokoItem가 성공하면 필드가 0/-1로 지워집니다. 이 setter에서는 메뉴를 요청하지 않습니다. RequestContextMenu만 사용하세요. 호출 자체는 서버 작업을 차단하거나 확인하지 않습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 상황에 맞는 메뉴 항목의 일회성 선택을 등록합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 상황에 맞는 메뉴 항목의 일회성 선택을 등록합니다.

    # 상황에 맞는 메뉴 항목의 일회성 선택을 등록합니다.
    UO.SetContextMenuHook(0, 0)
End Sub
```

**매개변수 및 실행 설명:**

- 상황에 맞는 메뉴 항목의 일회성 선택을 등록합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 상황에 맞는 메뉴 항목의 일회성 선택을 등록합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Bridge는 데이터가 저장되는 _manager.SetContextMenuHook로 데이터를 전송합니다.
    # _contextMenuSerial/_contextMenuEntry. ProcessMenuHooks 핸들러가 기존 일치를 기다리고 있습니다.
    # context menu.

    # Bridge는 _contextMenuSerial/_contextMenuEntry가 저장되는 _manager.SetContextMenuHook로 데이터를 전송합니다. ProcessMenuHooks 핸들러는 기존 일치 context menu를 기다리고 있습니다.
    Dim id = UO.GetSerial("lasttarget")
    UO.SetContextMenuHook(UO.Hex2Int(id), 0)
    UO.RequestContextMenu(id)
End Sub
```

**매개변수 및 실행 설명:**

- Bridge는 _contextMenuSerial/_contextMenuEntry가 저장되는 _manager.SetContextMenuHook로 데이터를 전송합니다. ProcessMenuHooks 핸들러는 기존 일치 context menu를 기다리고 있습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 상황에 맞는 메뉴 항목의 일회성 선택을 등록합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # SelectYokoItem가 성공하면 필드가 0/-1로 지워집니다. 이 setter에서는 메뉴를 요청하지 않습니다.
    # RequestContextMenu를 별도로 사용하세요. 호출 자체는 서버를 차단하거나 확인하지 않습니다.
    # 행동.

    # SelectYokoItem가 성공하면 필드가 0/-1로 지워집니다. 이 setter에서는 메뉴를 요청하지 않습니다. RequestContextMenu만 사용하세요. 호출 자체는 서버 작업을 차단하거나 확인하지 않습니다.
    UO.SetContextMenuHook(0, -1)
    UO.Print(UO.GetContextMenu())
End Sub
```

**매개변수 및 실행 설명:**

- SelectYokoItem가 성공하면 필드가 0/-1로 지워집니다. 이 setter에서는 메뉴를 요청하지 않습니다. RequestContextMenu만 사용하세요. 호출 자체는 서버 작업을 차단하거나 확인하지 않습니다.

---

[ru](API-UO-SetContextMenuHook) · [en](API-UO-SetContextMenuHook-en) · [uk](API-UO-SetContextMenuHook-uk) · [de](API-UO-SetContextMenuHook-de) · [fr](API-UO-SetContextMenuHook-fr) · [it](API-UO-SetContextMenuHook-it) · [es](API-UO-SetContextMenuHook-es) · [zh-tw](API-UO-SetContextMenuHook-zh-tw) · [ja](API-UO-SetContextMenuHook-ja) · [ko](API-UO-SetContextMenuHook-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
