# UO.ClientRequestObjectTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

항목이나 문자를 수동으로 선택하기 위한 로컬 십자선을 엽니다.

## 정확한 구문

```text
UO.ClientRequestObjectTarget() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false, serial 또는 type로 사용하지 마십시오. 호환 가능한 형식의 메타데이터 Any는 실제 결과 Unit를 변경하지 않습니다.

## 동작

- 이 runtime의 이전 결과가 재설정됩니다. 클릭을 기다리지 않고 명령이 즉시 반환됩니다.
- 결과는 WaitForClientTargetResponse 또는 ClientTargetResponsePresent 이후에 ClientTargetResponse를 통해 읽혀집니다.
- 실행 중인 프로시저를 중지하면 가장 가까운 프레임에서 해당 프로시저에 속한 범위가 제거됩니다. 다른 요청이 이미 커서를 대체한 경우 이를 취소해도 영향을 받지 않습니다.
- 두 개의 독립적인 수동 선택에 대해 하나의 클라이언트 인터페이스 십자선을 동시에 사용할 수 없습니다. 이전 요청이 처리될 때까지 새 요청을 시작하지 마세요.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

항목이나 문자를 수동으로 선택하기 위한 로컬 십자선을 엽니다. 이 단계에서는 `RequestClientTarget`가 호출됩니다. 이 runtime의 이전 결과가 재설정됩니다. 클릭을 기다리지 않고 명령이 즉시 반환됩니다. 결과는 WaitForClientTargetResponse 또는 ClientTargetResponsePresent 이후에 ClientTargetResponse를 통해 읽혀집니다. 실행 중인 프로시저를 중지하면 가장 가까운 프레임에서 해당 프로시저에 속한 범위가 제거됩니다. 다른 요청이 이미 커서를 대체한 경우 이를 취소해도 영향을 받지 않습니다. 두 개의 독립적인 수동 선택에 대해 하나의 클라이언트 인터페이스 십자선을 동시에 사용할 수 없습니다. 이전 요청이 처리될 때까지 새 요청을 시작하지 마세요.

```csharp
case "clientrequestobjecttarget": bridge.RequestClientTarget(false); return InjectionValue.Unit;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. RequestClientTarget

`RequestClientTarget` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `ReleaseObjectSelection`가 호출됩니다.

```csharp
public void RequestClientTarget(bool tileTarget)
        {
            int request = Interlocked.Increment(ref _clientTargetRequest);
            _clientTargetResponsePresent = false;
            _clientTargetResponse = Array.Empty<int>();
            Invoke(() =>
            {
                _clientTargetCancellation.Unregister();
                Action<GameObject> callback = target =>
                {
                    if (request != Volatile.Read(ref _clientTargetRequest))
                        return;
                    _clientTargetCancellation.Unregister();
                    if (target == null || (!tileTarget && !(target is Entity)))
                        _clientTargetResponse = Array.Empty<int>();
                    else
                    {
                        int serial = target is Entity entity ? (int)entity.Serial : 0;
                        _clientTargetResponse = new[] { serial, (int)target.Graphic, target.X, target.Y, target.Z };
                    }
                    _clientTargetResponsePresent = true;
                };
                _world.TargetManager.SetTargeting(callback, 0, TargetType.Neutral);
                // Cancellation may run on a worker thread. Queue ownership-checked
                // cleanup without waiting for the game thread or clearing a newer cursor.
                _clientTargetCancellation = _cancellationToken.Register(
                    () => _manager.ReleaseObjectSelection(callback));
            });
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `RequestClientTarget`.

외부 명령의 결과: Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false, serial 또는 type로 사용하지 마십시오. 호환 가능한 형식의 메타데이터 Any는 실제 결과 Unit를 변경하지 않습니다.


## 예제

### 아이템이나 캐릭터를 선택하세요

```vb
# 아이템이나 캐릭터를 선택하세요
#
# 항목이나 문자를 수동으로 선택하기 위한 로컬 십자선을 엽니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false, serial 또는 type로 사용하지 마십시오. 호환 가능한 형식의 메타데이터
# Any는 실제 결과 Unit를 변경하지 않습니다.

SUB Main()
    # 5000 — 클릭 대기 시간 초과(밀리초). 새 쿼리는 이전 결과를 재설정합니다.
    # 5개 필드의 배열은 선택한 개체를 나타냅니다. result[0] - type가 아닌 serial입니다.

    # 5000 — 클릭 대기 시간 초과(밀리초). 새 쿼리는 이전 결과를 재설정합니다.
    UO.ClientRequestObjectTarget()
    IF UO.WaitForClientTargetResponse(5000) THEN
        VAR result = UO.ClientTargetResponse()
        IF GetArrayLength(result) = 5 THEN
            UO.Print('Serial: ' + UO.Int2Hex(result[0]))
        ELSE
            UO.Print('Selection cancelled')
        END IF
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 5000 — 클릭 대기 시간 초과(밀리초). 새 쿼리는 이전 결과를 재설정합니다.
- 5개 필드의 배열은 선택한 개체를 나타냅니다. result[0] - type가 아닌 serial입니다.

### 선택한 타일의 좌표 읽기

```vb
# 선택한 타일의 좌표 읽기
#
# 항목이나 문자를 수동으로 선택하기 위한 로컬 십자선을 엽니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false, serial 또는 type로 사용하지 마십시오. 호환 가능한 형식의 메타데이터
# Any는 실제 결과 Unit를 변경하지 않습니다.

SUB Main()
    # result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. 월드 타일 serial result[0]는 0와 같습니다.
    # 유형, 좌표 및 serial는 별도의 필드입니다. 이 배열에는 정적 레이어 인덱스가 없습니다.

    # result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. 월드 타일 serial result[0]는 0와 같습니다.
    UO.ClientRequestTileTarget()
    IF UO.WaitForClientTargetResponse(5000) THEN
        VAR result = UO.ClientTargetResponse()
        IF GetArrayLength(result) = 5 THEN
            UO.Print('Type: ' + UO.Int2Hex(result[1]))
            UO.Print(STR(result[2]) + ',' + STR(result[3]) + ',' + STR(result[4]))
        END IF
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. 월드 타일 serial result[0]는 0와 같습니다.
- 유형, 좌표 및 serial는 별도의 필드입니다. 이 배열에는 정적 레이어 인덱스가 없습니다.

### 취소는 응답이지만 객체는 아닙니다.

```vb
# 취소는 응답이지만 객체는 아닙니다.
#
# 항목이나 문자를 수동으로 선택하기 위한 로컬 십자선을 엽니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false, serial 또는 type로 사용하지 마십시오. 호환 가능한 형식의 메타데이터
# Any는 실제 결과 Unit를 변경하지 않습니다.

SUB Main()
    # CancelTarget는 로컬 선택을 취소합니다. callback는 빈 결과를 반환합니다.
    # ClientTargetResponsePresent는 1를 제공하지만 배열의 길이는 0입니다. 길이를 확인하지 않고 result[0]에 액세스하지 마십시오.

    # CancelTarget는 로컬 선택을 취소합니다. callback는 빈 결과를 반환합니다.
    UO.ClientRequestObjectTarget()
    UO.CancelTarget()
    IF UO.ClientTargetResponsePresent() THEN
        VAR result = UO.ClientTargetResponse()
        UO.Print('Fields: ' + STR(GetArrayLength(result)))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- CancelTarget는 로컬 선택을 취소합니다. callback는 빈 결과를 반환합니다.
- ClientTargetResponsePresent는 1를 제공하지만 배열의 길이는 0입니다. 길이를 확인하지 않고 result[0]에 액세스하지 마십시오.

---

[ru](API-UO-ClientRequestObjectTarget) · [en](API-UO-ClientRequestObjectTarget-en) · [uk](API-UO-ClientRequestObjectTarget-uk) · [de](API-UO-ClientRequestObjectTarget-de) · [fr](API-UO-ClientRequestObjectTarget-fr) · [it](API-UO-ClientRequestObjectTarget-it) · [es](API-UO-ClientRequestObjectTarget-es) · [zh-tw](API-UO-ClientRequestObjectTarget-zh-tw) · [ja](API-UO-ClientRequestObjectTarget-ja) · [ko](API-UO-ClientRequestObjectTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
