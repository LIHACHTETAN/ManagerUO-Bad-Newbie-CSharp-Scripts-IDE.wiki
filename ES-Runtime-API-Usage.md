[Українська](Runtime-API-Usage) · [Русский](RU-Runtime-API-Usage) · [English](EN-Runtime-API-Usage) · [Deutsch](DE-Runtime-API-Usage) · [Français](FR-Runtime-API-Usage) · [Italiano](IT-Runtime-API-Usage) · [Español](ES-Runtime-API-Usage) · [繁體中文](ZH-TW-Runtime-API-Usage) · [日本語](JA-Runtime-API-Usage) · [한국어](KO-Runtime-API-Usage)

# Uso práctico del tiempo de ejecución API

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [API](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes)

- [UO.ActivateHandle](ES-UO-Topic-client-ui#uo-activatehandle)
- [UO.Alarm](ES-UO-Topic-sound-visual-environment#uo-alarm)
- [UO.CancelTarget](ES-UO-Topic-targeting#uo-canceltarget)
- [UO.Cast](ES-UO-Topic-magic#uo-cast)
- [UO.ClientRequestObjectTarget](ES-UO-Topic-targeting#uo-clientrequestobjecttarget)
- [UO.ClientTargetResponse](ES-UO-Topic-targeting#uo-clienttargetresponse)
- [UO.Exists](ES-UO-Topic-items#uo-exists)
- [UO.FindAnyType](ES-UO-Topic-search#uo-findanytype)
- [UO.GetGumpCount](ES-UO-Topic-gumps#uo-getgumpcount)
- [UO.GetX](ES-UO-Topic-world-geometry#uo-getx)
- [UO.GetY](ES-UO-Topic-world-geometry#uo-gety)
- [UO.GetZ](ES-UO-Topic-world-geometry-Part-2#uo-getz)
- [UO.Hide](ES-UO-Topic-client-ui#uo-hide)
- [UO.Info](ES-UO-Topic-diagnostics-introspection#uo-info)
- [UO.InfoGump](ES-UO-Topic-diagnostics-introspection#uo-infogump)
- [UO.InfoGumps](ES-UO-Topic-diagnostics-introspection#uo-infogumps)
- [UO.Move](ES-UO-Topic-movement#uo-move)
- [UO.Print](ES-UO-Topic-client-ui#uo-print)
- [UO.SetMulPath](ES-UO-Topic-profiles-configuration#uo-setmulpath)
- [UO.SetShowZ](ES-UO-Topic-client-ui#uo-setshowz)
- [UO.ShutdownWindows](ES-UO-Topic-conversion-compatibility#uo-shutdownwindows)
- [UO.TargetToObject](ES-UO-Topic-targeting#uo-targettoobject)
- [UO.Timer](ES-UO-Topic-scripts-runtime#uo-timer)
- [UO.UseObject](ES-UO-Topic-items-Part-2#uo-useobject)
- [UO.UseSkill](ES-UO-Topic-skills#uo-useskill)
- [UO.WaitForClientTargetResponse](ES-UO-Topic-targeting#uo-waitforclienttargetresponse)
- [UO.WaitForTarget](ES-UO-Topic-targeting#uo-waitfortarget)
- [UO.WaitTargetObject](ES-UO-Topic-targeting#uo-waittargetobject)
- [UO.X](ES-UO-Topic-world-geometry-Part-2#uo-x)
- [UO.Y](ES-UO-Topic-world-geometry-Part-2#uo-y)
- [UO.Z](ES-UO-Topic-world-geometry-Part-2#uo-z)
<!-- GAMEPLAY-API -->

## Estado de ejecución y ajustes del juego

- [UO.AutoloadFile](ES-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) — selección del archivo de inicio.
- [UO.AutoBuyDelay](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) — retraso de las compras automáticas.
- [UO.AutoBuyEnabled](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) — compra automática.
- [UO.AutoBuyLists](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) — listas de reglas de compra.
- [UO.AutoBuyRules](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) — reglas de compra.
- [UO.AutoCloseDoorDelayMs](ES-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) — retraso del cierre de puertas.
- [UO.AutoCloseDoors](ES-UO-Topic-gameplay-settings#uo-autoclosedoors) — cierre de puertas detrás del jugador.
- [UO.AutoLootBagSerial](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) — bolsa de destino del botín.
- [UO.AutoLootDelay](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) — retraso de recogida del botín.
- [UO.AutoLootEnabled](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) — recogida automática del botín.
- [UO.AutoLootFromGround](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) — recogida desde el suelo.
- [UO.AutoLootLists](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) — listas de reglas de botín.
- [UO.AutoLootRange](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) — radio de recogida.
- [UO.AutoLootRules](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) — reglas de botín.
- [UO.AutoNavigateAroundObstacles](ES-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) — evasión de obstáculos para Step.
- [UO.AutoSellDelay](ES-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) — retraso de las ventas automáticas.
- [UO.AutoSellEnabled](ES-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) — venta automática.
- [UO.AutoSellLists](ES-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) — listas de reglas de venta.
- [UO.AutoSellRules](ES-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) — reglas de venta.
- [UO.ObstacleLookAhead](ES-UO-Topic-gameplay-settings#uo-obstaclelookahead) — comprobación anticipada de la ruta.
- [UO.ObstacleScanDistance](ES-UO-Topic-gameplay-settings#uo-obstaclescandistance) — presupuesto lateral de desvío.
- [UO.ViewRange](ES-UO-Topic-gameplay-settings#uo-viewrange) — alcance de visibilidad solicitado.
- [UO.IgnoreDistanceCheck](ES-UO-Topic-gameplay-settings#uo-ignoredistancecheck) — omisión del control local de distancia.
- [UO.IgnoreStaminaCheck](ES-UO-Topic-gameplay-settings#uo-ignorestaminacheck) — omisión del umbral local de resistencia.
- [UO.KeepGumpOpen](ES-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) — mantenimiento de una ventana de juego abierta.- [UO.CommandPrefix](ES-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) — prefijo de órdenes del chat.
- [UO.PauseScriptsOnDisconnect](ES-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) — pausa tras perder la conexión.
- [UO.SingleProcedureExecution](ES-UO-Topic-gameplay-settings#uo-singleprocedureexecution) — admisión de un solo procedimiento.
- [UO.SingleProcedurePerFile](ES-UO-Topic-gameplay-settings#uo-singleprocedureperfile) — ejecución secuencial de procedimientos de un archivo.
