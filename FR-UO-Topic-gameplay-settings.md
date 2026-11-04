[Українська](UO-Topic-gameplay-settings) · [English](EN-UO-Topic-gameplay-settings) · [Русский](RU-UO-Topic-gameplay-settings) · [Deutsch](DE-UO-Topic-gameplay-settings) · [Français](FR-UO-Topic-gameplay-settings) · [Italiano](IT-UO-Topic-gameplay-settings) · [Español](ES-UO-Topic-gameplay-settings) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings) · [日本語](JA-UO-Topic-gameplay-settings) · [한국어](KO-UO-Topic-gameplay-settings)

# État d’exécution et paramètres de jeu — 1

[Home](FR-Home) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings)

[1](FR-UO-Topic-gameplay-settings) · [2](FR-UO-Topic-gameplay-settings-Part-2) · [3](FR-UO-Topic-gameplay-settings-Part-3)

- [UO.BackNewbieAutoCloseDoorDelayMs](#uobacknewbieautoclosedoordelayms) — délai de fermeture des portes.
- [UO.BackNewbieAutoCloseDoors](#uobacknewbieautoclosedoors) — fermeture des portes derrière le joueur.
- [UO.BackNewbieAutoNavigateAroundObstacles](#uobacknewbieautonavigatearoundobstacles) — évitement des obstacles pour Step.
- [UO.BackNewbieObstacleLookAhead](#uobacknewbieobstaclelookahead) — anticipation du trajet.
- [UO.BackNewbieObstacleScanDistance](#uobacknewbieobstaclescandistance) — budget latéral de contournement.
- [UO.BackNewbieViewRange](#uobacknewbieviewrange) — portée de visibilité demandée.
- [UO.IgnoreDistanceCheck](#uoignoredistancecheck) — désactivation de la vérification locale de distance.
- [UO.IgnoreStaminaCheck](#uoignorestaminacheck) — désactivation du seuil local d’endurance.
- [UO.YokoPauseScriptsOnDisconnect](#uoyokopausescriptsondisconnect) — pause après une perte de connexion.
- [UO.YokoSingleProcedureExecution](#uoyokosingleprocedureexecution) — admission d’une seule procédure.
- [UO.YokoSingleProcedurePerFile](#uoyokosingleprocedureperfile) — exécution séquentielle des procédures d’un fichier.

---

<a name="uo-backnewbieautoclosedoordelayms"></a>
## UO.BackNewbieAutoCloseDoorDelayMs

[Українська](UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [English](EN-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [Русский](RU-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [Deutsch](DE-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [Français](FR-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [Italiano](IT-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [Español](ES-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [日本語](JA-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [한국어](KO-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms)

<a name="uo-backnewbieautoclosedoordelayms-signatures"></a>
### Signatures C#

```csharp
int UO.BackNewbieAutoCloseDoorDelayMs();
void UO.BackNewbieAutoCloseDoorDelayMs(int value);
```

<a name="uo-backnewbieautoclosedoordelayms-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — délai de fermeture des portes.

<a name="uo-backnewbieautoclosedoordelayms-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `int` | délai de fermeture des portes. millisecondes. La valeur est bornée à 0…5000. |

Aucun paramètre. → getter.

<a name="uo-backnewbieautoclosedoordelayms-returns"></a>
### Valeur renvoyée

`int` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `0`.

<a name="uo-backnewbieautoclosedoordelayms-ownership"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="uo-backnewbieautoclosedoordelayms-behavior"></a>
### Comportement réel

Le contrôleur mémorise une porte traversée et les réglages de son propriétaire. Il ferme seulement une porte observée ouverte depuis une position accessible. Stop annule les actions en attente ; le délai ne change aucune règle du serveur.

`InjectionRuntimeState.AutoCloseDoorDelayMs → PendingAutoCloseDoor owner → PlayerMobile.TryCloseTrackedDoor`.

<a name="uo-backnewbieautoclosedoordelayms-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
int current = UO.BackNewbieAutoCloseDoorDelayMs();
UO.Print("BackNewbieAutoCloseDoorDelayMs: " + current);
```

```csharp
UO.BackNewbieAutoCloseDoorDelayMs(7000);
int applied = UO.BackNewbieAutoCloseDoorDelayMs();
UO.Print("Clamped delay: " + applied);
```

<a name="uo-backnewbieautoclosedoordelayms-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,BackNewbieAutoCloseDoorDelayMs
,BackNewbieAutoCloseDoorDelayMs 250
```

<a name="uo-backnewbieautoclosedoordelayms-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.BackNewbieAutoCloseDoors](FR-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors)

---

<a name="uo-backnewbieautoclosedoors"></a>
## UO.BackNewbieAutoCloseDoors

[Українська](UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [English](EN-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [Русский](RU-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [Deutsch](DE-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [Français](FR-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [Italiano](IT-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [Español](ES-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [日本語](JA-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [한국어](KO-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors)

<a name="uo-backnewbieautoclosedoors-signatures"></a>
### Signatures C#

```csharp
bool UO.BackNewbieAutoCloseDoors();
void UO.BackNewbieAutoCloseDoors(bool value);
```

<a name="uo-backnewbieautoclosedoors-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — fermeture des portes derrière le joueur.

<a name="uo-backnewbieautoclosedoors-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `bool` | `true` active la politique indiquée ; `false` la désactive. |

Aucun paramètre. → getter.

<a name="uo-backnewbieautoclosedoors-returns"></a>
### Valeur renvoyée

`bool` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `false`.

<a name="uo-backnewbieautoclosedoors-ownership"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="uo-backnewbieautoclosedoors-behavior"></a>
### Comportement réel

Le contrôleur mémorise une porte traversée et les réglages de son propriétaire. Il ferme seulement une porte observée ouverte depuis une position accessible. Stop annule les actions en attente ; le délai ne change aucune règle du serveur.

`PlayerMobile.TrackDoorForAutoClose / UpdateTrackedDoorMovement / TryCloseTrackedDoor`.

<a name="uo-backnewbieautoclosedoors-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
bool current = UO.BackNewbieAutoCloseDoors();
UO.Print("BackNewbieAutoCloseDoors: " + current);
```

```csharp
UO.BackNewbieAutoCloseDoors(true);
UO.BackNewbieAutoCloseDoorDelayMs(250);
UO.Print("Doors close behind this script after " + UO.BackNewbieAutoCloseDoorDelayMs() + " ms.");
```

<a name="uo-backnewbieautoclosedoors-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,BackNewbieAutoCloseDoors
,BackNewbieAutoCloseDoors true
```

<a name="uo-backnewbieautoclosedoors-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.BackNewbieAutoCloseDoorDelayMs](FR-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms)

---

<a name="uo-backnewbieautonavigatearoundobstacles"></a>
## UO.BackNewbieAutoNavigateAroundObstacles

[Українська](UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [English](EN-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [Русский](RU-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [Deutsch](DE-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [Français](FR-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [Italiano](IT-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [Español](ES-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [日本語](JA-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [한국어](KO-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles)

<a name="uo-backnewbieautonavigatearoundobstacles-signatures"></a>
### Signatures C#

```csharp
bool UO.BackNewbieAutoNavigateAroundObstacles();
void UO.BackNewbieAutoNavigateAroundObstacles(bool value);
```

<a name="uo-backnewbieautonavigatearoundobstacles-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — évitement des obstacles pour Step.

<a name="uo-backnewbieautonavigatearoundobstacles-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `bool` | `true` active la politique indiquée ; `false` la désactive. |

Aucun paramètre. → getter.

<a name="uo-backnewbieautonavigatearoundobstacles-returns"></a>
### Valeur renvoyée

`bool` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `false`.

<a name="uo-backnewbieautonavigatearoundobstacles-ownership"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="uo-backnewbieautonavigatearoundobstacles-behavior"></a>
### Comportement réel

Les commandes Step utilisent le planificateur local de contournement borné. La recherche progresse par petites tranches ; un budget 0 désactive les détours. La prochaine case reste vérifiée même avec une anticipation 0. Les routes MoveTo ont leurs propres paramètres explicites.

`ClassicUOInjectionApiBridge.SelectScriptStep → BackNewbieObstaclePlanner.BeginAhead / Advance`.

<a name="uo-backnewbieautonavigatearoundobstacles-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
bool current = UO.BackNewbieAutoNavigateAroundObstacles();
UO.Print("BackNewbieAutoNavigateAroundObstacles: " + current);
```

```csharp
UO.BackNewbieAutoNavigateAroundObstacles(true);
UO.BackNewbieObstacleScanDistance(3);
UO.BackNewbieObstacleLookAhead(4);
UO.Print("Step result: " + UO.Step(0, false));
```

<a name="uo-backnewbieautonavigatearoundobstacles-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,BackNewbieAutoNavigateAroundObstacles
,BackNewbieAutoNavigateAroundObstacles true
```

<a name="uo-backnewbieautonavigatearoundobstacles-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.BackNewbieObstacleScanDistance](FR-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [UO.BackNewbieObstacleLookAhead](FR-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead)

---

<a name="uo-backnewbieobstaclelookahead"></a>
## UO.BackNewbieObstacleLookAhead

[Українська](UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [English](EN-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [Русский](RU-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [Deutsch](DE-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [Français](FR-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [Italiano](IT-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [Español](ES-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [日本語](JA-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [한국어](KO-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead)

<a name="uo-backnewbieobstaclelookahead-signatures"></a>
### Signatures C#

```csharp
int UO.BackNewbieObstacleLookAhead();
void UO.BackNewbieObstacleLookAhead(int value);
```

<a name="uo-backnewbieobstaclelookahead-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — anticipation du trajet.

<a name="uo-backnewbieobstaclelookahead-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `int` | anticipation du trajet. cases du monde. La valeur est bornée à 0…5. |

Aucun paramètre. → getter.

<a name="uo-backnewbieobstaclelookahead-returns"></a>
### Valeur renvoyée

`int` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `3`.

<a name="uo-backnewbieobstaclelookahead-ownership"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="uo-backnewbieobstaclelookahead-behavior"></a>
### Comportement réel

Les commandes Step utilisent le planificateur local de contournement borné. La recherche progresse par petites tranches ; un budget 0 désactive les détours. La prochaine case reste vérifiée même avec une anticipation 0. Les routes MoveTo ont leurs propres paramètres explicites.

`InjectionRuntimeState.ObstacleLookAhead → BackNewbieNavigationRoute.IsClearAhead`.

<a name="uo-backnewbieobstaclelookahead-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
int current = UO.BackNewbieObstacleLookAhead();
UO.Print("BackNewbieObstacleLookAhead: " + current);
```

```csharp
UO.BackNewbieAutoNavigateAroundObstacles(true);
UO.BackNewbieObstacleLookAhead(5);
UO.Print("Look-ahead: " + UO.BackNewbieObstacleLookAhead());
UO.Print("Step result: " + UO.Step(2, false));
```

<a name="uo-backnewbieobstaclelookahead-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,BackNewbieObstacleLookAhead
,BackNewbieObstacleLookAhead 5
```

<a name="uo-backnewbieobstaclelookahead-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.BackNewbieAutoNavigateAroundObstacles](FR-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [UO.BackNewbieObstacleScanDistance](FR-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance)

---

<a name="uo-backnewbieobstaclescandistance"></a>
## UO.BackNewbieObstacleScanDistance

[Українська](UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [English](EN-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [Русский](RU-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [Deutsch](DE-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [Français](FR-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [Italiano](IT-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [Español](ES-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [日本語](JA-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [한국어](KO-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance)

<a name="uo-backnewbieobstaclescandistance-signatures"></a>
### Signatures C#

```csharp
int UO.BackNewbieObstacleScanDistance();
void UO.BackNewbieObstacleScanDistance(int value);
```

<a name="uo-backnewbieobstaclescandistance-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — budget latéral de contournement.

<a name="uo-backnewbieobstaclescandistance-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `int` | budget latéral de contournement. cases du monde. La valeur est bornée à 0…5. |

Aucun paramètre. → getter.

<a name="uo-backnewbieobstaclescandistance-returns"></a>
### Valeur renvoyée

`int` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `2`.

<a name="uo-backnewbieobstaclescandistance-ownership"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="uo-backnewbieobstaclescandistance-behavior"></a>
### Comportement réel

Les commandes Step utilisent le planificateur local de contournement borné. La recherche progresse par petites tranches ; un budget 0 désactive les détours. La prochaine case reste vérifiée même avec une anticipation 0. Les routes MoveTo ont leurs propres paramètres explicites.

`InjectionRuntimeState.ObstacleScanDistance → bounded Step detour planner`.

<a name="uo-backnewbieobstaclescandistance-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
int current = UO.BackNewbieObstacleScanDistance();
UO.Print("BackNewbieObstacleScanDistance: " + current);
```

```csharp
UO.BackNewbieAutoNavigateAroundObstacles(true);
UO.BackNewbieObstacleScanDistance(0);
UO.Print("No detour search: " + UO.BackNewbieObstacleScanDistance());
UO.BackNewbieObstacleScanDistance(3);
UO.Print("Lateral budget: " + UO.BackNewbieObstacleScanDistance());
```

<a name="uo-backnewbieobstaclescandistance-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,BackNewbieObstacleScanDistance
,BackNewbieObstacleScanDistance 3
```

<a name="uo-backnewbieobstaclescandistance-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.BackNewbieAutoNavigateAroundObstacles](FR-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [UO.BackNewbieObstacleLookAhead](FR-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead)

---

<a name="uo-backnewbieviewrange"></a>
## UO.BackNewbieViewRange

[Українська](UO-Topic-gameplay-settings#uobacknewbieviewrange) · [English](EN-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [Русский](RU-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [Deutsch](DE-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [Français](FR-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [Italiano](IT-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [Español](ES-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [日本語](JA-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [한국어](KO-UO-Topic-gameplay-settings#uobacknewbieviewrange)

<a name="uo-backnewbieviewrange-signatures"></a>
### Signatures C#

```csharp
int UO.BackNewbieViewRange();
void UO.BackNewbieViewRange(int value);
```

<a name="uo-backnewbieviewrange-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — portée de visibilité demandée.

<a name="uo-backnewbieviewrange-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `int` | portée de visibilité demandée. cases du monde. La valeur est bornée à 5…24. |

Aucun paramètre. → getter.

<a name="uo-backnewbieviewrange-returns"></a>
### Valeur renvoyée

`int` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `18`.

<a name="uo-backnewbieviewrange-ownership"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="uo-backnewbieviewrange-behavior"></a>
### Comportement réel

Le client envoie une demande de portée `0xC8` : le maximum entre interface, scripts actifs et portée explicitement réglée dans le chat. La fin d’un propriétaire libère sa demande. La réponse du serveur borne les objets conservés sans modifier les valeurs demandées. `FindDistance` reste distinct.

`YokoGameplayContexts.RefreshSessionViewRange → Send_ClientViewRange (0xC8) → World.EffectiveObjectViewRange`.

<a name="uo-backnewbieviewrange-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
int current = UO.BackNewbieViewRange();
UO.Print("BackNewbieViewRange: " + current);
```

```csharp
UO.FindDistance(7);
UO.BackNewbieViewRange(22);
UO.Print("Visibility: " + UO.BackNewbieViewRange());
UO.Print("Find distance is separate: " + UO.FindDistance());
UO.Wait(2500);
```

<a name="uo-backnewbieviewrange-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,BackNewbieViewRange
,BackNewbieViewRange 22
```

<a name="uo-backnewbieviewrange-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings)

---

<a name="uo-ignoredistancecheck"></a>
## UO.IgnoreDistanceCheck

[Українська](UO-Topic-gameplay-settings#uoignoredistancecheck) · [English](EN-UO-Topic-gameplay-settings#uoignoredistancecheck) · [Русский](RU-UO-Topic-gameplay-settings#uoignoredistancecheck) · [Deutsch](DE-UO-Topic-gameplay-settings#uoignoredistancecheck) · [Français](FR-UO-Topic-gameplay-settings#uoignoredistancecheck) · [Italiano](IT-UO-Topic-gameplay-settings#uoignoredistancecheck) · [Español](ES-UO-Topic-gameplay-settings#uoignoredistancecheck) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoignoredistancecheck) · [日本語](JA-UO-Topic-gameplay-settings#uoignoredistancecheck) · [한국어](KO-UO-Topic-gameplay-settings#uoignoredistancecheck)

<a name="uo-ignoredistancecheck-signatures"></a>
### Signatures C#

```csharp
bool UO.IgnoreDistanceCheck();
void UO.IgnoreDistanceCheck(bool value);
```

<a name="uo-ignoredistancecheck-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — désactivation de la vérification locale de distance.

<a name="uo-ignoredistancecheck-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `bool` | `true` active la politique indiquée ; `false` la désactive. |

Aucun paramètre. → getter.

<a name="uo-ignoredistancecheck-returns"></a>
### Valeur renvoyée

`bool` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `false`.

<a name="uo-ignoredistancecheck-ownership"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="uo-ignoredistancecheck-behavior"></a>
### Comportement réel

Le drapeau ignore les vérifications locales de distance correspondantes pour le ramassage, le glisser et Follow. Il ne charge aucun objet inconnu ; `DropCheckCoord` et les vérifications du serveur restent actifs.

`InjectionRuntimeState.IgnoreDistanceCheck → GameActions.PickUp / NativeFollowController`.

<a name="uo-ignoredistancecheck-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
bool current = UO.IgnoreDistanceCheck();
UO.Print("IgnoreDistanceCheck: " + current);
```

```csharp
bool previous = UO.IgnoreDistanceCheck();
UO.IgnoreDistanceCheck(true);
UO.Print("Local distance override: " + UO.IgnoreDistanceCheck());
UO.IgnoreDistanceCheck(previous);
```

<a name="uo-ignoredistancecheck-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,IgnoreDistanceCheck
,IgnoreDistanceCheck true
```

<a name="uo-ignoredistancecheck-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings)

---

<a name="uo-ignorestaminacheck"></a>
## UO.IgnoreStaminaCheck

[Українська](UO-Topic-gameplay-settings#uoignorestaminacheck) · [English](EN-UO-Topic-gameplay-settings#uoignorestaminacheck) · [Русский](RU-UO-Topic-gameplay-settings#uoignorestaminacheck) · [Deutsch](DE-UO-Topic-gameplay-settings#uoignorestaminacheck) · [Français](FR-UO-Topic-gameplay-settings#uoignorestaminacheck) · [Italiano](IT-UO-Topic-gameplay-settings#uoignorestaminacheck) · [Español](ES-UO-Topic-gameplay-settings#uoignorestaminacheck) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoignorestaminacheck) · [日本語](JA-UO-Topic-gameplay-settings#uoignorestaminacheck) · [한국어](KO-UO-Topic-gameplay-settings#uoignorestaminacheck)

<a name="uo-ignorestaminacheck-signatures"></a>
### Signatures C#

```csharp
bool UO.IgnoreStaminaCheck();
void UO.IgnoreStaminaCheck(bool value);
```

<a name="uo-ignorestaminacheck-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — désactivation du seuil local d’endurance.

<a name="uo-ignorestaminacheck-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `bool` | `true` active la politique indiquée ; `false` la désactive. |

Aucun paramètre. → getter.

<a name="uo-ignorestaminacheck-returns"></a>
### Valeur renvoyée

`bool` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `true`.

<a name="uo-ignorestaminacheck-ownership"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="uo-ignorestaminacheck-behavior"></a>
### Comportement réel

Pour cette exécution, true fixe `moveCheckStamina=0`, false fixe 1. Le passage entre personnages utilise le seuil distinct `moveThroughNPC`, que GUI IgnoreStamina ne remplace pas. Le serveur peut refuser le mouvement.

`InjectionRuntimeState.MoveCheckStamina → ScriptGameActionContext → PlayerMobile.Walk / Pathfinder`.

<a name="uo-ignorestaminacheck-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
bool current = UO.IgnoreStaminaCheck();
UO.Print("IgnoreStaminaCheck: " + current);
```

```csharp
UO.IgnoreStaminaCheck(true);
UO.moveThroughNPC(1000);
UO.Print("Ignore stamina: " + UO.IgnoreStaminaCheck());
UO.Print("NPC threshold: " + UO.moveThroughNPC());
```

<a name="uo-ignorestaminacheck-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,IgnoreStaminaCheck
,IgnoreStaminaCheck false
```

<a name="uo-ignorestaminacheck-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings)

---

<a name="uo-yokopausescriptsondisconnect"></a>
## UO.YokoPauseScriptsOnDisconnect

[Українська](UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [English](EN-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [Русский](RU-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [Deutsch](DE-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [Français](FR-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [Italiano](IT-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [Español](ES-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [日本語](JA-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [한국어](KO-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect)

<a name="uo-yokopausescriptsondisconnect-signatures"></a>
### Signatures C#

```csharp
bool UO.YokoPauseScriptsOnDisconnect();
void UO.YokoPauseScriptsOnDisconnect(bool value);
```

<a name="uo-yokopausescriptsondisconnect-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — pause après une perte de connexion.

<a name="uo-yokopausescriptsondisconnect-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `bool` | `true` active la politique indiquée ; `false` la désactive. |

Aucun paramètre. → getter.

<a name="uo-yokopausescriptsondisconnect-returns"></a>
### Valeur renvoyée

`bool` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `false`.

<a name="uo-yokopausescriptsondisconnect-ownership"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="uo-yokopausescriptsondisconnect-behavior"></a>
### Comportement réel

Après une perte de connexion, les points de contrôle mettent cette exécution en pause uniquement avec true. false par défaut autorise des commandes de connexion indépendantes. Le propriétaire d’un Disconnect explicite peut atteindre son Connect suivant.

`YokoRunningScript.ExecutionState → ApplyDisconnectPauseState → cooperative checkpoints`.

<a name="uo-yokopausescriptsondisconnect-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
bool current = UO.YokoPauseScriptsOnDisconnect();
UO.Print("YokoPauseScriptsOnDisconnect: " + current);
```

```csharp
UO.YokoPauseScriptsOnDisconnect(false);
UO.Print("This run may issue connection commands while offline.");
UO.Print("Pause policy: " + UO.YokoPauseScriptsOnDisconnect());
```

<a name="uo-yokopausescriptsondisconnect-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,YokoPauseScriptsOnDisconnect
,YokoPauseScriptsOnDisconnect false
```

<a name="uo-yokopausescriptsondisconnect-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings)

---

<a name="uo-yokosingleprocedureexecution"></a>
## UO.YokoSingleProcedureExecution

[Українська](UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [English](EN-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [Русский](RU-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [Deutsch](DE-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [Français](FR-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [Italiano](IT-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [Español](ES-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [日本語](JA-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [한국어](KO-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution)

<a name="uo-yokosingleprocedureexecution-signatures"></a>
### Signatures C#

```csharp
bool UO.YokoSingleProcedureExecution();
void UO.YokoSingleProcedureExecution(bool value);
```

<a name="uo-yokosingleprocedureexecution-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — admission d’une seule procédure.

<a name="uo-yokosingleprocedureexecution-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `bool` | `true` active la politique indiquée ; `false` la désactive. |

Aucun paramètre. → getter.

<a name="uo-yokosingleprocedureexecution-returns"></a>
### Valeur renvoyée

`bool` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `false`.

<a name="uo-yokosingleprocedureexecution-ownership"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="uo-yokosingleprocedureexecution-behavior"></a>
### Comportement réel

Le gestionnaire contrôle les nouvelles demandes de procédures. true refuse l’admission si une autre procédure s’exécute, est en pause ou s’arrête ; les exécutions existantes ne sont pas terminées.

`ProcedureLaunchRequest.ExecutionState → RejectOverlappingProcedure / TryAddRunning`.

<a name="uo-yokosingleprocedureexecution-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
bool current = UO.YokoSingleProcedureExecution();
UO.Print("YokoSingleProcedureExecution: " + current);
```

```csharp
UO.YokoSingleProcedureExecution(true);
int Square(int value) => value * value;
UO.Print("Ordinary C# call: " + Square(7));
UO.Print("Launch policy: " + UO.YokoSingleProcedureExecution());
```

<a name="uo-yokosingleprocedureexecution-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,YokoSingleProcedureExecution
,YokoSingleProcedureExecution true
```

<a name="uo-yokosingleprocedureexecution-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings)

---

<a name="uo-yokosingleprocedureperfile"></a>
## UO.YokoSingleProcedurePerFile

[Українська](UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [English](EN-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [Русский](RU-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [Deutsch](DE-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [Français](FR-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [Italiano](IT-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [Español](ES-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [日本語](JA-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [한국어](KO-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile)

<a name="uo-yokosingleprocedureperfile-signatures"></a>
### Signatures C#

```csharp
bool UO.YokoSingleProcedurePerFile();
void UO.YokoSingleProcedurePerFile(bool value);
```

<a name="uo-yokosingleprocedureperfile-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — exécution séquentielle des procédures d’un fichier.

<a name="uo-yokosingleprocedureperfile-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `bool` | `true` active la politique indiquée ; `false` la désactive. |

Aucun paramètre. → getter.

<a name="uo-yokosingleprocedureperfile-returns"></a>
### Valeur renvoyée

`bool` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `false`.

<a name="uo-yokosingleprocedureperfile-ownership"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="uo-yokosingleprocedureperfile-behavior"></a>
### Comportement réel

Les procédures gérées d’un même fichier utilisent une file d’admission annulable. L’attente ne bloque pas le thread du jeu. Les appels directs ordinaires de méthodes C# gardent leur sens habituel.

`ClassicUOInjectionApiBridge.AcquireProcedureAsync → CSharpProcedureGate`.

<a name="uo-yokosingleprocedureperfile-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
bool current = UO.YokoSingleProcedurePerFile();
UO.Print("YokoSingleProcedurePerFile: " + current);
```

```csharp
UO.YokoSingleProcedurePerFile(true);
bool serialWorkers = UO.YokoSingleProcedurePerFile();
UO.Print("Managed file procedures are serial: " + serialWorkers);
```

<a name="uo-yokosingleprocedureperfile-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,YokoSingleProcedurePerFile
,YokoSingleProcedurePerFile true
```

<a name="uo-yokosingleprocedureperfile-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings)
