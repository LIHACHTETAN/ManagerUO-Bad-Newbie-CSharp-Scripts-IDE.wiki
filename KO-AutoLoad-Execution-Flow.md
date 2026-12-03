# AutoLoad와 일반 C# 스크립트 시작 방식

Manager와 Full Client는 해당 캐릭터의 세션에서 C# 스크립트를 실행합니다. 아래 내부 메서드는 AutoLoad 선택, 파일 준비, 명령 실행을 담당합니다. 요청이 접수되면 처리를 시작할 수 있으며, 완료 후에 결과가 전달됩니다.

| 내부 메서드 | 역할 | 입력 | 출력 | 호출 메서드 |
| --- | --- | --- | --- | --- |
| `CaptureAutoloadControls` | AutoLoad 제어 상태를 수집합니다. | 캐릭터 프로필과 현재 AutoLoad 동작. | 파일 목록, 선택 경로, 상태, 메시지, 동작 번호. | `GetAutoloadFileNames`, `SelectKnownAutoloadFileName` |
| `TrySetSelectedAutoloadFile` | 기존 AutoLoad 파일을 선택하고 프로필 변경을 저장합니다. | 파일 이름과 기본값 선택 허용 여부. | 같은 파일을 다시 선택하는 경우를 포함하여 선택이 수락되면 true. | `OnSelectedAutoloadSelectionChanged`, `ProfileManager.SaveCurrentProfile` |
| `RequestSelectedAutoloadAction` | 불러오기, 다시 불러오기, 내리기를 요청합니다. | 동작, 시작 플래그, 선택 사항인 완료 콜백. | 요청 수락 여부. 콜백으로 결과와 메시지를 받습니다. | `RequestIdeFileRemoval`, `ReadSelectedAutoloadForAction` |
| `ReadSavedLaunchSourceAsync` | 저장된 코드를 읽거나 검증된 파일 버전의 텍스트를 재사용합니다. | 전체 파일 경로와 취소 토큰. | 원본 텍스트와 파일 시스템에서 지원하는 경우의 버전 표식. | `FileContentHash.CaptureStamp` |
| `GetLaunchProcedures` | 프로시저를 찾고 종속성을 확인한 뒤 실행을 준비합니다. | 소스, 경로, 세션 정보, 선택 사항인 프로시저 이름. | 찾은 프로시저와 가능한 경우 재사용할 수 있는 실행 스냅숏. | `CSharpLaunchCatalogue.DependenciesAreCurrent`, `CSharpScriptEngine.PrepareSubmissionLaunchAsync`, `DiscoverProcedures` |
| `ReloadFileCore` | 파일 읽기나 편집 후 일반 스크립트의 프로시저를 갱신합니다. | 경로, 선택 사항인 편집기 텍스트, 요청 번호. | 갱신된 프로시저 또는 파일 읽기 오류. | `ReadSavedLaunchSourceAsync`, `GetLaunchProcedures`, `QueueLaunchPreparation` |
| `RunChatCommandCore` | 채팅 명령을 파싱합니다. `UO.Method(...)` 호출은 선택한 AutoLoad 파일 검색을 건너뜁니다. | 명령 텍스트와 선택 사항인 실행 요청. | 명령이 수락되었거나 처리되었는지 여부. | `ParseChatCommand`, `ExecuteInlineScriptCommand`, `QueueSelectedAutoloadCommand` |
| `BeginSelectedAutoloadPreparation` | 준비 작업을 현재 AutoLoad 선택에 연결합니다. | 동작 번호, 세션 토큰, 선택 사항인 상위 토큰. | 주어진 토큰에 연결된 준비 작업의 취소 소스. | `CancellationTokenSource.CreateLinkedTokenSource` |

저장된 파일의 식별 정보나 변경 시간이 달라지면 다시 읽습니다. 종속성은 별도로 확인합니다. AutoLoad 선택이 바뀌면 이전 준비 작업을 취소합니다. 실행 중인 스크립트는 시작할 때의 코드를 유지합니다. 명시적으로 내리거나 다시 불러오면 선택한 파일의 프로시저가 중지됩니다.

[AutoLoad 시작 규칙](KO-AutoLoad-and-Macros#autoload-launch-rules) · [엔진 명령 실행 흐름](KO-Runtime-Call-Flow)
