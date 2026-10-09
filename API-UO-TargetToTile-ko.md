# UO.TargetToTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

타일 좌표를 사용하여 이미 활성화된 서버 대상에 즉시 응답합니다.

## 정확한 구문

```text
UO.TargetToTile(Tile:Any, X:Any, Y:Any, Z:Any) -> Unit
```

## 매개변수

- `Tile` — Graphic/type 타일, 0..65535, serial 아님. 0은 지정된 그래픽이 없는 좌표 대상을 나타냅니다.
- `X` — 현재 지도 0..65535의 세계 좌표 X입니다. 이는 화면 픽셀이나 검프 좌표가 아닙니다.
- `x` — 현재 지도 0..65535의 세계 좌표 X입니다. 이는 화면 픽셀이나 검프 좌표가 아닙니다.
- `Y` — 현재 지도 0..65535의 세계 좌표 Y입니다.
- `y` — 현재 지도 0..65535의 세계 좌표 Y입니다.
- `Z` — 게임 포인트의 높이는 네트워크 target의 경우 -128..127를 사용합니다. 이것은 바닥이나 장비의 층이 아닙니다.
- `z` — 게임 포인트의 높이는 네트워크 target의 경우 -128..127를 사용합니다. 이것은 바닥이나 장비의 층이 아닙니다.

## 반환값

Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false, serial 또는 type로 사용하지 마십시오. 호환 가능한 형식의 메타데이터 Any는 실제 결과 Unit를 변경하지 않습니다.

## 동작

- 활성 서버 커서가 없으면 아무 작업도 수행하지 않으며 지연된 응답을 생성하지 않습니다. 사전 준비에는 WaitTargetObject/WaitTargetTile/WaitTargetXYZ를 사용하세요.
- 로컬 ClientRequest* 및 기타 callback 조준경은 이 명령으로 처리되지 않습니다.
- graphic=0인 대상에는 십자선이 필요합니다. 물체 시력은지면을 받아들이지 않습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

타일 좌표를 사용하여 이미 활성화된 서버 대상에 즉시 응답합니다.

등록된 양식:
```text
UO.TargetToTile(Tile:Any, X:Any, Y:Any, Z:Any) -> Unit
```

활성 서버 커서가 없으면 아무 작업도 수행하지 않으며 지연된 응답을 생성하지 않습니다. 사전 준비에는 WaitTargetObject/WaitTargetTile/WaitTargetXYZ를 사용하세요.

테스트된 조각 C#:
```csharp
case "targettotile":
                    bridge.TargetToTile(Arg(0), Arg(1), Arg(2), Arg(3)); return InjectionValue.Unit;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. TargetToTile

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

로컬 ClientRequest* 및 기타 callback 조준경은 이 명령으로 처리되지 않습니다.

테스트된 조각 C#:
```csharp
public void TargetToTile(int type, int x, int y, int z) => Invoke(() =>
        {
            if (_world.TargetManager.IsServerTarget)
                _world.TargetManager.Target((ushort)type, (ushort)x, (ushort)y, (short)z);
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `TargetToTile`.

Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false, serial 또는 type로 사용하지 마십시오. 호환 가능한 형식의 메타데이터 Any는 실제 결과 Unit를 변경하지 않습니다.


## 예제

### 답장하다 열린 시야

```vb
# 답장하다 열린 시야
#
# 타일 좌표를 사용하여 이미 활성화된 서버 대상에 즉시 응답합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false로 사용하지 마십시오.
# serial 또는 type. 호환 가능한 형식의 메타데이터 Any는 실제 결과 Unit를 변경하지 않습니다.

SUB Main()
    # 매개변수는 실제 점의 예를 설정합니다. 좌표와 graphic를 원하는 값으로 바꿉니다.
    # 향후 범위 대기열에는 아무것도 추가되지 않습니다.

    IF UO.TargetPresent() THEN
        UO.TargetToTile(0x0CCA, 1445, 1690, 0)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 매개변수는 실제 점의 예를 설정합니다. 좌표와 graphic를 원하는 값으로 바꿉니다.
- 향후 범위 대기열에는 아무것도 추가되지 않습니다.

### 먼저 광경을 기다리세요

```vb
# 먼저 광경을 기다리세요
#
# 타일 좌표를 사용하여 이미 활성화된 서버 대상에 즉시 응답합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false로 사용하지 마십시오.
# serial 또는 type. 호환 가능한 형식의 메타데이터 Any는 실제 결과 Unit를 변경하지 않습니다.

SUB Main()
    # 3000 — 최대 대기 시간(밀리초); 시력이 요청한 작업을 수행해야 합니다.
    # 더 일찍.
    # 이 명령은 시야가 나타난 후에만 호출됩니다. 그런 다음 게임 작업이 종료될 수 있습니다.
    # 서버 장애.

    IF UO.WaitForTarget(3000) THEN
        UO.TargetToTile(0x0CCA, 1445, 1690, 0)
    ELSE
        UO.Print('Target timeout')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 3000 — 최대 대기 시간(밀리초); 시야를 요청한 작업은 이전에 수행되어야 합니다.
- 이 명령은 시야가 나타난 후에만 호출됩니다. 게임 작업은 서버 오류로 끝날 수 있습니다.

### 지연된 응답이 있는지 확인

```vb
# 지연된 응답이 있는지 확인
#
# 타일 좌표를 사용하여 이미 활성화된 서버 대상에 즉시 응답합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false로 사용하지 마십시오.
# serial 또는 type. 호환 가능한 형식의 메타데이터 Any는 실제 결과 Unit를 변경하지 않습니다.

SUB Main()
    # CancelTarget는 이전 범위를 닫고 대기열을 지웁니다.
    # 새로운 범위가 없으면 도전은 기대를 불러일으키지 않습니다. 다른 경우 대기열 출력은 0로 유지됩니다.
    # 스크립트는 변경되지 않았습니다.

    UO.CancelTarget()
    UO.TargetToTile(0x0CCA, 1445, 1690, 0)
    UO.Print('Queued: ' + STR(UO.IsWaitTargetActive()))
END SUB
```

**매개변수 및 실행 설명:**

- CancelTarget는 이전 범위를 닫고 대기열을 지웁니다.
- 새로운 범위가 없으면 도전은 기대를 불러일으키지 않습니다. 다른 스크립트가 변경하지 않는 한 대기열 출력은 0로 유지됩니다.

---

[ru](API-UO-TargetToTile) · [en](API-UO-TargetToTile-en) · [uk](API-UO-TargetToTile-uk) · [de](API-UO-TargetToTile-de) · [fr](API-UO-TargetToTile-fr) · [it](API-UO-TargetToTile-it) · [es](API-UO-TargetToTile-es) · [zh-tw](API-UO-TargetToTile-zh-tw) · [ja](API-UO-TargetToTile-ja) · [ko](API-UO-TargetToTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
