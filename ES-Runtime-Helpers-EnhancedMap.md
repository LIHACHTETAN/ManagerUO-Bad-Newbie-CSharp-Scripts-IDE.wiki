[Українська](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/Runtime-Helpers-EnhancedMap) · [English](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/EN-Runtime-Helpers-EnhancedMap) · [Deutsch](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/DE-Runtime-Helpers-EnhancedMap) · [Français](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/FR-Runtime-Helpers-EnhancedMap) · [Italiano](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/IT-Runtime-Helpers-EnhancedMap) · [Español](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/ES-Runtime-Helpers-EnhancedMap) · [繁體中文](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/ZH-TW-Runtime-Helpers-EnhancedMap) · [日本語](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/JA-Runtime-Helpers-EnhancedMap) · [한국어](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/KO-Runtime-Helpers-EnhancedMap) · [Русский](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/RU-Runtime-Helpers-EnhancedMap)

# Rutinas internas de Manager y EnhancedMap

Estas rutinas se ejecutan en Manager, Full Client y el servicio local del mapa. En los scripts .csx, usa los comandos públicos de UO. Durante la depuración, comprueba la acción, los argumentos y el resultado en cada nivel de la cadena de llamadas.

En el manual sin conexión, abre `Runtime-Call-Flow.md` para la cadena de llamadas y `Settings-Enhanced-Map.md` para los ajustes del mapa.

[Cómo leer la cadena de llamadas](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/ES-Runtime-Call-Flow)

<a id="map-profile-save"></a>

## `MapRelayProfileStore.SaveAsync`

**Propósito.** Guarda los perfiles de EnhancedMap, la selección del personaje y la contraseña editada en una sola escritura de los ajustes.

**Argumentos.** `owner` identifica el perfil del personaje, `expectedRevision` es la revisión abierta, `profiles` es la lista, `selected` el perfil elegido, `editedPassword` la nueva contraseña o `null` y `token` controla la cancelación.

**Resultado.** `Task<MapRelayProfilesSnapshot>` devuelve la nueva revisión, la selección y los perfiles sin la contraseña. Una entrada incorrecta, una revisión obsoleta o una cancelación antes de la escritura mantienen accesibles el perfil y la contraseña anteriores.

**Llamadas internas.** `Validate` y `EnhancedMapRelayProtocol.Login` validan los datos. `LockAsync` y `Read` comprueban la revisión. El almacén prepara la nueva contraseña, `CommitAsync` reemplaza el archivo y `DeleteUnneededCredential` elimina la contraseña anterior al final.

<a id="map-request"></a>

## `ManagerForm.HandleMapRelayAsync`

**Propósito.** Recibe una acción del panel EnhancedMap y la dirige a la sesión del personaje o al servicio local.

**Argumentos.** `payload` contiene la acción y sus campos, `requestedBy` identifica la ventana de Manager y `focusTimestamp` indica cuándo recibió el foco.

**Resultado.** Una solicitud de estado devuelve la revisión de los perfiles y el estado del mapa. Si `knownProfilesRevision` coincide, la lista de perfiles puede ser `null` y el panel reutiliza la lista actual.

**Llamadas internas.** `RelayProfiles.LoadForDisplay` lee los perfiles para mostrarlos. `SaveAsync` guarda la edición. `SendRelayAsync` u `OfflineRelay(owner).Handle` transmite la acción y `AssembleRelayAsync` reúne las páginas de respuesta.

<a id="map-state"></a>

## `MapRelaySession.Observe`

**Propósito.** Fija el estado del mapa para leer sus páginas en secuencia.

**Argumentos.** `request` incluye un `ObservationId` opcional y posiciones independientes para participantes, marcas, mensajes y alertas. La primera página empieza en 0 para todas las posiciones.

**Resultado.** `SessionMapRelayReply` devuelve la página, el identificador de observación y los totales. Las solicitudes posteriores usan ese identificador para leer la misma captura.

**Llamadas internas.** `sharedProxy.Snapshot` o `BrokerSnapshot` proporciona el estado de origen. `Skip` y `Take` seleccionan las cuatro secciones de la página a partir de sus posiciones.

<a id="map-broker"></a>

## `SharedMapRelayBroker.RunAsync`

**Propósito.** Mantiene la conexión EnhancedMap compartida por las instancias locales de Manager y Full Client.

**Argumentos.** `pipeName` identifica el canal local, `stopping` cancela el servicio, `idleTimeout` controla la espera sin clientes y `vaultFactory` proporciona el almacén de credenciales.

**Resultado.** La `Task` termina al detenerse el servicio. La primera respuesta en un canal nuevo incluye todo el estado. Un cliente con `AcceptUnchangedState` puede recibir `State = null` en una solicitud posterior sin comando si el estado anterior del canal coincide.

**Llamadas internas.** `ReadAsync<Request>` lee la solicitud, `MapRelaySession.Handle` despacha el comando, `BrokerSnapshot` captura el estado y `WriteAsync<Response>` envía la respuesta.

<a id="map-frame"></a>

## `MapRelayReplyBudget.Fit`

**Propósito.** Ajusta una página de EnhancedMap al límite de IPC y conserva las posiciones para continuar la lectura.

**Argumentos.** `reply` contiene el estado de EnhancedMap y, para una lectura por páginas, `MapRelayPage`.

**Resultado.** Devuelve un `SessionReply` con una carga codificada de hasta 512 KiB. Si es necesario, reduce secciones de la página. Cuando la página mínima sigue siendo demasiado grande, lanza `InvalidDataException` y las posiciones se conservan.

**Llamadas internas.** `SessionProtocol.PrepareMapReply` serializa y comprueba el tamaño. `MeasureFrameSize` ayuda a elegir qué sección reducir. `WriteFrameAsync` puede reutilizar los bytes preparados en la respuesta directa o en la envoltura de transporte.
