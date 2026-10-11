[Українська](Runtime-API-39-Time-and-Waiting) · [Русский](RU-Runtime-API-39-Time-and-Waiting) · [English](EN-Runtime-API-39-Time-and-Waiting) · [Deutsch](DE-Runtime-API-39-Time-and-Waiting) · [Français](FR-Runtime-API-39-Time-and-Waiting) · [Italiano](IT-Runtime-API-39-Time-and-Waiting) · [Español](ES-Runtime-API-39-Time-and-Waiting) · [繁體中文](ZH-TW-Runtime-API-39-Time-and-Waiting) · [日本語](JA-Runtime-API-39-Time-and-Waiting) · [한국어](KO-Runtime-API-39-Time-and-Waiting)

# 런타임 API - 시간과 기다림

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

각 팀은 C# 서명, 매개변수 및 몇 가지 독립적인 예시가 포함된 카드를 엽니다.

<a id="api-uo-addrecall"></a>
### [UO.AddRecall](KO-UO-Topic-magic#uo-addrecall)

[마법](KO-UO-Topic-magic)

이 명령은 표준 개체 Runbook에 회수 비용을 추가하는 데 사용됩니다.

<a id="api-uo-callsub"></a>
### [UO.CallSub](KO-UO-Topic-scripts-runtime#uo-callsub)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

실행할 스크립트 관리자에 프로시저 이름을 전달합니다. 클라이언트가 프로시저에 액세스할 수 있어야 합니다. 존재 여부는 SubExists로 확인할 수 있습니다. 이름 대신 프로그램 본문을 허용하지 않습니다.

<a id="api-uo-connectedtime"></a>
### [UO.ConnectedTime](KO-UO-Topic-client-connection#uo-connectedtime)

[클라이언트 및 연결](KO-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-date"></a>
### [UO.Date](KO-UO-Topic-scripts-runtime#uo-date)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

YYMMDD 형식의 숫자를 반환합니다. 여기서 DD는 일, MM는 월, YY는 연도입니다(다음 몇 년은 둘 중 한 자리에 불과합니다).

<a id="api-uo-disconnectedtime"></a>
### [UO.DisconnectedTime](KO-UO-Topic-client-connection#uo-disconnectedtime)

[클라이언트 및 연결](KO-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-exec"></a>
### [UO.Exec](KO-UO-Topic-scripts-runtime#uo-exec)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

로드된 스크립트 파일에서 name 함수를 실행합니다.

<a id="api-uo-getping"></a>
### [UO.GetPing](KO-UO-Topic-client-connection#uo-getping)

[클라이언트 및 연결](KO-UO-Topic-client-connection)

인수 없이 연결 통계에서 저장된 ServerPing를 반환합니다. 시간 초과가 있는 양식은 클라이언트 연결을 통해 ping 테스트를 시작하고 지정된 시간(밀리초)까지 응답을 기다립니다. 임의의 노드에 핑을 보내는 별도의 기능인 ICMP와 혼동하지 마십시오.

<a id="api-uo-getrunmounttimer"></a>
### [UO.GetRunMountTimer](KO-UO-Topic-movement#uo-getrunmounttimer)

[이동](KO-UO-Topic-movement)

말을 탄 상태에서 달릴 때 단계 사이의 지연 시간(밀리초)을 반환합니다.

<a id="api-uo-getrununmounttimer"></a>
### [UO.GetRunUnMountTimer](KO-UO-Topic-movement#uo-getrununmounttimer)

[이동](KO-UO-Topic-movement)

Move* 및 Step* 함수에서 사용하는, (마운트 없이) 걸어서 달릴 때 단계 사이의 지연(밀리초)을 반환합니다.

<a id="api-uo-getscriptname"></a>
### [UO.GetScriptName](KO-UO-Topic-scripts-runtime#uo-getscriptname)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getscriptscount"></a>
### [UO.GetScriptsCount](KO-UO-Topic-scripts-runtime#uo-getscriptscount)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getscriptslist"></a>
### [UO.GetScriptsList](KO-UO-Topic-scripts-runtime#uo-getscriptslist)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getscriptstate"></a>
### [UO.GetScriptState](KO-UO-Topic-scripts-runtime#uo-getscriptstate)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-hide"></a>
### [UO.Hide](KO-UO-Topic-client-ui#uo-hide)

[Client UI](KO-UO-Topic-client-ui)

인수 없이 십자선을 사용하여 항목이나 문자를 로컬로 숨길 수 있습니다. Hide(serial)는 클라이언트 측에 로드된 지정된 개체를 숨깁니다. 당신은 자신을 숨길 수 없습니다. 서버 오브젝트가 삭제되지 않으며, 은신 스킬이 적용되지 않습니다. 서버 업데이트로 인해 개체가 다시 표시될 수 있습니다.

<a id="api-uo-linetime"></a>
### [UO.LineTime](KO-UO-Topic-journal#uo-linetime)

[Journal](KO-UO-Topic-journal)

JournalTimestamp를 통해 발견된 로그 줄의 타임스탬프를 반환합니다. 문자열이 없으면 - 0. 이것은 기다림의 길이가 아닙니다. 단위는 이 런타임의 로그 타임스탬프에 해당합니다.

<a id="api-uo-openide"></a>
### [UO.OpenIDE](KO-UO-Topic-client-ui#uo-openide)

[Client UI](KO-UO-Topic-client-ui)

C# 편집기를 엽니다. 인수 없이 일반 편집기 창을 엽니다. 경로 포함 - 지정된 파일. 상대 경로는 자동 로드 디렉터리에서 확인되며 절대 경로가 직접 사용됩니다.

<a id="api-uo-pauseresumescript"></a>
### [UO.PauseResumeScript](KO-UO-Topic-scripts-runtime#uo-pauseresumescript)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-setrunmounttimer"></a>
### [UO.SetRunMountTimer](KO-UO-Topic-movement-Part-2#uo-setrunmounttimer)

[이동](KO-UO-Topic-movement)

Sets the ClassicUO player movement completion delay used when **running while mounted**. The value is propagated from C# runtime state into `MovementSpeed.TimeToCompleteMovement`; it is no longer a state-only compatibility variable.

<a id="api-uo-setrununmounttimer"></a>
### [UO.SetRunUnmountTimer](KO-UO-Topic-movement-Part-2#uo-setrununmounttimer)

[이동](KO-UO-Topic-movement)

Sets the ClassicUO player movement completion delay used when **running on foot**. The value is propagated from C# runtime state into `MovementSpeed.TimeToCompleteMovement`; it is no longer a state-only compatibility variable.

<a id="api-uo-setscriptname"></a>
### [UO.SetScriptName](KO-UO-Topic-scripts-runtime#uo-setscriptname)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-startscript"></a>
### [UO.StartScript](KO-UO-Topic-scripts-runtime#uo-startscript)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stopallscripts"></a>
### [UO.StopAllScripts](KO-UO-Topic-scripts-runtime#uo-stopallscripts)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stopscript"></a>
### [UO.StopScript](KO-UO-Topic-scripts-runtime#uo-stopscript)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-subexists"></a>
### [UO.SubExists](KO-UO-Topic-scripts-runtime#uo-subexists)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

관리자 C#가 해당 이름의 프로시저를 찾으면 1를 반환하고, 그렇지 않으면 0를 반환합니다. 절차가 있다고 해서 해당 절차가 이미 수행되고 있다는 의미는 아닙니다.

<a id="api-uo-terminate"></a>
### [UO.Terminate](KO-UO-Topic-scripts-runtime#uo-terminate)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

관리자 C#가 이름으로 찾은 프로시저를 중지합니다. 거기에 없으면 아무 작업도 수행되지 않습니다. 이 명령은 Windows를 종료하거나 전체 클라이언트를 닫지 않습니다.

<a id="api-uo-time"></a>
### [UO.Time](KO-UO-Topic-scripts-runtime#uo-time)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

HHMMSS 형식의 숫자를 반환합니다. 여기서 SS는 초, MM는 분, YY는 시간입니다.

<a id="api-uo-timer"></a>
### [UO.Timer](KO-UO-Topic-scripts-runtime#uo-timer)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

런타임 이후의 시간을 1/10초 단위로 int로 반환합니다. 차이 10는 약 1초에 해당합니다. UO.이 없는 Timer()와는 다릅니다. 이는 초를 double로 반환합니다. 매우 장기간 작동 시 값은 int 범위로 제한됩니다.

<a id="api-uo-updatefigure"></a>
### [UO.UpdateFigure](KO-UO-Topic-client-ui#uo-updatefigure)

[Client UI](KO-UO-Topic-client-ui)

Replaces the stored geometry/style/text for an existing figure and the next World Map render uses the updated values.

<a id="api-uo-UO.Wait"></a>
### UO.Wait

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

지정된 시간 동안 스크립트 실행을 일시 중지합니다.

<a id="api-uo-waiting"></a>
### [UO.Waiting](KO-UO-Topic-scripts-runtime#uo-waiting)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

WaitTargetObject 또는 Cast 'Flame'과 같은 UO.Wait* 명령 중 하나의 십자형 트랩이 설정되어 있는지 결정합니다.
