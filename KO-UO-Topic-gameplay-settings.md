[Українська](UO-Topic-gameplay-settings) · [English](EN-UO-Topic-gameplay-settings) · [Русский](RU-UO-Topic-gameplay-settings) · [Deutsch](DE-UO-Topic-gameplay-settings) · [Français](FR-UO-Topic-gameplay-settings) · [Italiano](IT-UO-Topic-gameplay-settings) · [Español](ES-UO-Topic-gameplay-settings) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings) · [日本語](JA-UO-Topic-gameplay-settings) · [한국어](KO-UO-Topic-gameplay-settings)

# 실행 상태와 게임 설정 — 1

[Home](KO-Home) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [실행 상태와 게임 설정](KO-Script-Gameplay-Settings)

[1](KO-UO-Topic-gameplay-settings) · [2](KO-UO-Topic-gameplay-settings-Part-2) · [3](KO-UO-Topic-gameplay-settings-Part-3)

- [UO.BackNewbieAutoCloseDoorDelayMs](#uobacknewbieautoclosedoordelayms) — 문 닫기 지연.
- [UO.BackNewbieAutoCloseDoors](#uobacknewbieautoclosedoors) — 지나간 문 자동 닫기.
- [UO.BackNewbieAutoNavigateAroundObstacles](#uobacknewbieautonavigatearoundobstacles) — Step 명령의 장애물 회피.
- [UO.BackNewbieObstacleLookAhead](#uobacknewbieobstaclelookahead) — 경로 앞부분 확인.
- [UO.BackNewbieObstacleScanDistance](#uobacknewbieobstaclescandistance) — 측면 우회 범위.
- [UO.BackNewbieViewRange](#uobacknewbieviewrange) — 요청한 가시 거리.
- [UO.IgnoreDistanceCheck](#uoignoredistancecheck) — 로컬 거리 검사 건너뛰기.
- [UO.IgnoreStaminaCheck](#uoignorestaminacheck) — 로컬 기력 기준 건너뛰기.
- [UO.YokoPauseScriptsOnDisconnect](#uoyokopausescriptsondisconnect) — 연결 끊김 후 일시 중지.
- [UO.YokoSingleProcedureExecution](#uoyokosingleprocedureexecution) — 단일 프로시저 시작 제한.
- [UO.YokoSingleProcedurePerFile](#uoyokosingleprocedureperfile) — 같은 파일의 프로시저 순차 실행.

---

<a name="uo-backnewbieautoclosedoordelayms"></a>
## UO.BackNewbieAutoCloseDoorDelayMs

[Українська](UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [English](EN-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [Русский](RU-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [Deutsch](DE-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [Français](FR-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [Italiano](IT-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [Español](ES-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [日本語](JA-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [한국어](KO-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms)

<a name="uo-backnewbieautoclosedoordelayms-signatures"></a>
### C# 시그니처

```csharp
int UO.BackNewbieAutoCloseDoorDelayMs();
void UO.BackNewbieAutoCloseDoorDelayMs(int value);
```

<a name="uo-backnewbieautoclosedoordelayms-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 문 닫기 지연.

<a name="uo-backnewbieautoclosedoordelayms-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `int` | 문 닫기 지연. 밀리초. 값은 0…5000 범위로 제한됩니다. |

매개변수가 없습니다. → getter.

<a name="uo-backnewbieautoclosedoordelayms-returns"></a>
### 반환값

`int` — 현재 값입니다. 읽기는 동작을 시작하지 않습니다. 설정 메서드는 값을 반환하지 않습니다.

기본값: `0`.

<a name="uo-backnewbieautoclosedoordelayms-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-backnewbieautoclosedoordelayms-behavior"></a>
### 실제 동작

컨트롤러는 지나간 문과 소유자 설정을 기록합니다. 도달 가능한 위치에서 열린 것으로 확인된 문만 닫습니다. Stop은 대기 동작을 취소하며, 지연은 서버 규칙을 바꾸지 않습니다.

`InjectionRuntimeState.AutoCloseDoorDelayMs → PendingAutoCloseDoor owner → PlayerMobile.TryCloseTrackedDoor`.

<a name="uo-backnewbieautoclosedoordelayms-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
int current = UO.BackNewbieAutoCloseDoorDelayMs();
UO.Print("BackNewbieAutoCloseDoorDelayMs: " + current);
```

```csharp
UO.BackNewbieAutoCloseDoorDelayMs(7000);
int applied = UO.BackNewbieAutoCloseDoorDelayMs();
UO.Print("Clamped delay: " + applied);
```

<a name="uo-backnewbieautoclosedoordelayms-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,BackNewbieAutoCloseDoorDelayMs
,BackNewbieAutoCloseDoorDelayMs 250
```

<a name="uo-backnewbieautoclosedoordelayms-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.BackNewbieAutoCloseDoors](KO-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors)

---

<a name="uo-backnewbieautoclosedoors"></a>
## UO.BackNewbieAutoCloseDoors

[Українська](UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [English](EN-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [Русский](RU-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [Deutsch](DE-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [Français](FR-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [Italiano](IT-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [Español](ES-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [日本語](JA-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [한국어](KO-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors)

<a name="uo-backnewbieautoclosedoors-signatures"></a>
### C# 시그니처

```csharp
bool UO.BackNewbieAutoCloseDoors();
void UO.BackNewbieAutoCloseDoors(bool value);
```

<a name="uo-backnewbieautoclosedoors-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 지나간 문 자동 닫기.

<a name="uo-backnewbieautoclosedoors-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `bool` | `true`는 해당 정책을 켜고 `false`는 끕니다. |

매개변수가 없습니다. → getter.

<a name="uo-backnewbieautoclosedoors-returns"></a>
### 반환값

`bool` — 현재 값입니다. 읽기는 동작을 시작하지 않습니다. 설정 메서드는 값을 반환하지 않습니다.

기본값: `false`.

<a name="uo-backnewbieautoclosedoors-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-backnewbieautoclosedoors-behavior"></a>
### 실제 동작

컨트롤러는 지나간 문과 소유자 설정을 기록합니다. 도달 가능한 위치에서 열린 것으로 확인된 문만 닫습니다. Stop은 대기 동작을 취소하며, 지연은 서버 규칙을 바꾸지 않습니다.

`PlayerMobile.TrackDoorForAutoClose / UpdateTrackedDoorMovement / TryCloseTrackedDoor`.

<a name="uo-backnewbieautoclosedoors-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
bool current = UO.BackNewbieAutoCloseDoors();
UO.Print("BackNewbieAutoCloseDoors: " + current);
```

```csharp
UO.BackNewbieAutoCloseDoors(true);
UO.BackNewbieAutoCloseDoorDelayMs(250);
UO.Print("Doors close behind this script after " + UO.BackNewbieAutoCloseDoorDelayMs() + " ms.");
```

<a name="uo-backnewbieautoclosedoors-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,BackNewbieAutoCloseDoors
,BackNewbieAutoCloseDoors true
```

<a name="uo-backnewbieautoclosedoors-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.BackNewbieAutoCloseDoorDelayMs](KO-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms)

---

<a name="uo-backnewbieautonavigatearoundobstacles"></a>
## UO.BackNewbieAutoNavigateAroundObstacles

[Українська](UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [English](EN-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [Русский](RU-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [Deutsch](DE-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [Français](FR-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [Italiano](IT-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [Español](ES-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [日本語](JA-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [한국어](KO-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles)

<a name="uo-backnewbieautonavigatearoundobstacles-signatures"></a>
### C# 시그니처

```csharp
bool UO.BackNewbieAutoNavigateAroundObstacles();
void UO.BackNewbieAutoNavigateAroundObstacles(bool value);
```

<a name="uo-backnewbieautonavigatearoundobstacles-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — Step 명령의 장애물 회피.

<a name="uo-backnewbieautonavigatearoundobstacles-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `bool` | `true`는 해당 정책을 켜고 `false`는 끕니다. |

매개변수가 없습니다. → getter.

<a name="uo-backnewbieautonavigatearoundobstacles-returns"></a>
### 반환값

`bool` — 현재 값입니다. 읽기는 동작을 시작하지 않습니다. 설정 메서드는 값을 반환하지 않습니다.

기본값: `false`.

<a name="uo-backnewbieautonavigatearoundobstacles-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-backnewbieautonavigatearoundobstacles-behavior"></a>
### 실제 동작

Step은 실행별 제한된 장애물 회피 계획기를 사용합니다. 검색은 작은 단위로 나누어 수행하고 예산 0은 우회 검색을 끕니다. 앞부분 확인이 0이어도 다음 타일은 검사합니다. MoveTo 경로에는 별도의 명시적 인수가 있습니다.

`ClassicUOInjectionApiBridge.SelectScriptStep → BackNewbieObstaclePlanner.BeginAhead / Advance`.

<a name="uo-backnewbieautonavigatearoundobstacles-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
bool current = UO.BackNewbieAutoNavigateAroundObstacles();
UO.Print("BackNewbieAutoNavigateAroundObstacles: " + current);
```

```csharp
UO.BackNewbieAutoNavigateAroundObstacles(true);
UO.BackNewbieObstacleScanDistance(3);
UO.BackNewbieObstacleLookAhead(4);
UO.Print("Step result: " + UO.Step(0, false));
```

<a name="uo-backnewbieautonavigatearoundobstacles-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,BackNewbieAutoNavigateAroundObstacles
,BackNewbieAutoNavigateAroundObstacles true
```

<a name="uo-backnewbieautonavigatearoundobstacles-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.BackNewbieObstacleScanDistance](KO-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [UO.BackNewbieObstacleLookAhead](KO-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead)

---

<a name="uo-backnewbieobstaclelookahead"></a>
## UO.BackNewbieObstacleLookAhead

[Українська](UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [English](EN-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [Русский](RU-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [Deutsch](DE-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [Français](FR-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [Italiano](IT-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [Español](ES-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [日本語](JA-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [한국어](KO-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead)

<a name="uo-backnewbieobstaclelookahead-signatures"></a>
### C# 시그니처

```csharp
int UO.BackNewbieObstacleLookAhead();
void UO.BackNewbieObstacleLookAhead(int value);
```

<a name="uo-backnewbieobstaclelookahead-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 경로 앞부분 확인.

<a name="uo-backnewbieobstaclelookahead-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `int` | 경로 앞부분 확인. 월드 타일. 값은 0…5 범위로 제한됩니다. |

매개변수가 없습니다. → getter.

<a name="uo-backnewbieobstaclelookahead-returns"></a>
### 반환값

`int` — 현재 값입니다. 읽기는 동작을 시작하지 않습니다. 설정 메서드는 값을 반환하지 않습니다.

기본값: `3`.

<a name="uo-backnewbieobstaclelookahead-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-backnewbieobstaclelookahead-behavior"></a>
### 실제 동작

Step은 실행별 제한된 장애물 회피 계획기를 사용합니다. 검색은 작은 단위로 나누어 수행하고 예산 0은 우회 검색을 끕니다. 앞부분 확인이 0이어도 다음 타일은 검사합니다. MoveTo 경로에는 별도의 명시적 인수가 있습니다.

`InjectionRuntimeState.ObstacleLookAhead → BackNewbieNavigationRoute.IsClearAhead`.

<a name="uo-backnewbieobstaclelookahead-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
int current = UO.BackNewbieObstacleLookAhead();
UO.Print("BackNewbieObstacleLookAhead: " + current);
```

```csharp
UO.BackNewbieAutoNavigateAroundObstacles(true);
UO.BackNewbieObstacleLookAhead(5);
UO.Print("Look-ahead: " + UO.BackNewbieObstacleLookAhead());
UO.Print("Step result: " + UO.Step(2, false));
```

<a name="uo-backnewbieobstaclelookahead-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,BackNewbieObstacleLookAhead
,BackNewbieObstacleLookAhead 5
```

<a name="uo-backnewbieobstaclelookahead-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.BackNewbieAutoNavigateAroundObstacles](KO-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [UO.BackNewbieObstacleScanDistance](KO-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance)

---

<a name="uo-backnewbieobstaclescandistance"></a>
## UO.BackNewbieObstacleScanDistance

[Українська](UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [English](EN-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [Русский](RU-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [Deutsch](DE-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [Français](FR-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [Italiano](IT-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [Español](ES-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [日本語](JA-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [한국어](KO-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance)

<a name="uo-backnewbieobstaclescandistance-signatures"></a>
### C# 시그니처

```csharp
int UO.BackNewbieObstacleScanDistance();
void UO.BackNewbieObstacleScanDistance(int value);
```

<a name="uo-backnewbieobstaclescandistance-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 측면 우회 범위.

<a name="uo-backnewbieobstaclescandistance-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `int` | 측면 우회 범위. 월드 타일. 값은 0…5 범위로 제한됩니다. |

매개변수가 없습니다. → getter.

<a name="uo-backnewbieobstaclescandistance-returns"></a>
### 반환값

`int` — 현재 값입니다. 읽기는 동작을 시작하지 않습니다. 설정 메서드는 값을 반환하지 않습니다.

기본값: `2`.

<a name="uo-backnewbieobstaclescandistance-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-backnewbieobstaclescandistance-behavior"></a>
### 실제 동작

Step은 실행별 제한된 장애물 회피 계획기를 사용합니다. 검색은 작은 단위로 나누어 수행하고 예산 0은 우회 검색을 끕니다. 앞부분 확인이 0이어도 다음 타일은 검사합니다. MoveTo 경로에는 별도의 명시적 인수가 있습니다.

`InjectionRuntimeState.ObstacleScanDistance → bounded Step detour planner`.

<a name="uo-backnewbieobstaclescandistance-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
int current = UO.BackNewbieObstacleScanDistance();
UO.Print("BackNewbieObstacleScanDistance: " + current);
```

```csharp
UO.BackNewbieAutoNavigateAroundObstacles(true);
UO.BackNewbieObstacleScanDistance(0);
UO.Print("No detour search: " + UO.BackNewbieObstacleScanDistance());
UO.BackNewbieObstacleScanDistance(3);
UO.Print("Lateral budget: " + UO.BackNewbieObstacleScanDistance());
```

<a name="uo-backnewbieobstaclescandistance-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,BackNewbieObstacleScanDistance
,BackNewbieObstacleScanDistance 3
```

<a name="uo-backnewbieobstaclescandistance-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.BackNewbieAutoNavigateAroundObstacles](KO-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [UO.BackNewbieObstacleLookAhead](KO-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead)

---

<a name="uo-backnewbieviewrange"></a>
## UO.BackNewbieViewRange

[Українська](UO-Topic-gameplay-settings#uobacknewbieviewrange) · [English](EN-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [Русский](RU-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [Deutsch](DE-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [Français](FR-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [Italiano](IT-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [Español](ES-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [日本語](JA-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [한국어](KO-UO-Topic-gameplay-settings#uobacknewbieviewrange)

<a name="uo-backnewbieviewrange-signatures"></a>
### C# 시그니처

```csharp
int UO.BackNewbieViewRange();
void UO.BackNewbieViewRange(int value);
```

<a name="uo-backnewbieviewrange-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 요청한 가시 거리.

<a name="uo-backnewbieviewrange-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `int` | 요청한 가시 거리. 월드 타일. 값은 5…24 범위로 제한됩니다. |

매개변수가 없습니다. → getter.

<a name="uo-backnewbieviewrange-returns"></a>
### 반환값

`int` — 현재 값입니다. 읽기는 동작을 시작하지 않습니다. 설정 메서드는 값을 반환하지 않습니다.

기본값: `18`.

<a name="uo-backnewbieviewrange-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-backnewbieviewrange-behavior"></a>
### 실제 동작

클라이언트는 GUI, 실행 중인 스크립트, 명시한 채팅 거리의 최댓값을 `0xC8`로 요청합니다. 소유자가 종료되면 해당 요청을 해제합니다. 서버 응답은 객체 보존 범위를 제한하지만 GUI/스크립트 요청값을 덮어쓰지 않습니다. `FindDistance`는 별도 설정입니다.

`YokoGameplayContexts.RefreshSessionViewRange → Send_ClientViewRange (0xC8) → World.EffectiveObjectViewRange`.

<a name="uo-backnewbieviewrange-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
int current = UO.BackNewbieViewRange();
UO.Print("BackNewbieViewRange: " + current);
```

```csharp
UO.FindDistance(7);
UO.BackNewbieViewRange(22);
UO.Print("Visibility: " + UO.BackNewbieViewRange());
UO.Print("Find distance is separate: " + UO.FindDistance());
UO.Wait(2500);
```

<a name="uo-backnewbieviewrange-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,BackNewbieViewRange
,BackNewbieViewRange 22
```

<a name="uo-backnewbieviewrange-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)

---

<a name="uo-ignoredistancecheck"></a>
## UO.IgnoreDistanceCheck

[Українська](UO-Topic-gameplay-settings#uoignoredistancecheck) · [English](EN-UO-Topic-gameplay-settings#uoignoredistancecheck) · [Русский](RU-UO-Topic-gameplay-settings#uoignoredistancecheck) · [Deutsch](DE-UO-Topic-gameplay-settings#uoignoredistancecheck) · [Français](FR-UO-Topic-gameplay-settings#uoignoredistancecheck) · [Italiano](IT-UO-Topic-gameplay-settings#uoignoredistancecheck) · [Español](ES-UO-Topic-gameplay-settings#uoignoredistancecheck) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoignoredistancecheck) · [日本語](JA-UO-Topic-gameplay-settings#uoignoredistancecheck) · [한국어](KO-UO-Topic-gameplay-settings#uoignoredistancecheck)

<a name="uo-ignoredistancecheck-signatures"></a>
### C# 시그니처

```csharp
bool UO.IgnoreDistanceCheck();
void UO.IgnoreDistanceCheck(bool value);
```

<a name="uo-ignoredistancecheck-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 로컬 거리 검사 건너뛰기.

<a name="uo-ignoredistancecheck-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `bool` | `true`는 해당 정책을 켜고 `false`는 끕니다. |

매개변수가 없습니다. → getter.

<a name="uo-ignoredistancecheck-returns"></a>
### 반환값

`bool` — 현재 값입니다. 읽기는 동작을 시작하지 않습니다. 설정 메서드는 값을 반환하지 않습니다.

기본값: `false`.

<a name="uo-ignoredistancecheck-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-ignoredistancecheck-behavior"></a>
### 실제 동작

이 플래그는 획득/드래그와 Follow의 해당 로컬 거리 검사를 건너뜁니다. 알 수 없는 객체는 로드하지 않으며 별도 `DropCheckCoord`와 서버 검사는 계속 적용합니다.

`InjectionRuntimeState.IgnoreDistanceCheck → GameActions.PickUp / NativeFollowController`.

<a name="uo-ignoredistancecheck-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
bool current = UO.IgnoreDistanceCheck();
UO.Print("IgnoreDistanceCheck: " + current);
```

```csharp
bool previous = UO.IgnoreDistanceCheck();
UO.IgnoreDistanceCheck(true);
UO.Print("Local distance override: " + UO.IgnoreDistanceCheck());
UO.IgnoreDistanceCheck(previous);
```

<a name="uo-ignoredistancecheck-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,IgnoreDistanceCheck
,IgnoreDistanceCheck true
```

<a name="uo-ignoredistancecheck-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)

---

<a name="uo-ignorestaminacheck"></a>
## UO.IgnoreStaminaCheck

[Українська](UO-Topic-gameplay-settings#uoignorestaminacheck) · [English](EN-UO-Topic-gameplay-settings#uoignorestaminacheck) · [Русский](RU-UO-Topic-gameplay-settings#uoignorestaminacheck) · [Deutsch](DE-UO-Topic-gameplay-settings#uoignorestaminacheck) · [Français](FR-UO-Topic-gameplay-settings#uoignorestaminacheck) · [Italiano](IT-UO-Topic-gameplay-settings#uoignorestaminacheck) · [Español](ES-UO-Topic-gameplay-settings#uoignorestaminacheck) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoignorestaminacheck) · [日本語](JA-UO-Topic-gameplay-settings#uoignorestaminacheck) · [한국어](KO-UO-Topic-gameplay-settings#uoignorestaminacheck)

<a name="uo-ignorestaminacheck-signatures"></a>
### C# 시그니처

```csharp
bool UO.IgnoreStaminaCheck();
void UO.IgnoreStaminaCheck(bool value);
```

<a name="uo-ignorestaminacheck-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 로컬 기력 기준 건너뛰기.

<a name="uo-ignorestaminacheck-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `bool` | `true`는 해당 정책을 켜고 `false`는 끕니다. |

매개변수가 없습니다. → getter.

<a name="uo-ignorestaminacheck-returns"></a>
### 반환값

`bool` — 현재 값입니다. 읽기는 동작을 시작하지 않습니다. 설정 메서드는 값을 반환하지 않습니다.

기본값: `true`.

<a name="uo-ignorestaminacheck-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-ignorestaminacheck-behavior"></a>
### 실제 동작

이 실행에서 true는 `moveCheckStamina=0`, false는 1을 설정합니다. 캐릭터 통과는 별도의 `moveThroughNPC` 기준을 사용하며 GUI IgnoreStamina가 명시값을 대체하지 않습니다. 서버는 이동을 거부할 수 있습니다.

`InjectionRuntimeState.MoveCheckStamina → ScriptGameActionContext → PlayerMobile.Walk / Pathfinder`.

<a name="uo-ignorestaminacheck-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
bool current = UO.IgnoreStaminaCheck();
UO.Print("IgnoreStaminaCheck: " + current);
```

```csharp
UO.IgnoreStaminaCheck(true);
UO.moveThroughNPC(1000);
UO.Print("Ignore stamina: " + UO.IgnoreStaminaCheck());
UO.Print("NPC threshold: " + UO.moveThroughNPC());
```

<a name="uo-ignorestaminacheck-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,IgnoreStaminaCheck
,IgnoreStaminaCheck false
```

<a name="uo-ignorestaminacheck-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)

---

<a name="uo-yokopausescriptsondisconnect"></a>
## UO.YokoPauseScriptsOnDisconnect

[Українська](UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [English](EN-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [Русский](RU-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [Deutsch](DE-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [Français](FR-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [Italiano](IT-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [Español](ES-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [日本語](JA-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [한국어](KO-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect)

<a name="uo-yokopausescriptsondisconnect-signatures"></a>
### C# 시그니처

```csharp
bool UO.YokoPauseScriptsOnDisconnect();
void UO.YokoPauseScriptsOnDisconnect(bool value);
```

<a name="uo-yokopausescriptsondisconnect-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 연결 끊김 후 일시 중지.

<a name="uo-yokopausescriptsondisconnect-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `bool` | `true`는 해당 정책을 켜고 `false`는 끕니다. |

매개변수가 없습니다. → getter.

<a name="uo-yokopausescriptsondisconnect-returns"></a>
### 반환값

`bool` — 현재 값입니다. 읽기는 동작을 시작하지 않습니다. 설정 메서드는 값을 반환하지 않습니다.

기본값: `false`.

<a name="uo-yokopausescriptsondisconnect-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-yokopausescriptsondisconnect-behavior"></a>
### 실제 동작

연결이 끊기면 체크포인트는 true일 때만 이 실행을 일시 중지합니다. 기본값 false는 독립적인 연결 명령을 허용합니다. 명시적으로 Disconnect를 호출한 소유자는 다음 Connect까지 진행할 수 있습니다.

`YokoRunningScript.ExecutionState → ApplyDisconnectPauseState → cooperative checkpoints`.

<a name="uo-yokopausescriptsondisconnect-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
bool current = UO.YokoPauseScriptsOnDisconnect();
UO.Print("YokoPauseScriptsOnDisconnect: " + current);
```

```csharp
UO.YokoPauseScriptsOnDisconnect(false);
UO.Print("This run may issue connection commands while offline.");
UO.Print("Pause policy: " + UO.YokoPauseScriptsOnDisconnect());
```

<a name="uo-yokopausescriptsondisconnect-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,YokoPauseScriptsOnDisconnect
,YokoPauseScriptsOnDisconnect false
```

<a name="uo-yokopausescriptsondisconnect-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)

---

<a name="uo-yokosingleprocedureexecution"></a>
## UO.YokoSingleProcedureExecution

[Українська](UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [English](EN-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [Русский](RU-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [Deutsch](DE-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [Français](FR-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [Italiano](IT-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [Español](ES-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [日本語](JA-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [한국어](KO-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution)

<a name="uo-yokosingleprocedureexecution-signatures"></a>
### C# 시그니처

```csharp
bool UO.YokoSingleProcedureExecution();
void UO.YokoSingleProcedureExecution(bool value);
```

<a name="uo-yokosingleprocedureexecution-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 단일 프로시저 시작 제한.

<a name="uo-yokosingleprocedureexecution-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `bool` | `true`는 해당 정책을 켜고 `false`는 끕니다. |

매개변수가 없습니다. → getter.

<a name="uo-yokosingleprocedureexecution-returns"></a>
### 반환값

`bool` — 현재 값입니다. 읽기는 동작을 시작하지 않습니다. 설정 메서드는 값을 반환하지 않습니다.

기본값: `false`.

<a name="uo-yokosingleprocedureexecution-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-yokosingleprocedureexecution-behavior"></a>
### 실제 동작

관리자는 새 프로시저 요청의 시작을 확인합니다. true이면 다른 프로시저가 실행 중, 일시 중지 중 또는 종료 중일 때 시작을 거절하며 기존 실행을 종료하지 않습니다.

`ProcedureLaunchRequest.ExecutionState → RejectOverlappingProcedure / TryAddRunning`.

<a name="uo-yokosingleprocedureexecution-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
bool current = UO.YokoSingleProcedureExecution();
UO.Print("YokoSingleProcedureExecution: " + current);
```

```csharp
UO.YokoSingleProcedureExecution(true);
int Square(int value) => value * value;
UO.Print("Ordinary C# call: " + Square(7));
UO.Print("Launch policy: " + UO.YokoSingleProcedureExecution());
```

<a name="uo-yokosingleprocedureexecution-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,YokoSingleProcedureExecution
,YokoSingleProcedureExecution true
```

<a name="uo-yokosingleprocedureexecution-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)

---

<a name="uo-yokosingleprocedureperfile"></a>
## UO.YokoSingleProcedurePerFile

[Українська](UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [English](EN-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [Русский](RU-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [Deutsch](DE-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [Français](FR-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [Italiano](IT-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [Español](ES-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [日本語](JA-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [한국어](KO-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile)

<a name="uo-yokosingleprocedureperfile-signatures"></a>
### C# 시그니처

```csharp
bool UO.YokoSingleProcedurePerFile();
void UO.YokoSingleProcedurePerFile(bool value);
```

<a name="uo-yokosingleprocedureperfile-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 같은 파일의 프로시저 순차 실행.

<a name="uo-yokosingleprocedureperfile-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `bool` | `true`는 해당 정책을 켜고 `false`는 끕니다. |

매개변수가 없습니다. → getter.

<a name="uo-yokosingleprocedureperfile-returns"></a>
### 반환값

`bool` — 현재 값입니다. 읽기는 동작을 시작하지 않습니다. 설정 메서드는 값을 반환하지 않습니다.

기본값: `false`.

<a name="uo-yokosingleprocedureperfile-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-yokosingleprocedureperfile-behavior"></a>
### 실제 동작

같은 파일의 관리 대상 프로시저는 취소 가능한 시작 대기열을 사용합니다. 대기는 게임 스레드를 막지 않습니다. 일반적인 직접 C# 메서드 호출의 의미는 바뀌지 않습니다.

`ClassicUOInjectionApiBridge.AcquireProcedureAsync → CSharpProcedureGate`.

<a name="uo-yokosingleprocedureperfile-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
bool current = UO.YokoSingleProcedurePerFile();
UO.Print("YokoSingleProcedurePerFile: " + current);
```

```csharp
UO.YokoSingleProcedurePerFile(true);
bool serialWorkers = UO.YokoSingleProcedurePerFile();
UO.Print("Managed file procedures are serial: " + serialWorkers);
```

<a name="uo-yokosingleprocedureperfile-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,YokoSingleProcedurePerFile
,YokoSingleProcedurePerFile true
```

<a name="uo-yokosingleprocedureperfile-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)
