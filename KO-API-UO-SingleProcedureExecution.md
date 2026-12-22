<a name="uo-singleprocedureexecution"></a>
# UO.SingleProcedureExecution

[진입점 구현](KO-Runtime-Entry-Points#entry-uo-singleprocedureexecution)

[Українська](UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [English](EN-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Русский](RU-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Français](FR-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Italiano](IT-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Español](ES-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [日本語](JA-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [한국어](KO-UO-Topic-gameplay-settings#uo-singleprocedureexecution)

<a name="uo-singleprocedureexecution-signatures"></a>
## C# 시그니처

```csharp
bool UO.SingleProcedureExecution();
void UO.SingleProcedureExecution(bool value);
```

<a name="uo-singleprocedureexecution-purpose"></a>
## 목적

인수가 없으면 읽고 인수 하나로 변경 — 단일 프로시저 시작 제한.

<a name="uo-singleprocedureexecution-parameters"></a>
## 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `bool` | `true`는 해당 정책을 켜고 `false`는 끕니다. |

매개변수가 없습니다. → getter.

<a name="uo-singleprocedureexecution-returns"></a>
## 반환값

`bool` — 현재 값입니다. 읽기는 동작을 시작하지 않습니다. 설정 메서드는 값을 반환하지 않습니다.

기본값: `false`.

<a name="uo-singleprocedureexecution-ownership"></a>
## 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

이 API 옵션은 스크립트 실행 컨텍스트에 속합니다. 화면의 확인란 세 개에는 별도의 [AutoLoad 시작 규칙](KO-AutoLoad-and-Macros#autoload-launch-rules)이 적용됩니다.

<a name="uo-singleprocedureexecution-behavior"></a>
## 실제 동작

관리자는 새 프로시저 요청의 시작을 확인합니다. true이면 다른 프로시저가 실행 중, 일시 중지 중 또는 종료 중일 때 시작을 거절하며 기존 실행을 종료하지 않습니다.

`ProcedureLaunchRequest.ExecutionState → RejectOverlappingProcedure / TryAddRunning`.

<a name="uo-singleprocedureexecution-examples"></a>
## 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
bool current = UO.SingleProcedureExecution();
UO.Print("SingleProcedureExecution: " + current);
```

```csharp
UO.SingleProcedureExecution(true);
int Square(int value) => value * value;
UO.Print("Ordinary C# call: " + Square(7));
UO.Print("Launch policy: " + UO.SingleProcedureExecution());
```

<a name="uo-singleprocedureexecution-chat"></a>
## 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,SingleProcedureExecution
,SingleProcedureExecution true
```

<a name="uo-singleprocedureexecution-related"></a>
## 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)
