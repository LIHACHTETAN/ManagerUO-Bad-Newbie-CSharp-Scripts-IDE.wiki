[Українська](Runtime-API-Usage) · [Русский](RU-Runtime-API-Usage) · [English](EN-Runtime-API-Usage) · [Deutsch](DE-Runtime-API-Usage) · [Français](FR-Runtime-API-Usage) · [Italiano](IT-Runtime-API-Usage) · [Español](ES-Runtime-API-Usage) · [繁體中文](ZH-TW-Runtime-API-Usage) · [日本語](JA-Runtime-API-Usage) · [한국어](KO-Runtime-API-Usage)

# Utilizzo pratico del runtime API

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [API](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes)

- [UO.ActivateHandle](IT-UO-Topic-client-ui#uoactivatehandle)
- [UO.Alarm](IT-UO-Topic-sound-visual-environment#uoalarm)
- [UO.CancelTarget](IT-UO-Topic-targeting#uocanceltarget)
- [UO.Cast](IT-UO-Topic-magic#uocast-1)
- [UO.ClientRequestObjectTarget](IT-UO-Topic-targeting#uoclientrequestobjecttarget)
- [UO.ClientTargetResponse](IT-UO-Topic-targeting#uoclienttargetresponse)
- [UO.Exists](IT-UO-Topic-items#uoexists)
- [UO.FindAnyType](IT-UO-Topic-search#uofindanytype)
- [UO.GetGumpCount](IT-UO-Topic-gumps#uogetgumpcount)
- [UO.GetX](IT-UO-Topic-world-geometry#uogetx)
- [UO.GetY](IT-UO-Topic-world-geometry#uogety)
- [UO.GetZ](IT-UO-Topic-world-geometry-Part-2#uogetz)
- [UO.Hide](IT-UO-Topic-client-ui#uohide)
- [UO.Info](IT-UO-Topic-diagnostics-introspection#uoinfo)
- [UO.InfoGump](IT-UO-Topic-diagnostics-introspection#uoinfogump-1)
- [UO.InfoGumps](IT-UO-Topic-diagnostics-introspection#uoinfogumps)
- [UO.Move](IT-UO-Topic-movement#uomove)
- [UO.NewMoveXY](IT-UO-Topic-movement-Part-2#uonewmovexy)
- [UO.Print](IT-UO-Topic-client-ui#uoprint-1)
- [UO.SetMulPath](IT-UO-Topic-profiles-configuration#uosetmulpath)
- [UO.SetShowZ](IT-UO-Topic-client-ui#uosetshowz)
- [UO.ShutdownWindows](IT-UO-Topic-conversion-compatibility#uoshutdownwindows)
- [UO.TargetToObject](IT-UO-Topic-targeting#uotargettoobject)
- [UO.Timer](IT-UO-Topic-scripts-runtime#uotimer)
- [UO.UseObject](IT-UO-Topic-items-Part-2#uouseobject)
- [UO.UseSkill](IT-UO-Topic-skills#uouseskill-1)
- [UO.WaitForClientTargetResponse](IT-UO-Topic-targeting#uowaitforclienttargetresponse)
- [UO.WaitForTarget](IT-UO-Topic-targeting#uowaitfortarget)
- [UO.WaitTargetObject](IT-UO-Topic-targeting#uowaittargetobject-1)
- [UO.X](IT-UO-Topic-world-geometry-Part-2#uox)
- [UO.Y](IT-UO-Topic-world-geometry-Part-2#uoy)
- [UO.Z](IT-UO-Topic-world-geometry-Part-2#uoz)
<!-- GAMEPLAY-API -->

## Stato di esecuzione e impostazioni di gioco

- [UO.AutoloadFile](IT-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) — selezione del file iniziale.
- [UO.BackNewbieAutoBuyDelay](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) — ritardo degli acquisti automatici.
- [UO.BackNewbieAutoBuyEnabled](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) — acquisto automatico.
- [UO.BackNewbieAutoBuyLists](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) — elenchi di regole di acquisto.
- [UO.BackNewbieAutoBuyRules](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) — regole di acquisto.
- [UO.BackNewbieAutoCloseDoorDelayMs](IT-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) — ritardo di chiusura delle porte.
- [UO.BackNewbieAutoCloseDoors](IT-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) — chiusura delle porte dietro al giocatore.
- [UO.BackNewbieAutoLootBagSerial](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) — borsa di destinazione del bottino.
- [UO.BackNewbieAutoLootDelay](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) — ritardo di raccolta del bottino.
- [UO.BackNewbieAutoLootEnabled](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) — raccolta automatica del bottino.
- [UO.BackNewbieAutoLootFromGround](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) — raccolta da terra.
- [UO.BackNewbieAutoLootLists](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) — elenchi di regole del bottino.
- [UO.BackNewbieAutoLootRange](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) — raggio di raccolta.
- [UO.BackNewbieAutoLootRules](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) — regole del bottino.
- [UO.BackNewbieAutoNavigateAroundObstacles](IT-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) — aggiramento degli ostacoli per Step.
- [UO.BackNewbieAutoSellDelay](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) — ritardo delle vendite automatiche.
- [UO.BackNewbieAutoSellEnabled](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) — vendita automatica.
- [UO.BackNewbieAutoSellLists](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) — elenchi di regole di vendita.
- [UO.BackNewbieAutoSellRules](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) — regole di vendita.
- [UO.BackNewbieObstacleLookAhead](IT-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) — controllo anticipato del percorso.
- [UO.BackNewbieObstacleScanDistance](IT-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) — budget laterale di aggiramento.
- [UO.BackNewbieViewRange](IT-UO-Topic-gameplay-settings#uobacknewbieviewrange) — distanza di visibilità richiesta.
- [UO.IgnoreDistanceCheck](IT-UO-Topic-gameplay-settings#uoignoredistancecheck) — esclusione del controllo locale della distanza.
- [UO.IgnoreStaminaCheck](IT-UO-Topic-gameplay-settings#uoignorestaminacheck) — esclusione della soglia locale di resistenza.
- [UO.KeepGumpOpen](IT-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) — mantenimento di una finestra di gioco aperta.
- [UO.YokoAutoloadFile](IT-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) — selezione del file iniziale.
- [UO.YokoCommandPrefix](IT-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) — prefisso dei comandi in chat.
- [UO.YokoPauseScriptsOnDisconnect](IT-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) — pausa dopo la perdita di connessione.
- [UO.YokoSingleProcedureExecution](IT-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) — ammissione di una sola procedura.
- [UO.YokoSingleProcedurePerFile](IT-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) — esecuzione sequenziale delle procedure di un file.
