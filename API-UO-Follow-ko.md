# UO.Follow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

로드된 캐릭터/NPC의 배경 추적 또는 X, Y, Z 지점으로의 이동을 활성화합니다. 운전 중 클라이언트는 전송된 정지 조건을 확인합니다. 호출 직후 스크립트가 계속 실행됩니다.

## 정확한 구문

```text
UO.Follow() -> Integer
UO.Follow(target:Any) -> Integer
UO.Follow(target:Any, distance:Any) -> Integer
UO.Follow(target:Any, distance:Any, running:Any) -> Integer
UO.Follow(target:Any, distance:Any, running:Any, stopConditions:Any) -> Integer
UO.Follow(x:Any, y:Any, z:Any, distance:Any, running:Any) -> Integer
UO.Follow(x:Any, y:Any, z:Any, distance:Any, running:Any, stopConditions:Any) -> Integer
```

## 매개변수

- `target` — Serial 문자/NPC: Integer, hex/십진수 문자열, lasttarget 또는 이전에 AddObject를 통해 저장된 이름입니다. 이는 graphic/type도 아니고 좌표도 아닙니다. 자신이나 사물을 따라갈 수 없습니다. 0는 팔로우를 중지합니다. 인수가 없으면 Follow()도 이를 중지합니다. 광경은 나타나지 않습니다.
- `distance` — 셀 내 X/Y에 대한 공차: 최대 |dx| 및 |dy|. 문자 Integer 1..18의 경우 기본값은 1입니다. Z와 16의 차이는 허용됩니다. Integer 0..18 포인트의 경우 인수가 필요합니다. 0에는 정확한 X/Y가 필요하고 2는 ​​두 셀 내에서 중지할 수 있습니다. Z는 정확히 일치해야 합니다. 잘못된 값은 이전 동작을 대체하지 않습니다.
- `running` — Boolean 호환 값: true/1 - 달리기, false/0 - 걷기; 기본 true. 서버 속도 제한, 체력, 마비 및 장애물이 남아 있습니다. 플래그는 서버 단계의 속도를 높이지 않습니다.
- `stopConditions` — 중지 조건의 선택적 배열: 문자에 대한 네 번째 인수, 좌표에 대한 여섯 번째 인수입니다. 각 요소는 정확히 세 개의 값 [field, comparison, threshold]의 배열입니다. field 및 comparison - 라인, threshold - Integer/Decimal; true/false(1/0)는 플래그에 적합합니다. ANY 조건의 트리거링은 Follow(OR)에 의해 종료됩니다. 빈 배열은 조건을 추가하지 않습니다. 요소 수는 고정된 3/5/10 항목에 의해 제한되지 않지만 메모리에 의해 제한됩니다. 큰 목록은 덩어리로 검사됩니다. 허용되는 필드와 단위는 다음과 같습니다. 알 수 없는 필드, 연산자 또는 잘못된 배열 형식으로 인해 이전 Follow를 교체하기 전에 오류가 발생합니다.
- `x` — 5/6 인수가 있는 형식만 해당: 현재 지도, 0..65535 및 로드된 지도 경계 내부의 정수 세계 좌표입니다. 이는 창 좌표/gump 및 serial가 아닙니다. 다른 카드로의 이체는 불가능합니다.
- `y` — 5/6 인수가 있는 형식만 해당: 현재 지도, 0..65535 및 로드된 지도 경계 내부의 정수 세계 좌표입니다. 이는 창 좌표/gump 및 serial가 아닙니다. 다른 카드로의 이체는 불가능합니다.
- `z` — 5/6 인수가 있는 형식만 해당: 정수 세계 높이 -128..127. 이 높이는 완성을 위해 필요하므로 원하는 바닥의 사용 가능한 표면의 Z를 지정하십시오. 별도의 값 "모든 Z" 또는 자동 높이 선택이 없습니다.

## 반환값

Integer 1 (true) — 클라이언트가 다음 모드를 승인했거나 중지 요청이 완료되었습니다. Integer 0 (false) - 로드된 적절한 캐릭터가 없거나, 플레이어를 사용할 수 없거나 죽었거나, 대상이 시야에서 벗어났거나, 거리가 정확하지 않거나, 클라이언트가 팀을 지원하지 않습니다. 이것은 도착 결과도 아니고 serial도 아니고 걸음 수도 아닙니다. IF result = 1 및 IF result = true가 허용됩니다. 유형 오류/알 수 없는 개체 이름으로 인해 스크립트 오류가 발생할 수 있습니다. 좌표의 경우 0는 잘못된 X/Y/Z 또는 공차를 의미하기도 합니다. 1는 ​​백그라운드 작업만 수락함을 의미합니다. 도착 여부와 향후 입주 여부는 아직 확인되지 않았습니다.

## 동작

- 클라이언트당 정확히 하나의 Follow 모드(문자 또는 좌표). 호출이 성공하면 대상과 매개변수가 다시 대체됩니다. 실패한 도전은 이전 목표를 취소하지 않습니다. 캐릭터를 팔로우하려면 해당 캐릭터가 이미 ClientViewRange 내의 로드된 목록 Mobiles에 있어야 합니다. 좌표 지점이 뷰보다 더 멀 수도 있습니다.
- 캐릭터 근처의 distance에 도달하면 걷기가 중지되지만 모드는 활성화된 상태로 유지되며 대상이 멀어지면 이동을 다시 시작합니다. 좌표점 근처에서 공차 X/Y와 정확한 공차 Z가 충족되면 작업이 완전히 완료됩니다. 이 명령은 시작 시 경로의 보장된 연결 가능성을 보고하지 않습니다.
- Follow(), Follow(0), MoverStop(), 수동 마우스/화살표 이동, 새 스크립트 경로 또는 표준 클라이언트 팔로우는 이 모드를 중지합니다. TerminateAll/Terminate("all")도 그를 막습니다. 아직 실행 중인 소유자 스크립트를 취소하면 Follow가 중지됩니다.
- 두 모드 모두 맵이나 캐릭터가 변경되거나, 플레이어가 죽거나, 연결이 끊어지면 종료됩니다. 대상이 메모리/뷰에서 사라지면 캐릭터 추적이 추가로 중지됩니다. 나중에 대상이 나타나더라도 자동으로 모드가 실행되지 않습니다. 새로운 Follow가 필요합니다.
- IDE를 닫아도 모드가 중지되지 않습니다. 실행 중인 스크립트가 정상적으로 완료되면 Follow가 활성화됩니다. 스크립트 일시 중지 자체는 해당 클라이언트 모드에 대한 일시 중지가 아닙니다. 일시 정지하기 전에 움직임을 정지해야 할 경우 Follow(0)를 사용하십시오.
- Pathfinder는 게임 스레드에서 경로를 나누어 탐색하며 진행 중인 탐색을 다시 시작하지 않습니다. 일반 mobile 경로 갱신 간격은 최소 500밀리초입니다. 거부되거나 접근하지 못한 채 경로가 끝나면 처음 세 번은 각각 1000밀리초, 이후 2000, 4000, 최대 5000밀리초를 기다립니다. 플레이어 또는 목표의 X/Y/Z가 변하면 실패 횟수가 초기화되며 목표 이동은 대기를 500밀리초까지 줄일 수 있습니다. 유효한 mobile 목표의 총 재시도 횟수에는 제한이 없으므로 이동 없이 활성 상태가 계속될 수 있습니다. elapsed를 사용하거나 명시적으로 중지하세요. 좌표 작업은 최종 경로 실패 시 끝납니다.
- Follow는 사라진 대상에 대한 검색을 시작하지 않으며 자체적으로 순간이동하거나 문을 열지 않습니다. 서버에 이미 전송된 단계는 중지 명령 후에 종료될 수 있습니다. Basic IDE가 없는 Classic 옵션에서는 스크립트 명령을 사용할 수 없습니다.
- 거리/시간 필드: distance — 대상까지의 현재 거리(셀 max(abs(dx),abs(dy))); height는 월드 단위의 절대 차이 Z입니다. elapsed - 이 Follow를 채택한 후 밀리초입니다. distance > 12는 12 셀보다 더 멀리 이동하면 중지됩니다. elapsed >= 30000 - 30 초 후에. 반복적으로 성공한 Follow는 다시 계산을 시작합니다.
- 캐릭터 상태: self.hp / self.mana / self.stam - 현재 값; self.hppercent / self.manapercent / self.stampercent - 해당 최대값에서 0..100의 백분율입니다. 알 수 없는 최대값(<=0)은 알 수 없는 값을 의미합니다. 이 특성에 대한 조건은 작동하지 않으며 가상의 0를 수신하지 않습니다.
- 캐릭터의 논리 필드: self.poisoned(중독), self.paralyzed(마비), self.hidden(숨김). 값 1/0. 예를 들어 self.paralyzed = true는 마비되면 따라가기를 멈춥니다.
- 대상 필드: target.dead - 데드 mobile, target.hidden - 숨김, target.visible - 클라이언트에 표시(CheckLOS 아님), target.hp / target.hppercent - 로드된 HP/interest. HP max를 알 수 없는 경우 HP 조건이 실행되지 않습니다. 서버는 다른 사람 캐릭터의 상대적 척도 HP를 보낼 수 있으므로 hppercent가 그녀에게 더 편리합니다.
- 추가 대상 필드: target.notoriety - 상태 0..7 (0 알 수 없음, 1 Innocent, 2 Ally, 3 Gray, 4 Criminal, 5 Enemy, 6 Murderer, 7 Invulnerable); target.body — 신체의 숫자 graphic입니다. 이것은 type 의류가 아닙니다. 예를 들어 target.notoriety <> 2는 Ally 상태가 손실되면 지원을 중단합니다.
- 연산자: "=", "<>", "<", "<=", ">", ">=". 평등은 정확합니다. 관심을 끌기 위해서는 일반적으로 <= 또는 >=의 임계값이 필요합니다. 필드는 대소문자를 구분하지 않습니다. 조건은 데이터이며 BASIC 라인으로 실행할 수 없습니다. field의 임의 명령이나 함수 이름은 호출되지 않습니다.
- 호출 시 숫자 임계값을 포함하여 조건의 복사본이 캡처됩니다. 소스 배열/변수를 변경해도 모드는 업데이트되지 않습니다. 새 어레이로 Follow를 반복하십시오. 취소된 모드는 조건이 더 이상 충족되지 않으면 자체적으로 재개되지 않습니다.
- 이동하는 동안과 캐릭터가 이미 대상 근처에 서 있을 때 조건을 확인합니다. 최대 64 요소의 일반 목록은 하나의 게임 프레임에서 확인되며 다음 확인은 250 ms 이후보다 빠르지 않습니다. 더 큰 목록에는 프레임당 64 요소가 포함되고 250 ms의 일시 중지가 포함됩니다. elapsed 필드는 확인/프레임 기간 동안 임계값보다 늦게 중지될 수 있습니다. 이는 정확한 타이머가 아닙니다.
- 전체 목록의 첫 번째 확인이 완료될 때까지 새로운 경로가 시작되지 않습니다. 조건이 이미 충족된 경우 Follow는 수락된 요청에 대해 1를 반환한 다음 첫 번째 단계 없이 업데이트를 중지합니다. 이전 이동의 단계 패킷이 이미 전송되었을 수 있습니다.
- 새로운 조건은 필수 중지 이유를 비활성화하지 않습니다: 대상/플레이어/카드/연결 손실, 플레이어 사망, 소유자 취소, Terminate all 및 수동/기타 이동. 스크립트 코드는 게임 스레드에서 실행되지 않습니다. 나열된 로컬 값만 확인됩니다.
- 좌표 형식: Follow(x,y,z,distance,running) 및 Follow(x,y,z,distance,running,stopConditions). 처음 5개의 인수가 필요합니다. Follow(x,y,z)는 축약 좌표 표기법이 아닙니다. 세 인수는 여전히 target,distance,running를 의미합니다.
- 좌표 모드에서 조건의 distance는 X/Y를 따라 점까지 남은 거리를 의미하고, height는 Z와의 절대 차이입니다. elapsed 및 모든 self.*는 평소와 같이 작동합니다. target.* 필드가 유효하지 않습니다. 포인트에 HP, 본체 또는 상태가 없습니다. 이를 전달하려고 하면 이전 모드가 대체될 때까지 스크립트 오류가 발생합니다.
- 조건은 첫 번째 경로 이전, 계산 중, 캐릭터가 이동하는 동안 확인됩니다. 조건을 트리거하면 작업이 제거되고 해당 작업에 속한 경로가 취소됩니다. 큰 목록의 빈도와 처리는 문자를 따르는 것과 동일합니다. 이미 서버로 전송된 단계가 완료될 수 있습니다.
- 좌표 작업은 해당 지점에 도달하거나 검색 및 이동이 해당 지점에 도달하지 못한 채 실패/종료되면 종료됩니다. 도달할 수 없는 지점에 대한 무한 재시도는 트리거되지 않습니다. 장애물이 있는 경우 Pathfinder의 일반적인 내부 재계산이 유지됩니다. 완료되면 해당 위치를 떠나도 작업이 재개되지 않습니다.
- Pathfinder가 이미 마지막 단계를 보내고 경로를 완료했지만 이러한 단계가 여전히 실행 중이거나 확인을 기다리는 경우 작업은 계속해서 조건을 확인합니다. 전송된 단계의 대기열 자체는 지워지지 않습니다. 이는 일반적인 서버 이동 및 확인 메커니즘을 통해 처리되어야 합니다.
- 목록은 List.Add를 통해 DO...LOOP 또는 FOR로 조합된 다음 적절한 형식의 마지막 인수로 checks.ToArray()에 한 번 전달될 수 있습니다. 반복할 때마다 Follow를 다시 호출할 필요가 없습니다. 이렇게 하면 모드가 대체되고 elapsed가 재설정됩니다. 행 수는 소수에 제한되지 않지만 지원되는 field 세트는 위에 나열된 필드로 제한됩니다.
- 자체 계산 및 AND/OR 조합의 경우 일반적인 BASIC 루프인 LOOP UNTIL(조건1) OrElse(조건2)을 사용하고 동시 실행의 경우 AndAlso 및 괄호를 사용합니다. LOOP는 루프만 종료하므로 명시적으로 UO.Follow(0)를 호출한 후에는 가급적이면 Finally에서 호출합니다. 이 루프와 해당 검사는 스크립트가 실행되는 동안 존재합니다. stopConditions 배열은 스크립트가 정상적으로 완료된 후에도 클라이언트 자체에서 확인됩니다.
- 플레이어의 X/Y/Z가 2000밀리초 동안 변하지 않으면 mobile Follow는 움직이지 않는 목표로 새 경로를 요청할 수 있습니다. 다음 시도 시각이 되었고 탐색 중이 아니며 Player.Steps와 Walker 대기열이 처리되고 다음 걸음 간격이 허용될 때만 확인합니다. 느린 이동과 미확인 걸음을 존중하며 전송한 걸음을 지우지 않습니다. 좌표 Follow는 이 무제한 외부 재시도를 시작하지 않고 제한된 Pathfinder가 복구합니다.
- 공유 Pathfinder는 활성 요청의 이동 걸음이 거부된 경우에만 방향이 있는 X/Y/Z 간선 제외를 최대 8개, 2000밀리초 동안 저장합니다. 회전, 알 수 없는 sequence, 재동기화, 이전 또는 다른 요청은 이 정보를 만들지 않습니다. 새 외부 요청이나 맵/플레이어 문맥 무효화가 정보를 지웁니다. 불러온 지형에서 우회를 찾지만 서버의 모든 장애물을 아는 것은 아닙니다. 플레이어 X/Y/Z 진행이 없으면 내부 재계산은 최대 8번이며 간격은 최소 40밀리초입니다. 완전한 경로가 없거나 한도를 소진하면 경로가 끝나고 전송한 걸음 처리 후 좌표 작업도 끝납니다. mobile Follow는 대기 후 재시도할 수 있습니다.
- 컨트롤러는 AutoWalking뿐 아니라 자신이 소유한 이동 요청 번호를 비교하며 자연스러운 경로 종료를 다른 명령으로 보지 않습니다. StopOwnedPath는 저장한 번호를 StopAutoWalkIfRequestGeneration에 전달합니다. 새 외부 요청은 이전 Follow를 끝내지만 이전 요청의 중지가 새 다른 경로를 취소하지 않습니다.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. InjectionApiUO

생성자는 문자/정지에 대한 0..4 인수, 포인트에 대한 5/6 등 7가지 형태의 UO.Follow를 등록합니다. 4/6 형식에서 일련의 조건을 확인합니다.

IApiFollowBridge / IApiConditionalFollowBridge / IApiCoordinateFollowBridge를 통해 클라이언트에 요청을 전송하고 Integer 1 / 0를 반환합니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `InjectionApiUO`.

#### 2. Follow

게임 스레드에서 Basic의 가용성을 확인하고 컨트롤러를 시작합니다.

새 목표를 수락한 후 이전 기본 팔로우를 비활성화합니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Follow`.

#### 3. Start

대상과 거리를 확인하고 카드, 플레이어, 소유자를 기억합니다.

성공적인 검증 후에만 이전 모드를 대체합니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `Start`.

#### 4. Update

Pathfinder는 게임 스레드에서 경로를 나누어 탐색하며 진행 중인 탐색을 다시 시작하지 않습니다. 일반 mobile 경로 갱신 간격은 최소 500밀리초입니다. 거부되거나 접근하지 못한 채 경로가 끝나면 처음 세 번은 각각 1000밀리초, 이후 2000, 4000, 최대 5000밀리초를 기다립니다. 플레이어 또는 목표의 X/Y/Z가 변하면 실패 횟수가 초기화되며 목표 이동은 대기를 500밀리초까지 줄일 수 있습니다. 유효한 mobile 목표의 총 재시도 횟수에는 제한이 없으므로 이동 없이 활성 상태가 계속될 수 있습니다. elapsed를 사용하거나 명시적으로 중지하세요. 좌표 작업은 최종 경로 실패 시 끝납니다.

플레이어의 X/Y/Z가 2000밀리초 동안 변하지 않으면 mobile Follow는 움직이지 않는 목표로 새 경로를 요청할 수 있습니다. 다음 시도 시각이 되었고 탐색 중이 아니며 Player.Steps와 Walker 대기열이 처리되고 다음 걸음 간격이 허용될 때만 확인합니다. 느린 이동과 미확인 걸음을 존중하며 전송한 걸음을 지우지 않습니다. 좌표 Follow는 이 무제한 외부 재시도를 시작하지 않고 제한된 Pathfinder가 복구합니다.

목표 근처에서는 경로를 멈추고 모드를 유지하면서 다음 이동을 기다립니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `Update`.

#### 5. Stop

StopOwnedPath를 소환하고 대상/소유자를 정화합니다.

컨트롤러는 AutoWalking뿐 아니라 자신이 소유한 이동 요청 번호를 비교하며 자연스러운 경로 종료를 다른 명령으로 보지 않습니다. StopOwnedPath는 저장한 번호를 StopAutoWalkIfRequestGeneration에 전달합니다. 새 외부 요청은 이전 Follow를 끝내지만 이전 요청의 중지가 새 다른 경로를 취소하지 않습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `Stop`.

#### 6. Parse

스크립트 스레드에서는 문자열 배열, 필드 이름, 연산자 및 숫자 임계값을 확인합니다.

변경할 수 없는 조건을 만듭니다. 오류는 이전 모드를 대체하지 않습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/FollowStopCondition.cs`; функция `Parse`.

#### 7. CheckStopConditions

이동을 계획하기 전에 프레임당 64 조건만 확인합니다. 완전한 통과 후 250 ms를 기다립니다.

첫 번째 경기에서는 Stop가 호출됩니다. 큰 목록은 한 프레임에서 완전히 처리되지 않습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `CheckStopConditions`.

#### 8. StartAt

좌표, 허용오차, 플레이어 상태 및 조건 호환성을 확인합니다. 현재 지도에 지점을 저장합니다.

작업 수락 신호를 반환합니다. 아직은 그 시점에 도달하지 않았습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `StartAt`.

#### 9. Update

계획하기 전과 활동적인 여행 중에 상태를 확인합니다. Pathfinder 정확한 Z 및 공차 X/Y를 전송합니다.

경로에 도달하거나, 중지되거나, 실패하면 작업이 지워집니다. 트랙 번호는 새로운 무브먼트를 보호합니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `Update`.

#### 10. DelayRetry

_failedPlans를 최대 32까지 증가시키며 이는 횟수 제한이 아닌 카운터 범위입니다. 처음 세 번은 1000밀리초, 이후 2000, 4000, 5000밀리초입니다. _nextPlan = now + delay를 저장하며 직접 탐색하거나 걸음을 보내지 않습니다.

```csharp
_nextPlan = now + delay;
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `DelayRetry`.

#### 11. NotifyWalkDenied

대기열을 비우기 전에 저장한 StepInfo를 받습니다. 현재 요청이며 플레이어/맵이 같은 거부된 이동 걸음만 방향 있는 XYZ 간선을 최대 8개 목록에 2000밀리초 동안 저장합니다. AutoWalking이면 _replanRequested를 설정하며 탐색과 걸음 전송은 나중에 수행합니다.

```csharp
if (AutoWalking)
    _replanRequested = true;
```

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `NotifyWalkDenied`.

#### 12. RebuildPathFromCurrentPosition

플레이어가 없거나 X/Y/Z 진행 없이 8번 시도하면 거부합니다. 목표/규칙을 유지하고 탐색과 시작점을 갱신하며 카운터를 증가시키고 다음 재계산을 최소 40밀리초 늦춥니다. true는 분할 탐색 수락이지 완성 경로가 아니며 false는 재구성 거부 또는 동기 탐색 실패입니다.

true는 분할 탐색 수락이지 완성 경로가 아니며 false는 재구성 거부 또는 동기 탐색 실패입니다.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `RebuildPathFromCurrentPosition`.

각 Follow에 대해 새 스레드나 대기 루프가 생성되지 않습니다. 컨트롤러는 열린 IDE 창에 관계없이 스크립트 관리자와 함께 업데이트됩니다.


## 예제

### 마지막 목표 이후에 실행

```vb
SUB Main()
    # 먼저 일반 게임 대상으로 캐릭터/NPC를 선택합니다.
    VAR leader = UO.GetSerial("lasttarget")
    # target만: distance=1, running=true.
    VAR accepted = UO.Follow(leader)
    IF accepted = true THEN
        UO.Print("Following is enabled; script continues")
    ELSE
        UO.Print("Select a loaded nearby character")
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- leader - 마지막 대상의 serial입니다. 장치는 도착이 아닌 정권 수락을 확인합니다. END SUB 이후에는 대상이 중지/손실될 때까지 모드가 계속 작동합니다.

### 세 칸 정도 걷다가 멈춰라

```vb
SUB Main()
    VAR leader = UO.GetSerial("lasttarget")
    # target=leader, distance=3 셀, running=false.
    IF UO.Follow(leader, 3, false) = 1 THEN
        # 스크립트는 다른 작업을 자유롭게 수행할 수 있습니다. 여기서는 10초를 기다립니다.
        WAIT(10000)
        UO.Follow(0)
        UO.Print("Following stopped")
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- WAIT는 밀리초 단위로 측정됩니다. Follow(0)는 일반 추적 모드를 끕니다. 이후의 대상 이동으로 인해 더 이상 이동이 발생하지 않습니다.

### 이동 시간을 제한하고 끄도록 보장

```vb
SUB Main()
    # leader라는 이름은 이전에 AddObject를 통해 저장되었습니다.
    VAR leader = UO.GetSerial("leader")
    IF UO.Follow(leader, 2, true) = 0 THEN
        UO.Print("Cannot start following")
        RETURN
    END IF
    TRY
        VAR attempts = 0
        WHILE attempts < 20 AND UO.Exists(leader)
            # 우리는 Follow를 주기적으로 다시 출시하지 않습니다. 모드는 이미 목표를 관찰하고 있습니다.
            WAIT(500)
            attempts = attempts + 1
        WEND
    FINALLY
        # 논쟁이 없으면 중지하십시오. 이것은 새로운 목표를 선택하는 것이 아닙니다.
        UO.Follow()
    END TRY
END SUB
```

**매개변수 및 실행 설명:**

- distance=2, running=true; 500 ms에 대한 최대 20 기대치입니다. Exists는 객체의 존재를 확인하지만 경로의 연결 가능성은 확인하지 않습니다. FINALLY는 정상 종료/오류 시 모드를 중지합니다. 긴급 소유자 취소는 클라이언트가 추가로 처리합니다.

### 거리, HP 또는 시간에 따라 중지

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # 사용자 정의 함수: 단일 조건 행을 생성합니다.
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    VAR leader = UO.GetSerial("lasttarget")
    DIM conditions[2] # 세 가지 조건: 인덱스 0, 1, 2.
    conditions[0] = StopWhen("distance", ">", 12)
    conditions[1] = StopWhen("self.hppercent", "<=", 40)
    conditions[2] = StopWhen("elapsed", ">=", 30000)
    # distance=2 여기서는 추적 거리이며 제한 12가 더 높지 않습니다.
    VAR accepted = UO.Follow(leader, 2, true, conditions)
    IF accepted = 0 THEN
        UO.Print("Cannot follow this target")
    END IF
    # 스크립트가 종료되고 클라이언트는 계속해서 지원과 확인을 수행합니다.
END SUB
```

**매개변수 및 실행 설명:**

- 어떤 조건에서든 중지: 대상이 12 셀보다 멀거나 HP가 40%를 넘지 않거나 30초가 경과했습니다. 이것은 AND가 아닙니다. StopWhen는 전액 부여되며, Include로 이동할 수 있습니다. 하나는 도착이 아니라 수락을 의미합니다.

### 미리 정의된 크기 없이 목록을 통해 조건 추가

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # 사용자 정의 함수: 단일 조건 행을 생성합니다.
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    VAR checks = List()
    checks.Add(StopWhen("target.hidden", "=", true))
    checks.Add(StopWhen("target.dead", "=", true))
    checks.Add(StopWhen("target.notoriety", "<>", 2))
    checks.Add(StopWhen("self.stam", "<=", 5))
    checks.Add(StopWhen("height", ">", 16))
    # 다른 조건/임계값에 대해 checks.Add(...)를 추가할 수 있습니다.
    VAR leader = UO.GetSerial("lasttarget")
    VAR conditions = checks.ToArray()
    UO.Follow(leader, 2, false, conditions)
END SUB
```

**매개변수 및 실행 설명:**

- 대상이 사라지거나 죽거나 더 이상 Ally가 아니거나, 체력이 5 이하로 남아 있거나, Z의 차이가 16를 초과한 경우 중지합니다. false는 걷는다는 뜻이다. ToArray는 조건 줄 목록을 전달합니다. 크기는 미리 지정되지 않습니다. 대상이 더 이상 Ally가 아닌 경우 이동이 시작되지 않습니다.

### 접근할 때까지 따라간 후 모드를 완전히 끄세요.

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # 사용자 정의 함수: 단일 조건 행을 생성합니다.
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    DIM conditions[1]
    conditions[0] = StopWhen("distance", "<=", 3)
    conditions[1] = StopWhen("elapsed", ">=", 15000)
    # 대상 근처의 일반 Follow는 활성 상태로 유지됩니다. 조건 distance<=3
    # 모드를 완전히 끕니다. 더 이상 대상의 추가 이탈을 추적하지 않습니다.
    UO.Follow(UO.GetSerial("lasttarget"), 1, true, conditions)
END SUB
```

**매개변수 및 실행 설명:**

- 유지 거리 1, 정지 조건 <=3; 250 ms마다 확인하면 지연된 성과를 확인할 수 있습니다. 15000 ms 시간 제한은 무기한 지원을 허용하지 않습니다. Follow를 반환하는 것은 여전히 ​​3칸에 도달하지 않고 승인을 의미합니다.

### DO ... LOOP에서 조건 수집: 5 또는 6 상태에서 중지

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # 사용자 정의 함수: 단일 조건 행을 생성합니다.
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    # 목록 편집: 여기에는 두 가지 상태가 있지만 다른 상태를 추가할 수 있습니다.
    VAR statuses = List()
    statuses.Add(5) # Enemy.
    statuses.Add(6) # Murderer.
    VAR checks = List()
    VAR index = 0
    DO WHILE index < statuses.Count()
        checks.Add(StopWhen("target.notoriety", "=", statuses[index]))
        index += 1
    LOOP
    # 구성된 목록에 다른 유형의 조건을 추가합니다.
    checks.Add(StopWhen("self.hppercent", "<=", 40))
    checks.Add(StopWhen("elapsed", ">=", 30000))
    # 한 번의 호출로 마지막 줄뿐만 아니라 전체 목록이 설정됩니다.
    VAR accepted = UO.Follow(UO.GetSerial("lasttarget"), 2, true, checks.ToArray())
    IF accepted = 0 THEN
        UO.Print("Select a loaded nearby character")
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- DO WHILE는 statuses의 각 요소에 대해 별도의 조건을 수집합니다. 5 또는 6 상태에서 중지하고 HP <=40%를 소유하거나 30000 ms 이후에 중지합니다. 빈 statuses는 루프를 건너뛰지만 다음 두 조건은 그대로 유지됩니다. Follow까지 새로운 라인을 추가합니다. 이후에 List를 변경해도 이미 설치된 복사본은 변경되지 않습니다. background 검사의 경우 루프 본문을 반복할 필요가 없습니다.

### LOOP UNTIL의 자체 표현식 및 Finally의 필수 중지

```vb
FUNCTION StopEscort(leader, startedAt)
    # 필드 문자열 stopConditions가 아닌 스크립트 함수입니다.
    # 여기서 HP는 백분율이 아닌 건강 단위입니다.
    RETURN (UO.GetDistance(leader) > 12) OrElse (UO.GetHP("self") <= 30) OrElse (Now() - startedAt >= 30000)
END FUNCTION

SUB Main()
    VAR leader = UO.GetSerial("lasttarget")
    VAR startedAt = Now() # 밀리초; UO.Timer()가 아닙니다.
    # 첫 번째 단계/대기 전에도 확인합니다.
    # GetSerial는 hex 문자열을 반환하므로 이를 문자열 0과 비교합니다.
    IF leader = "0x00000000" OrElse StopEscort(leader, startedAt) THEN
        RETURN
    END IF
    IF UO.Follow(leader, 2, true) = 0 THEN
        RETURN
    END IF
    TRY
        DO
            UO.Wait(250) # 우리는 기다리지 않고 지속적으로 게임을 폴링하지 않습니다.
        LOOP UNTIL StopEscort(leader, startedAt)
    FINALLY
        # LOOP를 종료한다고 해서 백그라운드 팔로우가 자동으로 꺼지는 것은 아닙니다.
        UO.Follow(0)
    END TRY
END SUB
```

**매개변수 및 실행 설명:**

- StopEscort(leader, startedAt)는 Boolean 호환 1/0를 반환합니다. 대상이 12 셀보다 멀거나 자체 HP <=30 또는 30 초가 지났습니다. OrElse(another_condition)를 추가합니다. 두 가지 검사를 필수로 조합하려면 (conditionA AndAlso 조건B)를 사용하세요. 알 수 없는 HP는 ​​0로 읽을 수 있습니다. 그러면 예제가 시작을 거부합니다. 스크립트가 실행되는 동안 대략 250 ms마다 표현식을 확인합니다. 스크립트를 일시 중지하면 이러한 검사가 일시 중지됩니다. Finally는 정상적인 종료/오류 시 중지를 보냅니다. 소유자 취소는 클라이언트에 의해 추가로 추적됩니다. 대상이 사라지고 클라이언트가 이미 Follow를 중지한 경우 이 주기는 해당 조건에 따라 시간 초과 확인 이전에 종료됩니다. END SUB 이후에 작업하려면 이전 예제와 같이 네 번째 인수를 사용합니다.

### 정확한 X, Y, Z까지 실행

```vb
SUB Main()
    # 좌표와 Z를 지도에서 접근 가능한 지점으로 바꾸세요.
    # distance=0: 정확한 X/Y; running=true: 실행 중입니다.
    VAR accepted = UO.Follow(1445, 1690, 0, 0, true)
    IF accepted = 0 THEN
        UO.Print("Coordinate task was not accepted")
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 5개의 인수: X=1445, Y=1690, Z=0, 공차 X/Y=0, 실행. 1의 반품은 승인이 되었지만 도착이 완료되지 않았음을 의미합니다. 거기에 도달하면 작업이 완전히 꺼집니다. 수동으로 조기 중지하려면 UO.Follow(0)를 호출하세요.

### HP, 마비 또는 시간에 따라 정지되는 지점까지

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # 사용자 정의 함수: 단일 조건 행을 생성합니다.
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    VAR checks = List()
    checks.Add(StopWhen("self.hppercent", "<=", 40))
    checks.Add(StopWhen("self.paralyzed", "=", true))
    checks.Add(StopWhen("elapsed", ">=", 30000))
    # 한 가지 과제: 포인트, 두 셀 입장, 실행, 전체 조건 배열.
    UO.Follow(1445, 1690, 0, 2, true, checks.ToArray())
    # END SUB는 여행 중에 클라이언트 확인을 비활성화하지 않습니다.
END SUB
```

**매개변수 및 실행 설명:**

- HP <=40%, 마비 또는 30 초 후에 클라이언트는 현재 경로를 중지합니다. 그렇지 않으면 작업은 (1445,1690)의 두 셀 X/Y 내에서 엄격히 Z=0로 종료됩니다. 길찾기 및 이동 중에도 점검이 계속됩니다. 이는 시작 전 일회성 확인이 아닙니다. target.*는 여기에 적용되지 않습니다.

### 지점으로 이동하되 그 전에 호위 세 셀을 종료하세요.

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # 사용자 정의 함수: 단일 조건 행을 생성합니다.
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    VAR checks = List()
    checks.Add(StopWhen("distance", "<=", 3))
    checks.Add(StopWhen("height", ">", 16))
    checks.Add(StopWhen("elapsed", ">=", 20000))
    # 지점은 현재 위치에서 동쪽으로 10셀입니다.
    VAR x = UO.GetX("self") + 10
    VAR y = UO.GetY("self")
    VAR z = UO.GetZ("self")
    UO.Follow(x, y, z, 0, false, checks.ToArray())
END SUB
```

**매개변수 및 실행 설명:**

- 호출의 distance=0는 정확한 도착을 지정하지만 distance<=3 조건은 다음 검사에서 그러한 거리를 발견하면 작업을 더 일찍 종료합니다. false는 걷기를 의미합니다. Z>16 또는 20000 ms 차이도 작업을 중지합니다. 방향은 통행성을 보장하지 않습니다. 오프셋을 경로 지점으로 바꾸십시오.

## 표준 이동 속도

한 걸음의 최소 간격: 도보는 걷기 400ms, 달리기 200ms이며, 탑승 상태는 걷기 200ms, 달리기 100ms입니다.

이는 클라이언트의 표준 제한이며 자동으로 감지한 서버 설정이 아닙니다. 서버의 속도 모드와 비행은 별도로 처리합니다. 스크립트 타이머는 이동을 늦출 수 있지만 이 제한보다 짧게 설정할 수 없습니다.

걸음, 경로, Follow, 마우스/키보드, 지도는 캐릭터의 이동 대기열을 공유합니다. 경로 변경, 방향 전환, 서버 위치 보정은 걸음 요청 후 남은 대기 시간을 지우지 않습니다. 프레임 지연 후 빠른 연속 전송으로 따라잡지 않습니다. 응답 대기, 장애물, 불안정한 연결 때문에 이동이 느려질 수 있습니다.

---

[ru](API-UO-Follow) · [en](API-UO-Follow-en) · [uk](API-UO-Follow-uk) · [de](API-UO-Follow-de) · [fr](API-UO-Follow-fr) · [it](API-UO-Follow-it) · [es](API-UO-Follow-es) · [zh-tw](API-UO-Follow-zh-tw) · [ja](API-UO-Follow-ja) · [ko](API-UO-Follow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
