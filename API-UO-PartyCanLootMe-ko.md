# UO.PartyCanLootMe

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

파티원이 시체에서 아이템을 제거할 수 있는지 여부를 변경합니다.

## 정확한 구문

```text
UO.PartyCanLootMe(Value:Any) -> Unit
```

## 매개변수

- `Value` — 0가 꺼집니다. 0이 아닌 모든 정수가 포함됩니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- PartyCanLoot는 Party.CanLoot를 로컬로 설정하고 RequestPartyLootState(enabled)를 호출합니다. 0이 아닌 Value가 켜지고 0가 꺼집니다. 서버는 여전히 규칙을 확인합니다.
- Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

파티원이 시체에서 아이템을 제거할 수 있는지 여부를 변경합니다.

PartyCanLoot는 Party.CanLoot를 로컬로 설정하고 RequestPartyLootState(enabled)를 호출합니다. 0이 아닌 Value가 켜지고 0가 꺼집니다. 서버는 여전히 규칙을 확인합니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. PartyCanLoot

PartyCanLoot는 Party.CanLoot를 로컬로 설정하고 RequestPartyLootState(enabled)를 호출합니다. 0이 아닌 Value가 켜지고 0가 꺼집니다. 서버는 여전히 규칙을 확인합니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `PartyCanLoot`.

Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 파티원이 시체에서 아이템을 제거할 수 있는지 여부를 변경합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 파티원이 시체에서 아이템을 제거할 수 있는지 여부를 변경합니다.

    # 파티원이 시체에서 아이템을 제거할 수 있는지 여부를 변경합니다.
    UO.PartyCanLootMe(1)
End Sub
```

**매개변수 및 실행 설명:**

- 파티원이 시체에서 아이템을 제거할 수 있는지 여부를 변경합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 파티원이 시체에서 아이템을 제거할 수 있는지 여부를 변경합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # PartyCanLoot는 Party.CanLoot를 로컬로 설정하고 RequestPartyLootState(enabled)를 호출합니다.
    # 0이 아닌 Value가 켜지고 0가 꺼집니다. 서버는 여전히 규칙을 확인합니다.

    # PartyCanLoot는 Party.CanLoot를 로컬로 설정하고 RequestPartyLootState(enabled)를 호출합니다. 0이 아닌 Value가 켜지고 0가 꺼집니다. 서버는 여전히 규칙을 확인합니다.
    UO.PartyCanLootMe(0)
End Sub
```

**매개변수 및 실행 설명:**

- PartyCanLoot는 Party.CanLoot를 로컬로 설정하고 RequestPartyLootState(enabled)를 호출합니다. 0이 아닌 Value가 켜지고 0가 꺼집니다. 서버는 여전히 규칙을 확인합니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 파티원이 시체에서 아이템을 제거할 수 있는지 여부를 변경합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 내장 대기
    # 확인이 없습니다.

    # Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.
    ApplyMode(1)
End Sub

Sub ApplyMode(mode)
    # mode는 별도의 인수로 전달됩니다.
    UO.PartyCanLootMe(mode)
End Sub
```

**매개변수 및 실행 설명:**

- Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

---

[ru](API-UO-PartyCanLootMe) · [en](API-UO-PartyCanLootMe-en) · [uk](API-UO-PartyCanLootMe-uk) · [de](API-UO-PartyCanLootMe-de) · [fr](API-UO-PartyCanLootMe-fr) · [it](API-UO-PartyCanLootMe-it) · [es](API-UO-PartyCanLootMe-es) · [zh-tw](API-UO-PartyCanLootMe-zh-tw) · [ja](API-UO-PartyCanLootMe-ja) · [ko](API-UO-PartyCanLootMe-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
