[Українська](Runtime-API-Usage) · [Русский](RU-Runtime-API-Usage) · [English](EN-Runtime-API-Usage) · [Deutsch](DE-Runtime-API-Usage) · [Français](FR-Runtime-API-Usage) · [Italiano](IT-Runtime-API-Usage) · [Español](ES-Runtime-API-Usage) · [繁體中文](ZH-TW-Runtime-API-Usage) · [日本語](JA-Runtime-API-Usage) · [한국어](KO-Runtime-API-Usage)

# Utilisation pratique du runtime API

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [API](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes)

- [UO.ActivateHandle](FR-UO-Topic-client-ui#uoactivatehandle)
- [UO.Alarm](FR-UO-Topic-sound-visual-environment#uoalarm)
- [UO.CancelTarget](FR-UO-Topic-targeting#uocanceltarget)
- [UO.Cast](FR-UO-Topic-magic#uocast-1)
- [UO.ClientRequestObjectTarget](FR-UO-Topic-targeting#uoclientrequestobjecttarget)
- [UO.ClientTargetResponse](FR-UO-Topic-targeting#uoclienttargetresponse)
- [UO.Exists](FR-UO-Topic-items#uoexists)
- [UO.FindAnyType](FR-UO-Topic-search#uofindanytype)
- [UO.GetGumpCount](FR-UO-Topic-gumps#uogetgumpcount)
- [UO.GetX](FR-UO-Topic-world-geometry#uogetx)
- [UO.GetY](FR-UO-Topic-world-geometry#uogety)
- [UO.GetZ](FR-UO-Topic-world-geometry-Part-2#uogetz)
- [UO.Hide](FR-UO-Topic-client-ui#uohide)
- [UO.Info](FR-UO-Topic-diagnostics-introspection#uoinfo)
- [UO.InfoGump](FR-UO-Topic-diagnostics-introspection#uoinfogump-1)
- [UO.InfoGumps](FR-UO-Topic-diagnostics-introspection#uoinfogumps)
- [UO.Move](FR-UO-Topic-movement#uomove)
- [UO.NewMoveXY](FR-UO-Topic-movement-Part-2#uonewmovexy)
- [UO.Print](FR-UO-Topic-client-ui#uoprint-1)
- [UO.SetMulPath](FR-UO-Topic-profiles-configuration#uosetmulpath)
- [UO.SetShowZ](FR-UO-Topic-client-ui#uosetshowz)
- [UO.ShutdownWindows](FR-UO-Topic-conversion-compatibility#uoshutdownwindows)
- [UO.TargetToObject](FR-UO-Topic-targeting#uotargettoobject)
- [UO.Timer](FR-UO-Topic-scripts-runtime#uotimer)
- [UO.UseObject](FR-UO-Topic-items-Part-2#uouseobject)
- [UO.UseSkill](FR-UO-Topic-skills#uouseskill-1)
- [UO.WaitForClientTargetResponse](FR-UO-Topic-targeting#uowaitforclienttargetresponse)
- [UO.WaitForTarget](FR-UO-Topic-targeting#uowaitfortarget)
- [UO.WaitTargetObject](FR-UO-Topic-targeting#uowaittargetobject-1)
- [UO.X](FR-UO-Topic-world-geometry-Part-2#uox)
- [UO.Y](FR-UO-Topic-world-geometry-Part-2#uoy)
- [UO.Z](FR-UO-Topic-world-geometry-Part-2#uoz)
<!-- GAMEPLAY-API -->

## État d’exécution et paramètres de jeu

- [UO.AutoloadFile](FR-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) — sélection du fichier de démarrage.
- [UO.BackNewbieAutoBuyDelay](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) — délai des achats automatiques.
- [UO.BackNewbieAutoBuyEnabled](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) — achat automatique.
- [UO.BackNewbieAutoBuyLists](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) — listes de règles d’achat.
- [UO.BackNewbieAutoBuyRules](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) — règles d’achat.
- [UO.BackNewbieAutoCloseDoorDelayMs](FR-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) — délai de fermeture des portes.
- [UO.BackNewbieAutoCloseDoors](FR-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) — fermeture des portes derrière le joueur.
- [UO.BackNewbieAutoLootBagSerial](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) — sac de destination du butin.
- [UO.BackNewbieAutoLootDelay](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) — délai de ramassage du butin.
- [UO.BackNewbieAutoLootEnabled](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) — ramassage automatique du butin.
- [UO.BackNewbieAutoLootFromGround](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) — ramassage au sol.
- [UO.BackNewbieAutoLootLists](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) — listes de règles de butin.
- [UO.BackNewbieAutoLootRange](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) — rayon de ramassage.
- [UO.BackNewbieAutoLootRules](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) — règles de butin.
- [UO.BackNewbieAutoNavigateAroundObstacles](FR-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) — évitement des obstacles pour Step.
- [UO.BackNewbieAutoSellDelay](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) — délai des ventes automatiques.
- [UO.BackNewbieAutoSellEnabled](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) — vente automatique.
- [UO.BackNewbieAutoSellLists](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) — listes de règles de vente.
- [UO.BackNewbieAutoSellRules](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) — règles de vente.
- [UO.BackNewbieObstacleLookAhead](FR-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) — anticipation du trajet.
- [UO.BackNewbieObstacleScanDistance](FR-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) — budget latéral de contournement.
- [UO.BackNewbieViewRange](FR-UO-Topic-gameplay-settings#uobacknewbieviewrange) — portée de visibilité demandée.
- [UO.IgnoreDistanceCheck](FR-UO-Topic-gameplay-settings#uoignoredistancecheck) — désactivation de la vérification locale de distance.
- [UO.IgnoreStaminaCheck](FR-UO-Topic-gameplay-settings#uoignorestaminacheck) — désactivation du seuil local d’endurance.
- [UO.KeepGumpOpen](FR-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) — maintien d’une fenêtre de jeu ouverte.
- [UO.YokoAutoloadFile](FR-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) — sélection du fichier de démarrage.
- [UO.YokoCommandPrefix](FR-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) — préfixe des commandes du chat.
- [UO.YokoPauseScriptsOnDisconnect](FR-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) — pause après une perte de connexion.
- [UO.YokoSingleProcedureExecution](FR-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) — admission d’une seule procédure.
- [UO.YokoSingleProcedurePerFile](FR-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) — exécution séquentielle des procédures d’un fichier.
