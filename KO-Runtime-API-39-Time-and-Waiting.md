[Українська](Runtime-API-39-Time-and-Waiting) · [Русский](RU-Runtime-API-39-Time-and-Waiting) · [English](EN-Runtime-API-39-Time-and-Waiting) · [Deutsch](DE-Runtime-API-39-Time-and-Waiting) · [Français](FR-Runtime-API-39-Time-and-Waiting) · [Italiano](IT-Runtime-API-39-Time-and-Waiting) · [Español](ES-Runtime-API-39-Time-and-Waiting) · [繁體中文](ZH-TW-Runtime-API-39-Time-and-Waiting) · [日本語](JA-Runtime-API-39-Time-and-Waiting) · [한국어](KO-Runtime-API-39-Time-and-Waiting)

# 런타임 API - 시간과 기다림

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

각 팀은 C# 서명, 매개변수 및 몇 가지 독립적인 예시가 포함된 카드를 엽니다.

<a id="api-uo-addrecall"></a>
### [UO.AddRecall](KO-UO-Topic-magic#uo-addrecall)

[마법](KO-UO-Topic-magic)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-callsub"></a>
### [UO.CallSub](KO-UO-Topic-scripts-runtime#uo-callsub)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

RegisterRoutine(이름, 핸들러)를 통해 현재 실행에 이전에 등록된 C# 대리자를 시작합니다. 호출은 도우미가 완료되기 전에 제어를 반환합니다. 등록된 하나의 작업을 자체적으로 부과할 수는 없습니다.


<a id="api-uo-connectedtime"></a>
### [UO.ConnectedTime](KO-UO-Topic-client-connection#uo-connectedtime)

[클라이언트 및 연결](KO-UO-Topic-client-connection)

캐릭터가 마지막으로 월드에 성공적으로 진입한 달력 스탬프를 반환합니다. 동일한 작업을 계속하기 전에 대기하거나 일시 중지하는 동안 연결이 변경되었는지 이해하는 데 도움이 됩니다.


<a id="api-uo-date"></a>
### [UO.Date](KO-UO-Topic-scripts-runtime#uo-date)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

숫자 YYMMDD를 사용하여 컴퓨터의 현지 달력 날짜를 읽습니다. 일련의 일일 활동 이름을 지정하거나 날짜 변경을 감지하는 데 유용합니다.


<a id="api-uo-disconnectedtime"></a>
### [UO.DisconnectedTime](KO-UO-Topic-client-connection#uo-disconnectedtime)

[클라이언트 및 연결](KO-UO-Topic-client-connection)

마지막으로 게임 연결이 끊어졌을 때의 달력 스탬프를 반환합니다. 중단을 진단하고 연결 완료 기간을 추정하는 데 필요하며 로그인 시도 횟수를 결정하는 데는 필요하지 않습니다.


<a id="api-uo-exec"></a>
### [UO.Exec](KO-UO-Topic-scripts-runtime#uo-exec)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

텍스트 게임 명령을 실행하거나 등록된 C# 대리자 또는 로드된 C# 파일을 실행합니다.


<a id="api-uo-getping"></a>
### [UO.GetPing](KO-UO-Topic-client-connection#uo-getping)

[클라이언트 및 연결](KO-UO-Topic-client-connection)

게임 서버 응답 지연을 읽습니다. 인수가 없으면 마지막 차원을 사용합니다. 시간 초과가 발생하면 새로운 응답을 요청합니다.


<a id="api-uo-getrunmounttimer"></a>
### [UO.GetRunMountTimer](KO-UO-Topic-movement#uo-getrunmounttimer)

[이동](KO-UO-Topic-movement)

한 말의 달리기 단계에 대해 구성된 간격을 밀리초 단위로 표시합니다. 일시적으로 속도를 늦추기 전에 모드 확인, 타이밍 예측, 설정 저장에 유용합니다.


<a id="api-uo-getrununmounttimer"></a>
### [UO.GetRunUnMountTimer](KO-UO-Topic-movement#uo-getrununmounttimer)

[이동](KO-UO-Topic-movement)

구성된 한 걸음의 간격을 밀리초 단위로 표시합니다. 일시적으로 속도를 늦추기 전에 모드 확인, 타이밍 예측, 설정 저장에 유용합니다.


<a id="api-uo-getscriptname"></a>
### [UO.GetScriptName](KO-UO-Topic-scripts-runtime#uo-getscriptname)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

활성 실행의 표시 이름을 읽습니다.


<a id="api-uo-getscriptscount"></a>
### [UO.GetScriptsCount](KO-UO-Topic-scripts-runtime#uo-getscriptscount)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

이 클라이언트의 활성 실행을 계산합니다.


<a id="api-uo-getscriptslist"></a>
### [UO.GetScriptsList](KO-UO-Topic-scripts-runtime#uo-getscriptslist)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

현재 숫자 스크립트 인덱스를 반환합니다.


<a id="api-uo-getscriptstate"></a>
### [UO.GetScriptState](KO-UO-Topic-scripts-runtime#uo-getscriptstate)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

인덱스별로 실행 상태를 읽습니다.


<a id="api-uo-hide"></a>
### [UO.Hide](KO-UO-Topic-client-ui#uo-hide)

[Client UI](KO-UO-Topic-client-ui)

인수 없이 십자선을 사용하여 항목이나 문자를 로컬로 숨길 수 있습니다. Hide(serial)는 클라이언트 측에 로드된 지정된 개체를 숨깁니다. 당신은 자신을 숨길 수 없습니다. 서버 오브젝트가 삭제되지 않으며, 은신 스킬이 적용되지 않습니다. 서버 업데이트로 인해 개체가 다시 표시될 수 있습니다.

<a id="api-uo-linetime"></a>
### [UO.LineTime](KO-UO-Topic-journal#uo-linetime)

[Journal](KO-UO-Topic-journal)

선택한 로그 항목의 달력 타임스탬프를 반환합니다.


<a id="api-uo-openide"></a>
### [UO.OpenIDE](KO-UO-Topic-client-ui#uo-openide)

[Client UI](KO-UO-Topic-client-ui)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-pauseresumescript"></a>
### [UO.PauseResumeScript](KO-UO-Topic-scripts-runtime#uo-pauseresumescript)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

하나의 활성 실행을 수동으로 일시 중지합니다. 현재 진행 상황을 잃지 않고 채굴이나 다른 절차를 일시적으로 중지하는 데 사용합니다.


<a id="api-uo-setrunmounttimer"></a>
### [UO.SetRunMountTimer](KO-UO-Topic-movement-Part-2#uo-setrunmounttimer)

[이동](KO-UO-Topic-movement)

말을 타고 달리는 걸음 간격을 설정합니다. 의도적으로 속도를 줄이거나 표준 속도로 돌아갈 때 사용합니다. 이 명령을 사용하면 표준 템포 이상으로 이동 속도를 높일 수 없습니다.


<a id="api-uo-setrununmounttimer"></a>
### [UO.SetRunUnmountTimer](KO-UO-Topic-movement-Part-2#uo-setrununmounttimer)

[이동](KO-UO-Topic-movement)

걷는 보폭 간격을 설정합니다. 의도적으로 속도를 줄이거나 표준 속도로 돌아갈 때 사용합니다. 이 명령을 사용하면 표준 템포 이상으로 이동 속도를 높일 수 없습니다.


<a id="api-uo-setscriptname"></a>
### [UO.SetScriptName](KO-UO-Topic-scripts-runtime#uo-setscriptname)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

하나의 활성 실행의 표시 이름을 변경합니다. 목록과 GetScriptName를 통해 실행 중인 작업을 구별하는 데 도움이 됩니다.


<a id="api-uo-startscript"></a>
### [UO.StartScript](KO-UO-Topic-scripts-runtime#uo-startscript)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-stopallscripts"></a>
### [UO.StopAllScripts](KO-UO-Topic-scripts-runtime#uo-stopallscripts)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-stopscript"></a>
### [UO.StopScript](KO-UO-Topic-scripts-runtime#uo-stopscript)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

일시 중지된 실행을 포함하여 하나의 활성 실행 취소를 요청합니다. 나중에 계속하기보다는 이 실행을 완료해야 할 때 사용합니다.


<a id="api-uo-subexists"></a>
### [UO.SubExists](KO-UO-Topic-scripts-runtime#uo-subexists)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

지정된 이름을 가진 C# 대리자가 현재 실행에 등록되어 있는지 확인합니다. 이는 리플렉션을 통해 임의의 메서드를 자동으로 검색하지 않고 지정된 세션에 대한 콜백 함수의 레지스트리입니다. 명시적으로 로드된 파일 입력도 키로 액세스할 수 있습니다.


<a id="api-uo-terminate"></a>
### [UO.Terminate](KO-UO-Topic-scripts-runtime#uo-terminate)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-time"></a>
### [UO.Time](KO-UO-Topic-scripts-runtime#uo-time)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

숫자 HHMMSS를 사용하여 컴퓨터의 현지 시간을 읽습니다. 지속시간 측정이 아닌 허용 작동시간을 선택하는데 편리합니다.


<a id="api-uo-timer"></a>
### [UO.Timer](KO-UO-Topic-scripts-runtime#uo-timer)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

현재 런타임의 실행 시간을 10분의 1초 단위로 읽습니다. 자신의 지연 및 동작 표시에 적합합니다.


<a id="api-uo-updatefigure"></a>
### [UO.UpdateFigure](KO-UO-Topic-client-ui#uo-updatefigure)

[Client UI](KO-UO-Topic-client-ui)

기존 지역 지도 그림의 설명을 대체합니다.


<a id="api-uo-UO.Wait"></a>
### UO.Wait

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

지정된 시간 동안 스크립트 실행을 일시 중지합니다.

<a id="api-uo-waiting"></a>
### [UO.Waiting](KO-UO-Topic-scripts-runtime#uo-waiting)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

준비된 응답이 대상 대기열에 남아 있는지 확인합니다.
