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
- [UO.BackNewbieAutoBuyDelay](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) — retraso de las compras automáticas.
- [UO.BackNewbieAutoBuyEnabled](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) — compra automática.
- [UO.BackNewbieAutoBuyLists](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) — listas de reglas de compra.
- [UO.BackNewbieAutoBuyRules](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) — reglas de compra.
- [UO.BackNewbieAutoCloseDoorDelayMs](ES-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) — retraso del cierre de puertas.
- [UO.BackNewbieAutoCloseDoors](ES-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) — cierre de puertas detrás del jugador.
- [UO.BackNewbieAutoLootBagSerial](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) — bolsa de destino del botín.
- [UO.BackNewbieAutoLootDelay](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) — retraso de recogida del botín.
- [UO.BackNewbieAutoLootEnabled](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) — recogida automática del botín.
- [UO.BackNewbieAutoLootFromGround](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) — recogida desde el suelo.
- [UO.BackNewbieAutoLootLists](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) — listas de reglas de botín.
- [UO.BackNewbieAutoLootRange](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) — radio de recogida.
- [UO.BackNewbieAutoLootRules](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) — reglas de botín.
- [UO.BackNewbieAutoNavigateAroundObstacles](ES-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) — evasión de obstáculos para Step.
- [UO.BackNewbieAutoSellDelay](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) — retraso de las ventas automáticas.
- [UO.BackNewbieAutoSellEnabled](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) — venta automática.
- [UO.BackNewbieAutoSellLists](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) — listas de reglas de venta.
- [UO.BackNewbieAutoSellRules](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) — reglas de venta.
- [UO.BackNewbieObstacleLookAhead](ES-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) — comprobación anticipada de la ruta.
- [UO.BackNewbieObstacleScanDistance](ES-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) — presupuesto lateral de desvío.
- [UO.BackNewbieViewRange](ES-UO-Topic-gameplay-settings#uobacknewbieviewrange) — alcance de visibilidad solicitado.
- [UO.IgnoreDistanceCheck](ES-UO-Topic-gameplay-settings#uoignoredistancecheck) — omisión del control local de distancia.
- [UO.IgnoreStaminaCheck](ES-UO-Topic-gameplay-settings#uoignorestaminacheck) — omisión del umbral local de resistencia.
- [UO.KeepGumpOpen](ES-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) — mantenimiento de una ventana de juego abierta.
- [UO.YokoAutoloadFile](ES-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) — selección del archivo de inicio.
- [UO.YokoCommandPrefix](ES-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) — prefijo de órdenes del chat.
- [UO.YokoPauseScriptsOnDisconnect](ES-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) — pausa tras perder la conexión.
- [UO.YokoSingleProcedureExecution](ES-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) — admisión de un solo procedimiento.
- [UO.YokoSingleProcedurePerFile](ES-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) — ejecución secuencial de procedimientos de un archivo.
