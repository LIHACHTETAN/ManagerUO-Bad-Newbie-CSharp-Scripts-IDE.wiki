# UO.TargetByResource

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

graphic에서 아이템을 검색하고, 주어진 타겟을 준비하여 찾은 아이템을 사용합니다.

## 정확한 구문

```text
UO.TargetByResource(ObjID:Any, Resource:Any) -> Unit
```

## 매개변수

- `ObjID` — Serial/ID 개체: Integer, 숫자/hex 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.
- `Resource` — 검색할 Graphic/type 항목, ResolveType 허용; 이는 Pascal API의 필드 번호 resource가 아닙니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- 이 구현에서는 FindType(ResolveType(Resource), -1, 0, -1, true) 항목을 검색합니다. found != 0이면 먼저 bridge.WaitTargetObject(ObjID) 다음으로 bridge.UseObject(found)입니다.
- 아무것도 발견되지 않았습니다. 아무것도 설치되거나 사용되지 않았습니다. 이 명령은 별도의 resource-target 패킷을 보내지 않습니다. scope=0는 인벤토리 콘텐츠/장비를 포함하여 RootContainer=Player.Serial인 항목을 선택합니다. recursive=true는 bridge에 의해 전송되지만 이 분기 scope0 자체는 RootContainer를 사용합니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

graphic에서 아이템을 검색하고, 주어진 타겟을 준비하여 찾은 아이템을 사용합니다.

이 구현에서는 FindType(ResolveType(Resource), -1, 0, -1, true) 항목을 검색합니다. found != 0이면 먼저 bridge.WaitTargetObject(ObjID) 다음으로 bridge.UseObject(found)입니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. FindType

이 구현에서는 FindType(ResolveType(Resource), -1, 0, -1, true) 항목을 검색합니다. found != 0이면 먼저 bridge.WaitTargetObject(ObjID) 다음으로 bridge.UseObject(found)입니다.

아무것도 발견되지 않았습니다. 아무것도 설치되거나 사용되지 않았습니다. 이 명령은 별도의 resource-target 패킷을 보내지 않습니다. scope=0는 인벤토리 콘텐츠/장비를 포함하여 RootContainer=Player.Serial인 항목을 선택합니다. recursive=true는 bridge에 의해 전송되지만 이 분기 scope0 자체는 RootContainer를 사용합니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `FindType`.

#### 3. WaitTargetObject

아무것도 발견되지 않았습니다. 아무것도 설치되거나 사용되지 않았습니다. 이 명령은 별도의 resource-target 패킷을 보내지 않습니다. scope=0는 인벤토리 콘텐츠/장비를 포함하여 RootContainer=Player.Serial인 항목을 선택합니다. recursive=true는 bridge에 의해 전송되지만 이 분기 scope0 자체는 RootContainer를 사용합니다.

아무것도 발견되지 않았습니다. 아무것도 설치되거나 사용되지 않았습니다. 이 명령은 별도의 resource-target 패킷을 보내지 않습니다. scope=0는 인벤토리 콘텐츠/장비를 포함하여 RootContainer=Player.Serial인 항목을 선택합니다. recursive=true는 bridge에 의해 전송되지만 이 분기 scope0 자체는 RootContainer를 사용합니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `WaitTargetObject`.

#### 4. UseObject

아무것도 발견되지 않았습니다. 아무것도 설치되거나 사용되지 않았습니다. 이 명령은 별도의 resource-target 패킷을 보내지 않습니다. scope=0는 인벤토리 콘텐츠/장비를 포함하여 RootContainer=Player.Serial인 항목을 선택합니다. recursive=true는 bridge에 의해 전송되지만 이 분기 scope0 자체는 RootContainer를 사용합니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `UseObject`.

아무것도 발견되지 않았습니다. 아무것도 설치되거나 사용되지 않았습니다. 이 명령은 별도의 resource-target 패킷을 보내지 않습니다. scope=0는 인벤토리 콘텐츠/장비를 포함하여 RootContainer=Player.Serial인 항목을 선택합니다. recursive=true는 bridge에 의해 전송되지만 이 분기 scope0 자체는 RootContainer를 사용합니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# graphic에서 아이템을 검색하고, 주어진 타겟을 준비하여 찾은 아이템을 사용합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # graphic에서 아이템을 검색하고, 주어진 타겟을 준비하여 찾은 아이템을 사용합니다.

    # graphic에서 아이템을 검색하고, 주어진 타겟을 준비하여 찾은 아이템을 사용합니다.
    UO.TargetByResource("self", "0x0E21")
End Sub
```

**매개변수 및 실행 설명:**

- graphic에서 아이템을 검색하고, 주어진 타겟을 준비하여 찾은 아이템을 사용합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# graphic에서 아이템을 검색하고, 주어진 타겟을 준비하여 찾은 아이템을 사용합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 이 구현에서는 FindType(ResolveType(Resource), -1, 0, -1, true)가 항목을 검색합니다. 만약 found !=
    # 0, 먼저 bridge.WaitTargetObject(ObjID), 그다음 bridge.UseObject(found).

    # 이 구현에서는 FindType(ResolveType(Resource), -1, 0, -1, true) 항목을 검색합니다. found != 0이면 먼저 bridge.WaitTargetObject(ObjID) 다음으로 bridge.UseObject(found)입니다.
    If UO.Exists("lasttarget") Then
        UO.TargetByResource("lasttarget", "0x0E21")
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 이 구현에서는 FindType(ResolveType(Resource), -1, 0, -1, true) 항목을 검색합니다. found != 0이면 먼저 bridge.WaitTargetObject(ObjID) 다음으로 bridge.UseObject(found)입니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# graphic에서 아이템을 검색하고, 주어진 타겟을 준비하여 찾은 아이템을 사용합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 아무것도 발견되지 않았습니다. 아무것도 설치되거나 사용되지 않았습니다. 이 명령은 별도의 메시지를 보내지 않습니다.
    # resource-target 패키지; scope=0는 다음을 포함하여 RootContainer=Player.Serial인 항목을 선택합니다.
    # 재고 내용물/장비; recursive=true는 bridge에 의해 전송되지만 이 분기는 scope0 자체입니다.
    # RootContainer를 사용합니다.

    # 아무것도 발견되지 않았습니다. 아무것도 설치되거나 사용되지 않았습니다. 이 명령은 별도의 resource-target 패킷을 보내지 않습니다. scope=0는 인벤토리 콘텐츠/장비를 포함하여 RootContainer=Player.Serial인 항목을 선택합니다. recursive=true는 bridge에 의해 전송되지만 이 분기 scope0 자체는 RootContainer를 사용합니다.
    UO.TargetByResource("self", "0x0E21")
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**매개변수 및 실행 설명:**

- 아무것도 발견되지 않았습니다. 아무것도 설치되거나 사용되지 않았습니다. 이 명령은 별도의 resource-target 패킷을 보내지 않습니다. scope=0는 인벤토리 콘텐츠/장비를 포함하여 RootContainer=Player.Serial인 항목을 선택합니다. recursive=true는 bridge에 의해 전송되지만 이 분기 scope0 자체는 RootContainer를 사용합니다.

---

[ru](API-UO-TargetByResource) · [en](API-UO-TargetByResource-en) · [uk](API-UO-TargetByResource-uk) · [de](API-UO-TargetByResource-de) · [fr](API-UO-TargetByResource-fr) · [it](API-UO-TargetByResource-it) · [es](API-UO-TargetByResource-es) · [zh-tw](API-UO-TargetByResource-zh-tw) · [ja](API-UO-TargetByResource-ja) · [ko](API-UO-TargetByResource-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
