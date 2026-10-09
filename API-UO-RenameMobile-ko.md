# UO.RenameMobile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

캐릭터/펫 이름 변경을 요청합니다.

## 정확한 구문

```text
UO.RenameMobile(MobID:Any, NewName:Any) -> Unit
```

## 매개변수

- `mobile` — Serial/ID 개체: Integer, 숫자/hex 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.
- `MobID` — Serial/ID 개체: Integer, 숫자/hex 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.
- `newName` — ToString를 통한 문자 메시지; 전송된 상태로 저장됩니다.
- `NewName` — ToString를 통한 문자 메시지; 전송된 상태로 저장됩니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- 순서는 serial이고 그 다음에는 새 이름입니다. Bridge.RenameMobile는 GameActions.Rename(serial, name)를 호출합니다. API는 CanChangeName를 확인하지 않으며 로컬 Name 자체를 변경하지 않습니다.
- 서버는 이름 바꾸기 권한을 확인합니다. 애완동물의 경우 먼저 MobileCanBeRenamed를 확인하세요. 요청이 이름 승인을 보장하지는 않습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

캐릭터/펫 이름 변경을 요청합니다.

순서는 serial이고 그 다음에는 새 이름입니다. Bridge.RenameMobile는 GameActions.Rename(serial, name)를 호출합니다. API는 CanChangeName를 확인하지 않으며 로컬 Name 자체를 변경하지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. RenameMobile

순서는 serial이고 그 다음에는 새 이름입니다. Bridge.RenameMobile는 GameActions.Rename(serial, name)를 호출합니다. API는 CanChangeName를 확인하지 않으며 로컬 Name 자체를 변경하지 않습니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `RenameMobile`.

서버는 이름 바꾸기 권한을 확인합니다. 애완동물의 경우 먼저 MobileCanBeRenamed를 확인하세요. 요청이 이름 승인을 보장하지는 않습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 캐릭터/펫 이름 변경을 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 캐릭터/펫 이름 변경을 요청합니다.

    # 캐릭터/펫 이름 변경을 요청합니다.
    Dim id = UO.GetSerial("lasttarget")
    If UO.MobileCanBeRenamed(id) Then
        UO.RenameMobile(id, "Companion")
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 캐릭터/펫 이름 변경을 요청합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 캐릭터/펫 이름 변경을 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 순서는 serial이고 그 다음에는 새 이름입니다. Bridge.RenameMobile는 GameActions.Rename(serial,
    # name). API는 CanChangeName를 확인하지 않으며 로컬 Name 자체를 변경하지 않습니다.

    # 순서는 serial이고 그 다음에는 새 이름입니다. Bridge.RenameMobile는 GameActions.Rename(serial, name)를 호출합니다. API는 CanChangeName를 확인하지 않으며 로컬 Name 자체를 변경하지 않습니다.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) And UO.MobileCanBeRenamed(id) Then
        UO.RenameMobile(id, "Guardian")
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 순서는 serial이고 그 다음에는 새 이름입니다. Bridge.RenameMobile는 GameActions.Rename(serial, name)를 호출합니다. API는 CanChangeName를 확인하지 않으며 로컬 Name 자체를 변경하지 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 캐릭터/펫 이름 변경을 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 서버는 이름 바꾸기 권한을 확인합니다. 애완동물의 경우 먼저 MobileCanBeRenamed를 확인하세요.
    # 요청이 이름 승인을 보장하지는 않습니다.

    # 서버는 이름 바꾸기 권한을 확인합니다. 애완동물의 경우 먼저 MobileCanBeRenamed를 확인하세요. 요청이 이름 승인을 보장하지는 않습니다.
    RenamePet(UO.GetSerial("lasttarget"), "Companion")
End Sub

Sub RenamePet(id, name)
    # 로컬 속성 확인을 통해 요청 전송 가능
    If UO.MobileCanBeRenamed(id) And Len(name) > 0 Then
        UO.RenameMobile(id, name)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 서버는 이름 바꾸기 권한을 확인합니다. 애완동물의 경우 먼저 MobileCanBeRenamed를 확인하세요. 요청이 이름 승인을 보장하지는 않습니다.

---

[ru](API-UO-RenameMobile) · [en](API-UO-RenameMobile-en) · [uk](API-UO-RenameMobile-uk) · [de](API-UO-RenameMobile-de) · [fr](API-UO-RenameMobile-fr) · [it](API-UO-RenameMobile-it) · [es](API-UO-RenameMobile-es) · [zh-tw](API-UO-RenameMobile-zh-tw) · [ja](API-UO-RenameMobile-ja) · [ko](API-UO-RenameMobile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
