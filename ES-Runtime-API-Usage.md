[Українська](Runtime-API-Usage) · [Русский](RU-Runtime-API-Usage) · [English](EN-Runtime-API-Usage) · [Deutsch](DE-Runtime-API-Usage) · [Français](FR-Runtime-API-Usage) · [Italiano](IT-Runtime-API-Usage) · [Español](ES-Runtime-API-Usage) · [繁體中文](ZH-TW-Runtime-API-Usage) · [日本語](JA-Runtime-API-Usage) · [한국어](KO-Runtime-API-Usage)

# Uso práctico del tiempo de ejecución API

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [API](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes)

- [UO.ActivateHandle](ES-UO-Topic-client-ui#uoactivatehandle)
- [UO.Alarm](ES-UO-Topic-sound-visual-environment#uoalarm)
- [UO.CancelTarget](ES-UO-Topic-targeting#uocanceltarget)
- [UO.Cast](ES-UO-Topic-magic#uocast-1)
- [UO.ClientRequestObjectTarget](ES-UO-Topic-targeting#uoclientrequestobjecttarget)
- [UO.ClientTargetResponse](ES-UO-Topic-targeting#uoclienttargetresponse)
- [UO.Exists](ES-UO-Topic-items#uoexists)
- [UO.FindAnyType](ES-UO-Topic-search#uofindanytype)
- [UO.GetGumpCount](ES-UO-Topic-gumps#uogetgumpcount)
- [UO.GetX](ES-UO-Topic-world-geometry#uogetx)
- [UO.GetY](ES-UO-Topic-world-geometry#uogety)
- [UO.GetZ](ES-UO-Topic-world-geometry-Part-2#uogetz)
- [UO.Hide](ES-UO-Topic-client-ui#uohide)
- [UO.Info](ES-UO-Topic-diagnostics-introspection#uoinfo)
- [UO.InfoGump](ES-UO-Topic-diagnostics-introspection#uoinfogump-1)
- [UO.InfoGumps](ES-UO-Topic-diagnostics-introspection#uoinfogumps)
- [UO.Move](ES-UO-Topic-movement#uomove)
- [UO.NewMoveXY](ES-UO-Topic-movement-Part-2#uonewmovexy)
- [UO.Print](ES-UO-Topic-client-ui#uoprint-1)
- [UO.SetMulPath](ES-UO-Topic-profiles-configuration#uosetmulpath)
- [UO.SetShowZ](ES-UO-Topic-client-ui#uosetshowz)
- [UO.ShutdownWindows](ES-UO-Topic-conversion-compatibility#uoshutdownwindows)
- [UO.TargetToObject](ES-UO-Topic-targeting#uotargettoobject)
- [UO.Timer](ES-UO-Topic-scripts-runtime#uotimer)
- [UO.UseObject](ES-UO-Topic-items-Part-2#uouseobject)
- [UO.UseSkill](ES-UO-Topic-skills#uouseskill-1)
- [UO.WaitForClientTargetResponse](ES-UO-Topic-targeting#uowaitforclienttargetresponse)
- [UO.WaitForTarget](ES-UO-Topic-targeting#uowaitfortarget)
- [UO.WaitTargetObject](ES-UO-Topic-targeting#uowaittargetobject-1)
- [UO.X](ES-UO-Topic-world-geometry-Part-2#uox)
- [UO.Y](ES-UO-Topic-world-geometry-Part-2#uoy)
- [UO.Z](ES-UO-Topic-world-geometry-Part-2#uoz)
<!-- GAMEPLAY-API -->

## Estado de ejecución y ajustes del juego

- [UO.AutoloadFile](ES-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) — selección del archivo de inicio.
- [UO.AutoBuyDelay](ES-UO-Topic-gameplay-settings-Part-2#uoautobuydelay) — retraso de las compras automáticas.
- [UO.AutoBuyEnabled](ES-UO-Topic-gameplay-settings-Part-2#uoautobuyenabled) — compra automática.
- [UO.AutoBuyLists](ES-UO-Topic-gameplay-settings-Part-2#uoautobuylists) — listas de reglas de compra.
- [UO.AutoBuyRules](ES-UO-Topic-gameplay-settings-Part-2#uoautobuyrules) — reglas de compra.
- [UO.AutoCloseDoorDelayMs](ES-UO-Topic-gameplay-settings#uoautoclosedoordelayms) — retraso del cierre de puertas.
- [UO.AutoCloseDoors](ES-UO-Topic-gameplay-settings#uoautoclosedoors) — cierre de puertas detrás del jugador.
- [UO.AutoLootBagSerial](ES-UO-Topic-gameplay-settings-Part-2#uoautolootbagserial) — bolsa de destino del botín.
- [UO.AutoLootDelay](ES-UO-Topic-gameplay-settings-Part-2#uoautolootdelay) — retraso de recogida del botín.
- [UO.AutoLootEnabled](ES-UO-Topic-gameplay-settings-Part-2#uoautolootenabled) — recogida automática del botín.
- [UO.AutoLootFromGround](ES-UO-Topic-gameplay-settings-Part-2#uoautolootfromground) — recogida desde el suelo.
- [UO.AutoLootLists](ES-UO-Topic-gameplay-settings-Part-2#uoautolootlists) — listas de reglas de botín.
- [UO.AutoLootRange](ES-UO-Topic-gameplay-settings-Part-2#uoautolootrange) — radio de recogida.
- [UO.AutoLootRules](ES-UO-Topic-gameplay-settings-Part-2#uoautolootrules) — reglas de botín.
- [UO.AutoNavigateAroundObstacles](ES-UO-Topic-gameplay-settings#uoautonavigatearoundobstacles) — evasión de obstáculos para Step.
- [UO.AutoSellDelay](ES-UO-Topic-gameplay-settings-Part-2#uoautoselldelay) — retraso de las ventas automáticas.
- [UO.AutoSellEnabled](ES-UO-Topic-gameplay-settings-Part-2#uoautosellenabled) — venta automática.
- [UO.AutoSellLists](ES-UO-Topic-gameplay-settings-Part-2#uoautoselllists) — listas de reglas de venta.
- [UO.AutoSellRules](ES-UO-Topic-gameplay-settings-Part-2#uoautosellrules) — reglas de venta.
- [UO.ObstacleLookAhead](ES-UO-Topic-gameplay-settings#uoobstaclelookahead) — comprobación anticipada de la ruta.
- [UO.ObstacleScanDistance](ES-UO-Topic-gameplay-settings#uoobstaclescandistance) — presupuesto lateral de desvío.
- [UO.ViewRange](ES-UO-Topic-gameplay-settings#uoviewrange) — alcance de visibilidad solicitado.
- [UO.IgnoreDistanceCheck](ES-UO-Topic-gameplay-settings#uoignoredistancecheck) — omisión del control local de distancia.
- [UO.IgnoreStaminaCheck](ES-UO-Topic-gameplay-settings#uoignorestaminacheck) — omisión del umbral local de resistencia.
- [UO.KeepGumpOpen](ES-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) — mantenimiento de una ventana de juego abierta.
- [UO.YokoAutoloadFile](ES-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) — selección del archivo de inicio.
- [UO.YokoCommandPrefix](ES-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) — prefijo de órdenes del chat.
- [UO.YokoPauseScriptsOnDisconnect](ES-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) — pausa tras perder la conexión.
- [UO.YokoSingleProcedureExecution](ES-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) — admisión de un solo procedimiento.
- [UO.YokoSingleProcedurePerFile](ES-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) — ejecución secuencial de procedimientos de un archivo.
