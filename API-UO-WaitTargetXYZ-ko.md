# UO.WaitTargetXYZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

다음 서버 시야를 위해 graphic=0로 좌표 대상을 준비합니다.

## 정확한 구문

```text
UO.WaitTargetXYZ(X:Any, Y:Any, Z:Any) -> Unit
```

## 매개변수

- `X` — 현재 지도 0..65535의 세계 좌표 X입니다. 이는 화면 픽셀이나 검프 좌표가 아닙니다.
- `x` — 현재 지도 0..65535의 세계 좌표 X입니다. 이는 화면 픽셀이나 검프 좌표가 아닙니다.
- `Y` — 현재 지도 0..65535의 세계 좌표 Y입니다.
- `y` — 현재 지도 0..65535의 세계 좌표 Y입니다.
- `Z` — 게임 포인트의 높이는 네트워크 target의 경우 -128..127를 사용합니다. 이것은 바닥이나 장비의 층이 아닙니다.
- `z` — 게임 포인트의 높이는 네트워크 target의 경우 -128..127를 사용합니다. 이것은 바닥이나 장비의 층이 아닙니다.

## 반환값

Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false, serial 또는 type로 사용하지 마십시오. 호환 가능한 형식의 메타데이터 Any는 실제 결과 Unit를 변경하지 않습니다.

## 동작

- 팀은 대응만 준비합니다. 아이템, 스킬, 주문 자체를 사용하지 않습니다. 다음 서버 대상은 클라이언트 프레임을 처리할 때 준비된 대상을 받습니다.
- 연속 호출은 공통 클라이언트 대기열을 형성합니다. 객체와 좌표 대상은 한 번에 하나씩 처리됩니다. 로컬 선택 창 ClientRequest*/Info/container는 이를 소비하지 않습니다.
- CancelWaitTarget는 대기열을 지웁니다. TerminateAll는 완전히 청소합니다. 아직 실행 중인 프로시저를 중지하면 자체 보류 중인 응답도 무효화됩니다. 짧은 절차를 완료해도 일반적으로 준비된 대상이 취소되지 않습니다.
- 응답을 보내도 서버에서의 작업이 보장되지는 않습니다. 응답은 범위, 개체의 접근성, 가시성 및 작업 규칙을 확인합니다. 제어하려면 게임 결과와 로그를 사용하세요.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

다음 서버 시야를 위해 graphic=0로 좌표 대상을 준비합니다.

등록된 양식:
```text
UO.WaitTargetXYZ(X:Any, Y:Any, Z:Any) -> Unit
```

팀은 대응만 준비합니다. 아이템, 스킬, 주문 자체를 사용하지 않습니다. 다음 서버 대상은 클라이언트 프레임을 처리할 때 준비된 대상을 받습니다.

테스트된 조각 C#:
```csharp
case "waittargetxyz": WaitTargetTile(new InjectionValue(0), arguments[0], arguments[1], arguments[2]); return InjectionValue.Unit;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. WaitTargetTile

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

연속 호출은 공통 클라이언트 대기열을 형성합니다. 객체와 좌표 대상은 한 번에 하나씩 처리됩니다. 로컬 선택 창 ClientRequest*/Info/container는 이를 소비하지 않습니다.

테스트된 조각 C#:
```csharp
public void WaitTargetTile(InjectionValue selector)
        {
            string name = selector.Kind == InjectionValueKind.String
                ? (selector.String ?? string.Empty).Trim()
                : string.Empty;
            if (!name.Equals("lasttile", StringComparison.OrdinalIgnoreCase))
                throw new NativeSubrutineException("UO.WaitTargetTile(one argument) accepts only 'lasttile'.");

            int[] tile = bridge.LastTile() ?? Array.Empty<int>();
            if (tile.Length < 4)
            {
                SystemMessage("UO.WaitTargetTile: lasttile is unavailable; next target request canceled.");
                bridge.CancelNextTarget();
                return;
            }
            bridge.WaitTargetTile(tile[0], tile[1], tile[2], tile[3]);
            ticksTarget = Timer();
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `WaitTargetTile`.

#### 3. WaitTargetTile

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

CancelWaitTarget는 대기열을 지웁니다. TerminateAll는 완전히 청소합니다. 아직 실행 중인 프로시저를 중지하면 자체 보류 중인 응답도 무효화됩니다. 짧은 절차를 완료해도 일반적으로 준비된 대상이 취소되지 않습니다.

테스트된 조각 C#:
```csharp
public void WaitTargetTile(InjectionValue x, InjectionValue y, InjectionValue z)
            => WaitTargetTile(new InjectionValue(0), x, y, z);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `WaitTargetTile`.

#### 4. WaitTargetTile

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

응답을 보내도 서버에서의 작업이 보장되지는 않습니다. 응답은 범위, 개체의 접근성, 가시성 및 작업 규칙을 확인합니다. 제어하려면 게임 결과와 로그를 사용하세요.

테스트된 조각 C#:
```csharp
public void WaitTargetTile(InjectionValue type, InjectionValue x, InjectionValue y, InjectionValue z)
        {
            bridge.WaitTargetTile(ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z));
            ticksTarget = Timer();
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `WaitTargetTile`.

#### 5. LastTile

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

응답을 보내도 서버에서의 작업이 보장되지는 않습니다. 응답은 범위, 개체의 접근성, 가시성 및 작업 규칙을 확인합니다. 제어하려면 게임 결과와 로그를 사용하세요.

테스트된 조각 C#:
```csharp
public int[] LastTile() => Invoke(() =>
        {
            LastTargetInfo info = _world.TargetManager.LastTargetInfo;
            return new[] { (int)info.Graphic, (int)info.X, (int)info.Y, (int)info.Z };
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `LastTile`.

#### 6. CancelNextTarget

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

응답을 보내도 서버에서의 작업이 보장되지는 않습니다. 응답은 범위, 개체의 접근성, 가시성 및 작업 규칙을 확인합니다. 제어하려면 게임 결과와 로그를 사용하세요.

테스트된 조각 C#:
```csharp
public void CancelNextTarget() => Invoke(() => _manager.CancelNextServerTarget(_cancellationToken));
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `CancelNextTarget`.

#### 7. WaitTargetTile

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

응답을 보내도 서버에서의 작업이 보장되지는 않습니다. 응답은 범위, 개체의 접근성, 가시성 및 작업 규칙을 확인합니다. 제어하려면 게임 결과와 로그를 사용하세요.

테스트된 조각 C#:
```csharp
public void WaitTargetTile(int type, int x, int y, int z) => _manager.QueueTargetTile((ushort)type, (ushort)x, (ushort)y, (short)z, _cancellationToken);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `WaitTargetTile`.

Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false, serial 또는 type로 사용하지 마십시오. 호환 가능한 형식의 메타데이터 Any는 실제 결과 Unit를 변경하지 않습니다.


## 예제

### 세계의 한 지점을 지정하세요.

```vb
# 세계의 한 지점을 지정하세요.
#
# 다음 서버 시야를 위해 graphic=0로 좌표 대상을 준비합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false로 사용하지 마십시오.
# serial 또는 type. 호환 가능한 형식의 메타데이터 Any는 실제 결과 Unit를 변경하지 않습니다.

SUB Main()
    # X=1445, Y=1690, Z=0. Graphic는 0와 같습니다.
    # 서버 좌표계가 나타나면 응답이 전송됩니다.

    UO.WaitTargetXYZ(1445, 1690, 0)
END SUB
```

**매개변수 및 실행 설명:**

- X=1445, Y=1690, Z=0. Graphic는 0와 같습니다.
- 서버 좌표계가 나타나면 응답이 전송됩니다.

### 캐릭터 아래 포인트 사용

```vb
# 캐릭터 아래 포인트 사용
#
# 다음 서버 시야를 위해 graphic=0로 좌표 대상을 준비합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false로 사용하지 마십시오.
# serial 또는 type. 호환 가능한 형식의 메타데이터 Any는 실제 결과 Unit를 변경하지 않습니다.

SUB Main()
    # X/Y/Z는 자신의 캐릭터에서 읽어옵니다.
    # 이는 캐릭터의 serial에 있는 object target가 아닌 좌표 대상입니다. 후자의 경우 필요합니다
    # WaitTargetSelf.

    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    UO.WaitTargetXYZ(x, y, z)
END SUB
```

**매개변수 및 실행 설명:**

- X/Y/Z는 자신의 캐릭터에서 읽어옵니다.
- 이는 캐릭터의 serial에 있는 object target가 아닌 좌표 대상입니다. 후자의 경우 WaitTargetSelf가 필요합니다.

### 도구에 대한 포인트 준비

```vb
# 도구에 대한 포인트 준비
#
# 다음 서버 시야를 위해 graphic=0로 좌표 대상을 준비합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false로 사용하지 마십시오.
# serial 또는 type. 호환 가능한 형식의 메타데이터 Any는 실제 결과 Unit를 변경하지 않습니다.

SUB Main()
    # 좌표를 추출 지점으로 바꿉니다. UseType는 배낭에서 어떤 색상의 삽 type=0x0F39를 찾고 있습니다.
    # 적합한 도구가 없는 경우 먼저 CancelWaitTarget를 통해 프렙을 제거하십시오.
    # 다른 행동으로 넘어갑니다.

    UO.CancelWaitTarget()
    UO.WaitTargetXYZ(1445, 1690, 0)
    UO.UseType(0x0F39, -1)
END SUB
```

**매개변수 및 실행 설명:**

- 좌표를 추출 지점으로 바꿉니다. UseType는 배낭에서 어떤 색상의 삽 type=0x0F39를 찾고 있습니다.
- 적합한 도구가 없으면 다른 작업으로 이동하기 전에 CancelWaitTarget를 통해 프렙을 제거하십시오.

---

[ru](API-UO-WaitTargetXYZ) · [en](API-UO-WaitTargetXYZ-en) · [uk](API-UO-WaitTargetXYZ-uk) · [de](API-UO-WaitTargetXYZ-de) · [fr](API-UO-WaitTargetXYZ-fr) · [it](API-UO-WaitTargetXYZ-it) · [es](API-UO-WaitTargetXYZ-es) · [zh-tw](API-UO-WaitTargetXYZ-zh-tw) · [ja](API-UO-WaitTargetXYZ-ja) · [ko](API-UO-WaitTargetXYZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
