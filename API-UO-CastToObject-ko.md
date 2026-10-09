# UO.CastToObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

대기 중인 개체 대상을 배치하고 이름이나 번호 ID로 주문을 보냅니다.

## 정확한 구문

```text
UO.CastToObject(SpellName:Any, ObjID:Any) -> Any
```

## 매개변수

- `SpellName` — 공백 대신 underscore를 포함하거나 bridge.Cast에 숫자 ID를 포함하는 주문 이름이 있는 String.
- `ObjID` — Serial 개체 또는 지원되는 이름 self/backpack/lasttarget/저장된 개체; 숫자 문자열과 0x 문자열은 runtime에서 허용됩니다.

## 반환값

Integer/논리 결과 1 - 클라이언트가 Cast 요청을 수락했습니다. 0 - 요청이 거부되었습니다. 주문의 성공 여부는 서버에서 확인되지 않습니다.

## 동작

- 문자열 형식은 CastAtTarget를 거칩니다. 숫자 형식에서는 WaitTargetObject를 넣은 다음 bridge.Cast를 넣습니다. Cast가 실패하면 보류 중인 대상이 취소됩니다. 수락하면 ticksSpell가 업데이트됩니다.
- Bridge는 양수가 아닌 spellId, 연결 없음 및 데드 문자를 거부합니다. 타이머는 캐스트의 끝이 아닌 전송을 표시합니다. 개체에 대한 영향의 결과는 서버에 따라 다릅니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

대기 중인 개체 대상을 배치하고 이름이나 번호 ID로 주문을 보냅니다. 이 단계에서는 `Cast`, `CancelTarget`가 호출됩니다. 문자열 형식은 CastAtTarget를 거칩니다. 숫자 형식에서는 WaitTargetObject를 넣은 다음 bridge.Cast를 넣습니다. Cast가 실패하면 보류 중인 대상이 취소됩니다. 승인되면 ticksSpell가 업데이트됩니다. Bridge는 비양성 spellId, 연결 없음 및 데드 문자를 거부합니다. 타이머는 캐스트의 끝이 아닌 전송을 표시합니다. 개체에 대한 영향의 결과는 서버에 따라 다릅니다.

```csharp
case "casttoobject":
                    if (arguments[0].Kind == InjectionValueKind.String)
                        return CastAtTarget(arguments[0], arguments[1]) != 0 ? InjectionValue.True : InjectionValue.False;

                    WaitTargetObject(Arg(1));
                    int castAccepted = bridge.Cast(Arg(0));
                    if (castAccepted != 0)
                    {
                        ticksSpell = Timer();
                        return InjectionValue.True;
                    }

                    bridge.CancelTarget();
                    return InjectionValue.False;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. CastAtTarget

`CastAtTarget` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `Cast`가 호출됩니다.

```csharp
return CastAtTarget(arguments[0], arguments[1]) != 0 ? InjectionValue.True : InjectionValue.False;

                    WaitTargetObject(Arg(1));
                    int castAccepted = bridge.Cast(Arg(0));
                    if (castAccepted != 0)
                    {
                        ticksSpell = Timer();
                        return InjectionValue.True;
                    }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `CastAtTarget`.

#### 3. CastAtTarget

`CastAtTarget` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `Cast`, `CancelTarget`가 호출됩니다.

```csharp
private int CastAtTarget(InjectionValue spellName, InjectionValue target)
        {
            var spellId = ConvertSpellName((string)spellName);
            if (!spellId.HasValue)
            {
                SystemMessage("Unknown spell name");
                return 0;
            }

            int targetSerial = GetObject(target);
            if (targetSerial <= 0)
            {
                SystemMessage("UO.Cast: invalid target.");
                return 0;
            }

            // The target cursor must be prepared before ClassicUO sends the cast.
            // Fast shards can return the cursor immediately, so queuing it after
            // Cast would intermittently miss the target.
            WaitTargetObject(targetSerial);
            int accepted = bridge.Cast(spellId.Value);
            if (accepted != 0)
                ticksSpell = Timer();
            else
                bridge.CancelTarget();
            return accepted;
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `CastAtTarget`.

#### 4. Timer

`Timer` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int Timer() => (int)Math.Max(0d, Math.Min(int.MaxValue, timeSource.SinceStart.TotalMilliseconds / 100d));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Timer`.

#### 5. WaitTargetObject

`WaitTargetObject` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void WaitTargetObject(string id) => WaitTargetObject(GetObject(id));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `WaitTargetObject`.

#### 6. WaitTargetObject

`WaitTargetObject` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `WaitTargetObject`가 호출됩니다.

```csharp
public void WaitTargetObject(int id)
        {
            bridge.WaitTargetObject(id);
            ticksTarget = Timer();
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `WaitTargetObject`.

#### 7. WaitTargetObject

`WaitTargetObject` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void WaitTargetObject(string id1, string id2) => WaitTargetObject(GetObject(id1), GetObject(id2));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `WaitTargetObject`.

#### 8. WaitTargetObject

`WaitTargetObject` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `WaitTargetObject`가 호출됩니다.

```csharp
public void WaitTargetObject(int id1, int id2)
        {
            bridge.WaitTargetObject(id1, id2);
            ticksTarget = Timer();
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `WaitTargetObject`.

#### 9. Cast

`Cast` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int Cast(int spellId)
        {
            if (spellId <= 0 || IsOnline() == 0 || Dead() != 0)
                return 0;
            Invoke(() => GameActions.CastSpell(ToClassicUOCastIndex(spellId)));
            return 1;
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `Cast`.

#### 10. CancelTarget

`CancelTarget` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `ClearPendingTargets`가 호출됩니다.

```csharp
public void CancelTarget() => Invoke(() =>
        {
            _manager.ClearPendingTargets();
            _world.TargetManager.CancelTarget();
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `CancelTarget`.

#### 11. WaitTargetObject

`WaitTargetObject` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `QueueTarget`가 호출됩니다.

```csharp
public void WaitTargetObject(int id) => _manager.QueueTarget((uint)id, _cancellationToken);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `WaitTargetObject`.

#### 12. WaitTargetObject

`WaitTargetObject` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `QueueTarget`가 호출됩니다.

```csharp
public void WaitTargetObject(int id1, int id2)
        {
            _manager.QueueTarget((uint)id1, _cancellationToken);
            _manager.QueueTarget((uint)id2, _cancellationToken);
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `WaitTargetObject`.

외부 명령의 결과: Integer/논리 결과 1 - 클라이언트가 Cast 요청을 수락했습니다. 0 - 요청이 거부되었습니다. 주문의 성공 여부는 서버에서 확인되지 않습니다.


## 예제

### 자신을 대접하세요

```vb
# 자신을 대접하세요
#
# 대기 중인 개체 대상을 배치하고 이름이나 번호 ID로 주문을 보냅니다.
#
# Integer/논리 결과 1 - 클라이언트가 Cast 요청을 수락했습니다. 0 - 요청이 거부되었습니다. 주문의 성공 여부는 서버에서 확인되지 않습니다.

SUB Main()
    # Heal는 self를 다음 서버 커서의 대상으로 만듭니다.

    # Heal는 self를 다음 서버 커서의 대상으로 만듭니다.
    VAR accepted = UO.CastToObject('Heal', 'self')
    UO.Print(STR(accepted))
END SUB
```

**매개변수 및 실행 설명:**

- Heal는 self를 다음 서버 커서의 대상으로 만듭니다.

### 숫자 ID

```vb
# 숫자 ID
#
# 대기 중인 개체 대상을 배치하고 이름이나 번호 ID로 주문을 보냅니다.
#
# Integer/논리 결과 1 - 클라이언트가 Cast 요청을 수락했습니다. 0 - 요청이 거부되었습니다. 주문의 성공 여부는 서버에서 확인되지 않습니다.

SUB Main()
    # 숫자 형식은 ID 4를 클라이언트에 전달합니다. 1는 요청을 보내는 것을 의미합니다.

    # 숫자 형식은 ID 4를 클라이언트에 전달합니다. 1는 요청을 보내는 것을 의미합니다.
    VAR accepted = UO.CastToObject(4, UO.Self())
    UO.Print(STR(accepted))
END SUB
```

**매개변수 및 실행 설명:**

- 숫자 형식은 ID 4를 클라이언트에 전달합니다. 1는 요청을 보내는 것을 의미합니다.

### 선택한 개체 확인

```vb
# 선택한 개체 확인
#
# 대기 중인 개체 대상을 배치하고 이름이나 번호 ID로 주문을 보냅니다.
#
# Integer/논리 결과 1 - 클라이언트가 Cast 요청을 수락했습니다. 0 - 요청이 거부되었습니다. 주문의 성공 여부는 서버에서 확인되지 않습니다.

SUB Main()
    # 로컬 존재 확인은 누락된 lasttarget 사용을 방지하는 데 도움이 됩니다.

    # 로컬 존재 확인은 누락된 lasttarget 사용을 방지하는 데 도움이 됩니다.
    VAR target = UO.LastTarget()
    IF UO.Exists(target) THEN
        VAR accepted = UO.CastToObject('Greater Heal', target)
        UO.Print(STR(accepted))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 로컬 존재 확인은 누락된 lasttarget 사용을 방지하는 데 도움이 됩니다.

## Spells / Заклинания

[Spells / Заклинания](Spell-Catalog)

---

[ru](API-UO-CastToObject) · [en](API-UO-CastToObject-en) · [uk](API-UO-CastToObject-uk) · [de](API-UO-CastToObject-de) · [fr](API-UO-CastToObject-fr) · [it](API-UO-CastToObject-it) · [es](API-UO-CastToObject-es) · [zh-tw](API-UO-CastToObject-zh-tw) · [ja](API-UO-CastToObject-ja) · [ko](API-UO-CastToObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
