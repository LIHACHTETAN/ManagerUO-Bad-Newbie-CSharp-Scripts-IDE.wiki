# UO.Target

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

예상 대상을 취소/설정하거나 명시적인 target 패킷을 보냅니다.

## 정확한 구문

```text
UO.Target() -> Unit
UO.Target(object:Any) -> Unit
UO.Target(targetKey:Any, target:Any) -> Unit
UO.Target(targetKey:Any, target:Any, targetType:Any, type:Any, x:Any, y:Any, z:Any) -> Unit
```

## 매개변수

- `object` — 인수 중 하나: serial/별칭은 WaitTargetObject를 통해 설정됩니다. 인수 없음 - CancelTarget.
- `targetKey` — 2/7 형식에서 인수 Integer ID target 요청은 일반적으로 UO.TargetID()입니다. keypress가 아닌 패킷으로 직접 전송됩니다.
- `target` — 형식 2: serial/별칭 또는 "lasttile". 양식 7: serial 개체; "ground"는 serial=0를 유지합니다.
- `targetType` — 7 형식만 해당: 프로토콜 유형 target, 일반적으로 0 개체, 1 tile. byte로 축소되었습니다.
- `type` — 7 형식만 해당: graphic 및 tile/알 수 없는 개체에 대한 세계 좌표; graphic/X/Y는 ushort로, Z는 sbyte로 축소됩니다. 알려진 entity의 경우 bridge는 이를 실제 필드 entity로 바꿉니다.
- `x` — 7 형식만 해당: graphic 및 tile/알 수 없는 개체에 대한 세계 좌표; graphic/X/Y는 ushort로, Z는 sbyte로 축소됩니다. 알려진 entity의 경우 bridge는 이를 실제 필드 entity로 바꿉니다.
- `y` — 7 형식만 해당: graphic 및 tile/알 수 없는 개체에 대한 세계 좌표; graphic/X/Y는 ushort로, Z는 sbyte로 축소됩니다. 알려진 entity의 경우 bridge는 이를 실제 필드 entity로 바꿉니다.
- `z` — 7 형식만 해당: graphic 및 tile/알 수 없는 개체에 대한 세계 좌표; graphic/X/Y는 ushort로, Z는 sbyte로 축소됩니다. 알려진 entity의 경우 bridge는 이를 실제 필드 entity로 바꿉니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- 인수가 없거나 하나인 양식은 ExecuteLegacyManualAlias로 이동하여 대기열을 관리합니다. 2/7 양식은 Target를 직접 호출하고 다음 대상의 대기열이 아닌 Send_TargetObject를 보냅니다.
- 2 "lasttile" 형식에서는 저장된 tile 대상의 graphic/X/Y/Z를 사용합니다. 부재하면 메시지가 표시됩니다. 알 수 없는 개체 별칭도 메시지를 표시합니다. targetType=0인 양식 7는 serial를 해결하려고 시도합니다. 다른 유형은 serial=0를 유지합니다.
- Bridge.Target는 활성 cursor/targetKey 일치를 확인하지 않습니다. 현재 ID를 전달합니다. 이전 요청의 이전 key를 사용하지 마세요. 호출은 서버에서 수락될 때까지 기다리지 않습니다.
- 명시적 2/7 인수 형식은 패킷을 직접 보냅니다. 음수 serial은 0이 되고 targetKey는 uint로 변환하며 로컬 대상 커서·큐를 지우거나 TicksTarget를 갱신하지 않습니다. 활성 클라이언트 커서에 대한 TargetToObject/TargetToTile은 다른 경로를 사용합니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteLegacyManualAlias

예상 대상을 취소/설정하거나 명시적인 target 패킷을 보냅니다.

인수가 없거나 하나인 양식은 ExecuteLegacyManualAlias로 이동하여 대기열을 관리합니다. 2/7 양식은 Target를 직접 호출하고 다음 대상의 대기열이 아닌 Send_TargetObject를 보냅니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

#### 2. Target

인수가 없거나 하나인 양식은 ExecuteLegacyManualAlias로 이동하여 대기열을 관리합니다. 2/7 양식은 Target를 직접 호출하고 다음 대상의 대기열이 아닌 Send_TargetObject를 보냅니다.

2 "lasttile" 형식에서는 저장된 tile 대상의 graphic/X/Y/Z를 사용합니다. 부재하면 메시지가 표시됩니다. 알 수 없는 개체 별칭도 메시지를 표시합니다. targetType=0인 양식 7는 serial를 해결하려고 시도합니다. 다른 유형은 serial=0를 유지합니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Target`.

#### 3. Target

2 "lasttile" 형식에서는 저장된 tile 대상의 graphic/X/Y/Z를 사용합니다. 부재하면 메시지가 표시됩니다. 알 수 없는 개체 별칭도 메시지를 표시합니다. targetType=0인 양식 7는 serial를 해결하려고 시도합니다. 다른 유형은 serial=0를 유지합니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `Target`.

Bridge.Target는 활성 cursor/targetKey 일치를 확인하지 않습니다. 현재 ID를 전달합니다. 이전 요청의 이전 key를 사용하지 마세요. 호출은 서버에서 수락될 때까지 기다리지 않습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 예상 대상을 취소/설정하거나 명시적인 target 패킷을 보냅니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 예상 대상을 취소/설정하거나 명시적인 target 패킷을 보냅니다.

    # 예상 대상을 취소/설정하거나 명시적인 target 패킷을 보냅니다.
    UO.Target("self")
    UO.Print(UO.Waiting())
    UO.Target()
End Sub
```

**매개변수 및 실행 설명:**

- 예상 대상을 취소/설정하거나 명시적인 target 패킷을 보냅니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 예상 대상을 취소/설정하거나 명시적인 target 패킷을 보냅니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 인수가 없거나 하나인 양식은 ExecuteLegacyManualAlias로 이동하여 대기열을 관리합니다. 양식 2/7
    # 다음 대상의 대기열이 아닌 Target를 직접 호출하고 Send_TargetObject를 보냅니다.

    # 인수가 없거나 하나인 양식은 ExecuteLegacyManualAlias로 이동하여 대기열을 관리합니다. 2/7 양식은 Target를 직접 호출하고 다음 대상의 대기열이 아닌 Send_TargetObject를 보냅니다.
    If UO.TargetPresent() Then
        UO.Target(UO.TargetID(), "self")
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 인수가 없거나 하나인 양식은 ExecuteLegacyManualAlias로 이동하여 대기열을 관리합니다. 2/7 양식은 Target를 직접 호출하고 다음 대상의 대기열이 아닌 Send_TargetObject를 보냅니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 예상 대상을 취소/설정하거나 명시적인 target 패킷을 보냅니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Bridge.Target는 활성 cursor/targetKey 일치를 확인하지 않습니다. 현재 ID를 전달합니다. 아니다
    # 이전 요청의 이전 key를 사용합니다. 호출은 서버에서 수락될 때까지 기다리지 않습니다.

    # Bridge.Target는 활성 cursor/targetKey 일치를 확인하지 않습니다. 현재 ID를 전달합니다. 이전 요청의 이전 key를 사용하지 마세요. 호출은 서버에서 수락될 때까지 기다리지 않습니다.
    If UO.TargetPresent() Then
        UO.Target(UO.TargetID(), "ground", 1, 0, UO.GetX(), UO.GetY(), UO.GetZ())
    End If
End Sub
```

**매개변수 및 실행 설명:**

- Bridge.Target는 활성 cursor/targetKey 일치를 확인하지 않습니다. 현재 ID를 전달합니다. 이전 요청의 이전 key를 사용하지 마세요. 호출은 서버에서 수락될 때까지 기다리지 않습니다.

---

[ru](API-UO-Target) · [en](API-UO-Target-en) · [uk](API-UO-Target-uk) · [de](API-UO-Target-de) · [fr](API-UO-Target-fr) · [it](API-UO-Target-it) · [es](API-UO-Target-es) · [zh-tw](API-UO-Target-zh-tw) · [ja](API-UO-Target-ja) · [ko](API-UO-Target-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
