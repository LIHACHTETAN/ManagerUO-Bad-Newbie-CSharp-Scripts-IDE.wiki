[Українська](Runtime-API-Usage) · [Русский](RU-Runtime-API-Usage) · [English](EN-Runtime-API-Usage) · [Deutsch](DE-Runtime-API-Usage) · [Français](FR-Runtime-API-Usage) · [Italiano](IT-Runtime-API-Usage) · [Español](ES-Runtime-API-Usage) · [繁體中文](ZH-TW-Runtime-API-Usage) · [日本語](JA-Runtime-API-Usage) · [한국어](KO-Runtime-API-Usage)

# Utilizzo pratico del runtime API

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [API](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes)

- [UO.ActivateHandle](IT-UO-Topic-client-ui#uo-activatehandle)
- [UO.Alarm](IT-UO-Topic-sound-visual-environment#uo-alarm)
- [UO.CancelTarget](IT-UO-Topic-targeting#uo-canceltarget)
- [UO.Cast](IT-UO-Topic-magic#uo-cast)
- [UO.ClientRequestObjectTarget](IT-UO-Topic-targeting#uo-clientrequestobjecttarget)
- [UO.ClientTargetResponse](IT-UO-Topic-targeting#uo-clienttargetresponse)
- [UO.Exists](IT-UO-Topic-items#uo-exists)
- [UO.FindAnyType](IT-UO-Topic-search#uo-findanytype)
- [UO.GetGumpCount](IT-UO-Topic-gumps#uo-getgumpcount)
- [UO.GetX](IT-UO-Topic-world-geometry#uo-getx)
- [UO.GetY](IT-UO-Topic-world-geometry#uo-gety)
- [UO.GetZ](IT-UO-Topic-world-geometry-Part-2#uo-getz)
- [UO.Hide](IT-UO-Topic-client-ui#uo-hide)
- [UO.Info](IT-UO-Topic-diagnostics-introspection#uo-info)
- [UO.InfoGump](IT-UO-Topic-diagnostics-introspection#uo-infogump)
- [UO.InfoGumps](IT-UO-Topic-diagnostics-introspection#uo-infogumps)
- [UO.Move](IT-UO-Topic-movement#uo-move)
- [UO.Print](IT-UO-Topic-client-ui#uo-print)
- [UO.SetMulPath](IT-UO-Topic-profiles-configuration#uo-setmulpath)
- [UO.SetShowZ](IT-UO-Topic-client-ui#uo-setshowz)
- [UO.ShutdownWindows](IT-UO-Topic-conversion-compatibility#uo-shutdownwindows)
- [UO.TargetToObject](IT-UO-Topic-targeting#uo-targettoobject)
- [UO.Timer](IT-UO-Topic-scripts-runtime#uo-timer)
- [UO.UseObject](IT-UO-Topic-items-Part-2#uo-useobject)
- [UO.UseSkill](IT-UO-Topic-skills#uo-useskill)
- [UO.WaitForClientTargetResponse](IT-UO-Topic-targeting#uo-waitforclienttargetresponse)
- [UO.WaitForTarget](IT-UO-Topic-targeting#uo-waitfortarget)
- [UO.WaitTargetObject](IT-UO-Topic-targeting#uo-waittargetobject)
- [UO.X](IT-UO-Topic-world-geometry-Part-2#uo-x)
- [UO.Y](IT-UO-Topic-world-geometry-Part-2#uo-y)
- [UO.Z](IT-UO-Topic-world-geometry-Part-2#uo-z)
<!-- GAMEPLAY-API -->

## Stato di esecuzione e impostazioni di gioco

- [UO.AutoloadFile](IT-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) — selezione del file iniziale.
- [UO.AutoBuyDelay](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) — ritardo degli acquisti automatici.
- [UO.AutoBuyEnabled](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) — acquisto automatico.
- [UO.AutoBuyLists](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) — elenchi di regole di acquisto.
- [UO.AutoBuyRules](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) — regole di acquisto.
- [UO.AutoCloseDoorDelayMs](IT-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) — ritardo di chiusura delle porte.
- [UO.AutoCloseDoors](IT-UO-Topic-gameplay-settings#uo-autoclosedoors) — chiusura delle porte dietro al giocatore.
- [UO.AutoLootBagSerial](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) — borsa di destinazione del bottino.
- [UO.AutoLootDelay](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) — ritardo di raccolta del bottino.
- [UO.AutoLootEnabled](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) — raccolta automatica del bottino.
- [UO.AutoLootFromGround](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) — raccolta da terra.
- [UO.AutoLootLists](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) — elenchi di regole del bottino.
- [UO.AutoLootRange](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) — raggio di raccolta.
- [UO.AutoLootRules](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) — regole del bottino.
- [UO.AutoNavigateAroundObstacles](IT-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) — aggiramento degli ostacoli per Step.
- [UO.AutoSellDelay](IT-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) — ritardo delle vendite automatiche.
- [UO.AutoSellEnabled](IT-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) — vendita automatica.
- [UO.AutoSellLists](IT-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) — elenchi di regole di vendita.
- [UO.AutoSellRules](IT-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) — regole di vendita.
- [UO.ObstacleLookAhead](IT-UO-Topic-gameplay-settings#uo-obstaclelookahead) — controllo anticipato del percorso.
- [UO.ObstacleScanDistance](IT-UO-Topic-gameplay-settings#uo-obstaclescandistance) — budget laterale di aggiramento.
- [UO.ViewRange](IT-UO-Topic-gameplay-settings#uo-viewrange) — distanza di visibilità richiesta.
- [UO.IgnoreDistanceCheck](IT-UO-Topic-gameplay-settings#uo-ignoredistancecheck) — esclusione del controllo locale della distanza.
- [UO.IgnoreStaminaCheck](IT-UO-Topic-gameplay-settings#uo-ignorestaminacheck) — esclusione della soglia locale di resistenza.
- [UO.KeepGumpOpen](IT-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) — mantenimento di una finestra di gioco aperta.
- [UO.CommandPrefix](IT-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) — prefisso dei comandi in chat.
- [UO.PauseScriptsOnDisconnect](IT-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) — pausa dopo la perdita di connessione.
- [UO.SingleProcedureExecution](IT-UO-Topic-gameplay-settings#uo-singleprocedureexecution) — ammissione di una sola procedura.
- [UO.SingleProcedurePerFile](IT-UO-Topic-gameplay-settings#uo-singleprocedureperfile) — esecuzione sequenziale delle procedure di un file.
