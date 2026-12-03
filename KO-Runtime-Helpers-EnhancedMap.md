[Українська](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/Runtime-Helpers-EnhancedMap) · [English](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/EN-Runtime-Helpers-EnhancedMap) · [Deutsch](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/DE-Runtime-Helpers-EnhancedMap) · [Français](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/FR-Runtime-Helpers-EnhancedMap) · [Italiano](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/IT-Runtime-Helpers-EnhancedMap) · [Español](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/ES-Runtime-Helpers-EnhancedMap) · [繁體中文](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/ZH-TW-Runtime-Helpers-EnhancedMap) · [日本語](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/JA-Runtime-Helpers-EnhancedMap) · [한국어](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/KO-Runtime-Helpers-EnhancedMap) · [Русский](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/RU-Runtime-Helpers-EnhancedMap)

# Manager와 EnhancedMap 내부 루틴

이 루틴은 Manager, Full Client 및 로컬 지도 서비스에서 실행됩니다. .csx 스크립트에서는 공개 UO 명령을 사용하세요. 디버깅할 때는 호출 단계마다 동작, 인수, 결과를 확인하세요.

오프라인 매뉴얼에서 호출 흐름은 `Runtime-Call-Flow.md`, 지도 설정은 `Settings-Enhanced-Map.md`를 참조하세요.

[호출 흐름 읽는 방법](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/KO-Runtime-Call-Flow)

<a id="map-profile-save"></a>

## `MapRelayProfileStore.SaveAsync`

**목적.** EnhancedMap 프로필, 캐릭터가 선택한 프로필, 수정한 비밀번호를 설정 파일에 한 번에 저장합니다.

**인수.** `owner`는 캐릭터 프로필 식별자, `expectedRevision`은 열어 둔 설정의 버전, `profiles`는 목록, `selected`는 선택한 프로필, `editedPassword`는 새 비밀번호 또는 `null`이고, `token`은 취소에 사용합니다.

**결과.** `Task<MapRelayProfilesSnapshot>`는 비밀번호 없이 새 버전, 선택 항목, 프로필을 반환합니다. 데이터가 유효하지 않거나 버전이 오래되었거나 쓰기 전에 취소하면 기존 프로필과 비밀번호에 계속 접근할 수 있습니다.

**내부 호출.** `Validate`와 `EnhancedMapRelayProtocol.Login`이 입력값을 검사하고 `LockAsync`와 `Read`가 버전을 확인합니다. 자격 증명 저장소가 새 비밀번호를 저장하고 `CommitAsync`가 파일을 바꾼 뒤 `DeleteUnneededCredential`이 이전 비밀번호를 제거합니다.

<a id="map-request"></a>

## `ManagerForm.HandleMapRelayAsync`

**목적.** EnhancedMap 패널의 동작을 받아 캐릭터 세션이나 로컬 서비스로 전달합니다.

**인수.** `payload`에는 동작과 관련 필드가 담기고, `requestedBy`는 Manager 창을 가리키며, `focusTimestamp`는 창이 포커스를 받은 시각입니다.

**결과.** 상태 요청에는 프로필 버전과 지도 상태를 반환합니다. `knownProfilesRevision`이 일치하면 프로필 목록이 `null`일 수 있으며, 패널은 현재 목록을 계속 사용합니다.

**내부 호출.** `RelayProfiles.LoadForDisplay`가 표시용 프로필을 읽고 `SaveAsync`가 변경을 저장합니다. `SendRelayAsync` 또는 `OfflineRelay(owner).Handle`이 동작을 전달하고 `AssembleRelayAsync`가 응답 페이지를 모읍니다.

<a id="map-state"></a>

## `MapRelaySession.Observe`

**목적.** 지도 상태를 같은 시점으로 고정해 여러 페이지를 차례대로 읽을 수 있게 합니다.

**인수.** `request`에는 선택 사항인 `ObservationId`와 참가자, 표식, 메시지, 경보의 개별 오프셋이 포함됩니다. 첫 페이지의 오프셋은 모두 0입니다.

**결과.** `SessionMapRelayReply`는 페이지, 관측 ID 및 전체 개수를 반환합니다. 후속 요청에 같은 ID를 사용하면 동일한 스냅샷을 읽습니다.

**내부 호출.** `sharedProxy.Snapshot` 또는 `BrokerSnapshot`이 원본 상태를 제공합니다. `Skip`과 `Take`가 각 오프셋을 기준으로 페이지의 네 부분을 선택합니다.

<a id="map-broker"></a>

## `SharedMapRelayBroker.RunAsync`

**목적.** 로컬 Manager와 Full Client가 함께 쓰는 EnhancedMap 연결을 유지합니다.

**인수.** `pipeName`은 로컬 파이프 이름이고, `stopping`은 서비스 취소, `idleTimeout`은 클라이언트가 없을 때의 대기 시간, `vaultFactory`는 자격 증명 저장소를 제공하는 함수입니다.

**결과.** 서비스를 중지하면 `Task`가 완료됩니다. 새 파이프의 첫 응답에는 전체 상태가 담깁니다. `AcceptUnchangedState`를 지원하는 클라이언트는 이후 명령 없는 요청에서 상태가 같으면 `State = null`을 받을 수 있습니다.

**내부 호출.** `ReadAsync<Request>`가 요청을 읽고 `MapRelaySession.Handle`이 명령을 전달합니다. `BrokerSnapshot`이 상태를 캡처하고 `WriteAsync<Response>`가 응답을 보냅니다.

<a id="map-frame"></a>

## `MapRelayReplyBudget.Fit`

**목적.** 다음 페이지를 읽을 위치를 보존하면서 EnhancedMap 페이지를 IPC 크기 한도에 맞춥니다.

**인수.** `reply`에는 EnhancedMap 상태가 있고 페이지 단위 읽기에는 `MapRelayPage`도 포함됩니다.

**결과.** 인코딩한 페이로드가 512 KiB 이내인 `SessionReply`를 반환합니다. 필요하면 페이지의 일부를 줄입니다. 최소 크기에서도 한도를 넘으면 `InvalidDataException`을 발생시키고 오프셋을 유지합니다.

**내부 호출.** `SessionProtocol.PrepareMapReply`가 직렬화와 크기 확인을 수행합니다. `MeasureFrameSize`가 축소할 부분을 정하는 데 사용됩니다. `WriteFrameAsync`는 준비된 바이트를 직접 응답이나 전송용 바깥 틀에서 재사용할 수 있습니다.
