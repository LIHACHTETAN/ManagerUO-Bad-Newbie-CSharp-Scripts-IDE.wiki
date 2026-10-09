# UO.ClientMarkChar

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

클라이언트 라벨 LastTarget 및/또는 LastAttack를 업데이트합니다.

## 정확한 구문

```text
UO.ClientMarkChar(actionIndex:Any, id:Any) -> Unit
```

## 매개변수

- `actionIndex` — Integer: 1 - LastTarget; 2-LastAttack; 3 - 둘 다. 다른 값은 오류를 인쇄합니다.
- `id` — Serial 개체 또는 지원되는 이름 self/backpack/lasttarget/저장된 개체; 숫자 문자열과 0x 문자열은 runtime에서 허용됩니다.

## 반환값

Unit - 반환 값이 없습니다.

## 동작

- ClientMarkChar는 target 서버에 공격을 보내거나 응답하지 않고 저장된 대상을 수정합니다. 후속 명령은 새 레이블을 사용할 수 있습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ClientMarkChar

클라이언트 라벨 LastTarget 및/또는 LastAttack를 업데이트합니다. 이 단계에서는 `ClientMarkChar`가 호출됩니다. ClientMarkChar는 target 서버에 공격을 보내거나 응답하지 않고 저장된 대상을 수정합니다. 후속 명령은 새 레이블을 사용할 수 있습니다.

```csharp
public void ClientMarkChar(InjectionValue actionIndex, InjectionValue id)
            => bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ClientMarkChar`.

#### 2. ClientMarkChar

`ClientMarkChar` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void ClientMarkChar(int actionIndex, int id) => Invoke(() =>
        {
            if (actionIndex is 1 or 3)
            {
                _world.TargetManager.LastTargetInfo.SetEntity((uint)id);
            }
            if (actionIndex is 2 or 3)
            {
                _world.TargetManager.LastAttack = (uint)id;
            }
            if (actionIndex < 1 || actionIndex > 3)
            {
                Error("UO.ClientMarkChar: ActionIndex must be 1 (LastTarget), 2 (LastAttack), or 3 (both)");
            }
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `ClientMarkChar`.

외부 명령의 결과: Unit - 반환 값이 없습니다.


## 예제

### LastTarget 업데이트

```vb
# LastTarget 업데이트
#
# 클라이언트 라벨 LastTarget 및/또는 LastAttack를 업데이트합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 저장된 대상은 나만의 캐릭터가 됩니다.

    # 저장된 대상은 나만의 캐릭터가 됩니다.
    UO.ClientMarkChar(1,'self')
END SUB
```

**매개변수 및 실행 설명:**

- 저장된 대상은 나만의 캐릭터가 됩니다.

### 두 라벨 모두 업데이트

```vb
# 두 라벨 모두 업데이트
#
# 클라이언트 라벨 LastTarget 및/또는 LastAttack를 업데이트합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 후자의 대상은 두 클라이언트 태그 모두에 사용됩니다.

    # 후자의 대상은 두 클라이언트 태그 모두에 사용됩니다.
    VAR target = UO.LastTarget()
    IF UO.Exists(target) THEN
        UO.ClientMarkChar(3,target)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 후자의 대상은 두 클라이언트 태그 모두에 사용됩니다.

### 잘못된 행동

```vb
# 잘못된 행동
#
# 클라이언트 라벨 LastTarget 및/또는 LastAttack를 업데이트합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 0은 작업 세트의 일부가 아니며 오류 메시지가 표시됩니다.

    # 0은 작업 세트의 일부가 아니며 오류 메시지가 표시됩니다.
    UO.ClientMarkChar(0,'self')
END SUB
```

**매개변수 및 실행 설명:**

- 0은 작업 세트의 일부가 아니며 오류 메시지가 표시됩니다.

---

[ru](API-UO-ClientMarkChar) · [en](API-UO-ClientMarkChar-en) · [uk](API-UO-ClientMarkChar-uk) · [de](API-UO-ClientMarkChar-de) · [fr](API-UO-ClientMarkChar-fr) · [it](API-UO-ClientMarkChar-it) · [es](API-UO-ClientMarkChar-es) · [zh-tw](API-UO-ClientMarkChar-zh-tw) · [ja](API-UO-ClientMarkChar-ja) · [ko](API-UO-ClientMarkChar-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
