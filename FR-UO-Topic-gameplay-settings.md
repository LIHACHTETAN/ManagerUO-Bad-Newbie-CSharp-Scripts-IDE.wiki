[Українська](UO-Topic-gameplay-settings) · [English](EN-UO-Topic-gameplay-settings) · [Русский](RU-UO-Topic-gameplay-settings) · [Deutsch](DE-UO-Topic-gameplay-settings) · [Français](FR-UO-Topic-gameplay-settings) · [Italiano](IT-UO-Topic-gameplay-settings) · [Español](ES-UO-Topic-gameplay-settings) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings) · [日本語](JA-UO-Topic-gameplay-settings) · [한국어](KO-UO-Topic-gameplay-settings)

# État d’exécution et paramètres de jeu — 1

[Home](FR-Home) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings)

[1](FR-UO-Topic-gameplay-settings) · [2](FR-UO-Topic-gameplay-settings-Part-2) · [3](FR-UO-Topic-gameplay-settings-Part-3)

- [UO.AutoCloseDoorDelayMs](FR-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) — délai de fermeture des portes.
- [UO.AutoCloseDoors](FR-UO-Topic-gameplay-settings#uo-autoclosedoors) — fermeture des portes derrière le joueur.
- [UO.AutoNavigateAroundObstacles](FR-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) — évitement des obstacles pour Step.
- [UO.ObstacleLookAhead](FR-UO-Topic-gameplay-settings#uo-obstaclelookahead) — anticipation du trajet.
- [UO.ObstacleScanDistance](FR-UO-Topic-gameplay-settings#uo-obstaclescandistance) — budget latéral de contournement.
- [UO.ViewRange](FR-UO-Topic-gameplay-settings#uo-viewrange) — portée de visibilité demandée.
- [UO.IgnoreDistanceCheck](FR-UO-Topic-gameplay-settings#uo-ignoredistancecheck) — désactivation de la vérification locale de distance.
- [UO.IgnoreStaminaCheck](FR-UO-Topic-gameplay-settings#uo-ignorestaminacheck) — désactivation du seuil local d’endurance.
- [UO.PauseScriptsOnDisconnect](FR-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) — pause après une perte de connexion.
- [UO.SingleProcedureExecution](FR-UO-Topic-gameplay-settings#uo-singleprocedureexecution) — admission d’une seule procédure.
- [UO.SingleProcedurePerFile](FR-UO-Topic-gameplay-settings#uo-singleprocedureperfile) — exécution séquentielle des procédures d’un fichier.

---

<a name="uo-autoclosedoordelayms"></a>
## UO.AutoCloseDoorDelayMs

[Українська](UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [English](EN-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Русский](RU-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Français](FR-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Italiano](IT-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Español](ES-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [日本語](JA-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [한국어](KO-UO-Topic-gameplay-settings#uo-autoclosedoordelayms)

<a name="uo-autoclosedoordelayms-signatures"></a>
### Signatures C#

```csharp
int UO.AutoCloseDoorDelayMs();
void UO.AutoCloseDoorDelayMs(int value);
```

<a name="uo-autoclosedoordelayms-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — délai de fermeture des portes.

<a name="uo-autoclosedoordelayms-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `int` | délai de fermeture des portes. millisecondes. La valeur est bornée à 0…5000. |

Aucun paramètre. → getter.

<a name="uo-autoclosedoordelayms-returns"></a>
### Valeur renvoyée

`int` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `0`.

<a name="uo-autoclosedoordelayms-ownership"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="uo-autoclosedoordelayms-behavior"></a>
### Comportement réel

Le contrôleur mémorise une porte traversée et les réglages de son propriétaire. Il ferme seulement une porte observée ouverte depuis une position accessible. Stop annule les actions en attente ; le délai ne change aucune règle du serveur.

`InjectionRuntimeState.AutoCloseDoorDelayMs → PendingAutoCloseDoor owner → PlayerMobile.TryCloseTrackedDoor`.

<a name="uo-autoclosedoordelayms-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
int current = UO.AutoCloseDoorDelayMs();
UO.Print("AutoCloseDoorDelayMs: " + current);
```

```csharp
UO.AutoCloseDoorDelayMs(7000);
int applied = UO.AutoCloseDoorDelayMs();
UO.Print("Clamped delay: " + applied);
```

<a name="uo-autoclosedoordelayms-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoCloseDoorDelayMs
,AutoCloseDoorDelayMs 250
```

<a name="uo-autoclosedoordelayms-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoCloseDoors](FR-UO-Topic-gameplay-settings#uo-autoclosedoors)

---

<a name="uo-autoclosedoors"></a>
## UO.AutoCloseDoors

[Українська](UO-Topic-gameplay-settings#uo-autoclosedoors) · [English](EN-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Русский](RU-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Français](FR-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Italiano](IT-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Español](ES-UO-Topic-gameplay-settings#uo-autoclosedoors) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-autoclosedoors) · [日本語](JA-UO-Topic-gameplay-settings#uo-autoclosedoors) · [한국어](KO-UO-Topic-gameplay-settings#uo-autoclosedoors)

<a name="uo-autoclosedoors-signatures"></a>
### Signatures C#

```csharp
bool UO.AutoCloseDoors();
void UO.AutoCloseDoors(bool value);
```

<a name="uo-autoclosedoors-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — fermeture des portes derrière le joueur.

<a name="uo-autoclosedoors-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `bool` | `true` active la politique indiquée ; `false` la désactive. |

Aucun paramètre. → getter.

<a name="uo-autoclosedoors-returns"></a>
### Valeur renvoyée

`bool` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `false`.

<a name="uo-autoclosedoors-ownership"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="uo-autoclosedoors-behavior"></a>
### Comportement réel

Le contrôleur mémorise une porte traversée et les réglages de son propriétaire. Il ferme seulement une porte observée ouverte depuis une position accessible. Stop annule les actions en attente ; le délai ne change aucune règle du serveur.

`PlayerMobile.TrackDoorForAutoClose / UpdateTrackedDoorMovement / TryCloseTrackedDoor`.

<a name="uo-autoclosedoors-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
bool current = UO.AutoCloseDoors();
UO.Print("AutoCloseDoors: " + current);
```

```csharp
UO.AutoCloseDoors(true);
UO.AutoCloseDoorDelayMs(250);
UO.Print("Doors close behind this script after " + UO.AutoCloseDoorDelayMs() + " ms.");
```

<a name="uo-autoclosedoors-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoCloseDoors
,AutoCloseDoors true
```

<a name="uo-autoclosedoors-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoCloseDoorDelayMs](FR-UO-Topic-gameplay-settings#uo-autoclosedoordelayms)

---

<a name="uo-autonavigatearoundobstacles"></a>
## UO.AutoNavigateAroundObstacles

[Українська](UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [English](EN-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Русский](RU-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Français](FR-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Italiano](IT-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Español](ES-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [日本語](JA-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [한국어](KO-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles)

<a name="uo-autonavigatearoundobstacles-signatures"></a>
### Signatures C#

```csharp
bool UO.AutoNavigateAroundObstacles();
void UO.AutoNavigateAroundObstacles(bool value);
```

<a name="uo-autonavigatearoundobstacles-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — évitement des obstacles pour Step.

<a name="uo-autonavigatearoundobstacles-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `bool` | `true` active la politique indiquée ; `false` la désactive. |

Aucun paramètre. → getter.

<a name="uo-autonavigatearoundobstacles-returns"></a>
### Valeur renvoyée

`bool` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `false`.

<a name="uo-autonavigatearoundobstacles-ownership"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="uo-autonavigatearoundobstacles-behavior"></a>
### Comportement réel

Les commandes Step utilisent le planificateur local de contournement borné. La recherche progresse par petites tranches ; un budget 0 désactive les détours. La prochaine case reste vérifiée même avec une anticipation 0. Les routes MoveTo ont leurs propres paramètres explicites.

`ClassicUOInjectionApiBridge.SelectScriptStep → BackNewbieObstaclePlanner.BeginAhead / Advance`.

<a name="uo-autonavigatearoundobstacles-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
bool current = UO.AutoNavigateAroundObstacles();
UO.Print("AutoNavigateAroundObstacles: " + current);
```

```csharp
UO.AutoNavigateAroundObstacles(true);
UO.ObstacleScanDistance(3);
UO.ObstacleLookAhead(4);
UO.Print("Step result: " + UO.Step(0, false));
```

<a name="uo-autonavigatearoundobstacles-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoNavigateAroundObstacles
,AutoNavigateAroundObstacles true
```

<a name="uo-autonavigatearoundobstacles-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.ObstacleScanDistance](FR-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [UO.ObstacleLookAhead](FR-UO-Topic-gameplay-settings#uo-obstaclelookahead)

---

<a name="uo-obstaclelookahead"></a>
## UO.ObstacleLookAhead

[Українська](UO-Topic-gameplay-settings#uo-obstaclelookahead) · [English](EN-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Русский](RU-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Français](FR-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Italiano](IT-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Español](ES-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [日本語](JA-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [한국어](KO-UO-Topic-gameplay-settings#uo-obstaclelookahead)

<a name="uo-obstaclelookahead-signatures"></a>
### Signatures C#

```csharp
int UO.ObstacleLookAhead();
void UO.ObstacleLookAhead(int value);
```

<a name="uo-obstaclelookahead-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — anticipation du trajet.

<a name="uo-obstaclelookahead-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `int` | anticipation du trajet. cases du monde. La valeur est bornée à 0…5. |

Aucun paramètre. → getter.

<a name="uo-obstaclelookahead-returns"></a>
### Valeur renvoyée

`int` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `3`.

<a name="uo-obstaclelookahead-ownership"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="uo-obstaclelookahead-behavior"></a>
### Comportement réel

Les commandes Step utilisent le planificateur local de contournement borné. La recherche progresse par petites tranches ; un budget 0 désactive les détours. La prochaine case reste vérifiée même avec une anticipation 0. Les routes MoveTo ont leurs propres paramètres explicites.

`InjectionRuntimeState.ObstacleLookAhead → BackNewbieNavigationRoute.IsClearAhead`.

<a name="uo-obstaclelookahead-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
int current = UO.ObstacleLookAhead();
UO.Print("ObstacleLookAhead: " + current);
```

```csharp
UO.AutoNavigateAroundObstacles(true);
UO.ObstacleLookAhead(5);
UO.Print("Look-ahead: " + UO.ObstacleLookAhead());
UO.Print("Step result: " + UO.Step(2, false));
```

<a name="uo-obstaclelookahead-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,ObstacleLookAhead
,ObstacleLookAhead 5
```

<a name="uo-obstaclelookahead-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoNavigateAroundObstacles](FR-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [UO.ObstacleScanDistance](FR-UO-Topic-gameplay-settings#uo-obstaclescandistance)

---

<a name="uo-obstaclescandistance"></a>
## UO.ObstacleScanDistance

[Українська](UO-Topic-gameplay-settings#uo-obstaclescandistance) · [English](EN-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Русский](RU-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Français](FR-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Italiano](IT-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Español](ES-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [日本語](JA-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [한국어](KO-UO-Topic-gameplay-settings#uo-obstaclescandistance)

<a name="uo-obstaclescandistance-signatures"></a>
### Signatures C#

```csharp
int UO.ObstacleScanDistance();
void UO.ObstacleScanDistance(int value);
```

<a name="uo-obstaclescandistance-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — budget latéral de contournement.

<a name="uo-obstaclescandistance-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `int` | budget latéral de contournement. cases du monde. La valeur est bornée à 0…5. |

Aucun paramètre. → getter.

<a name="uo-obstaclescandistance-returns"></a>
### Valeur renvoyée

`int` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `2`.

<a name="uo-obstaclescandistance-ownership"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="uo-obstaclescandistance-behavior"></a>
### Comportement réel

Les commandes Step utilisent le planificateur local de contournement borné. La recherche progresse par petites tranches ; un budget 0 désactive les détours. La prochaine case reste vérifiée même avec une anticipation 0. Les routes MoveTo ont leurs propres paramètres explicites.

`InjectionRuntimeState.ObstacleScanDistance → bounded Step detour planner`.

<a name="uo-obstaclescandistance-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
int current = UO.ObstacleScanDistance();
UO.Print("ObstacleScanDistance: " + current);
```

```csharp
UO.AutoNavigateAroundObstacles(true);
UO.ObstacleScanDistance(0);
UO.Print("No detour search: " + UO.ObstacleScanDistance());
UO.ObstacleScanDistance(3);
UO.Print("Lateral budget: " + UO.ObstacleScanDistance());
```

<a name="uo-obstaclescandistance-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,ObstacleScanDistance
,ObstacleScanDistance 3
```

<a name="uo-obstaclescandistance-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoNavigateAroundObstacles](FR-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [UO.ObstacleLookAhead](FR-UO-Topic-gameplay-settings#uo-obstaclelookahead)

---

<a name="uo-viewrange"></a>
## UO.ViewRange

[Українська](UO-Topic-gameplay-settings#uo-viewrange) · [English](EN-UO-Topic-gameplay-settings#uo-viewrange) · [Русский](RU-UO-Topic-gameplay-settings#uo-viewrange) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-viewrange) · [Français](FR-UO-Topic-gameplay-settings#uo-viewrange) · [Italiano](IT-UO-Topic-gameplay-settings#uo-viewrange) · [Español](ES-UO-Topic-gameplay-settings#uo-viewrange) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-viewrange) · [日本語](JA-UO-Topic-gameplay-settings#uo-viewrange) · [한국어](KO-UO-Topic-gameplay-settings#uo-viewrange)

<a name="uo-viewrange-signatures"></a>
### Signatures C#

```csharp
int UO.ViewRange();
void UO.ViewRange(int value);
```

<a name="uo-viewrange-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — portée de visibilité demandée.

<a name="uo-viewrange-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `int` | portée de visibilité demandée. cases du monde. La valeur est bornée à 5…24. |

Aucun paramètre. → getter.

<a name="uo-viewrange-returns"></a>
### Valeur renvoyée

`int` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `18`.

<a name="uo-viewrange-ownership"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="uo-viewrange-behavior"></a>
### Comportement réel

Le client envoie une demande de portée `0xC8` : le maximum entre interface, scripts actifs et portée explicitement réglée dans le chat. La fin d’un propriétaire libère sa demande. La réponse du serveur borne les objets conservés sans modifier les valeurs demandées. `FindDistance` reste distinct.

`BadNewbieGameplayContexts.RefreshSessionViewRange → Send_ClientViewRange (0xC8) → World.EffectiveObjectViewRange`.

Dans la révision 13, les personnages, les objets au sol et les bâtiments disparaissent progressivement à la limite de visibilité selon la position interpolée de la caméra. `World.AttachEquipment` conserve l’équipement jusqu’à l’arrivée de son propriétaire. `WorldViewFade.Opacity` règle l’opacité. Les scripts utilisent immédiatement les données traitées et leur propre `FindDistance`.

<a name="uo-viewrange-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
int current = UO.ViewRange();
UO.Print("ViewRange: " + current);
```

```csharp
UO.FindDistance(7);
UO.ViewRange(22);
UO.Print("Visibility: " + UO.ViewRange());
UO.Print("Find distance is separate: " + UO.FindDistance());
UO.Wait(2500);
```

<a name="uo-viewrange-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,ViewRange
,ViewRange 22
```

<a name="uo-viewrange-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings)

---

<a name="uo-ignoredistancecheck"></a>
## UO.IgnoreDistanceCheck

[Українська](UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [English](EN-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [Русский](RU-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [Français](FR-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [Italiano](IT-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [Español](ES-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [日本語](JA-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [한국어](KO-UO-Topic-gameplay-settings#uo-ignoredistancecheck)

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

[Українська](UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [English](EN-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [Русский](RU-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [Français](FR-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [Italiano](IT-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [Español](ES-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [日本語](JA-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [한국어](KO-UO-Topic-gameplay-settings#uo-ignorestaminacheck)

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

<a name="uo-pausescriptsondisconnect"></a>
## UO.PauseScriptsOnDisconnect

[Українська](UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) · [English](EN-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) · [Русский](RU-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) · [Français](FR-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) · [Italiano](IT-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) · [Español](ES-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) · [日本語](JA-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) · [한국어](KO-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect)

<a name="uo-pausescriptsondisconnect-signatures"></a>
### Signatures C#

```csharp
bool UO.PauseScriptsOnDisconnect();
void UO.PauseScriptsOnDisconnect(bool value);
```

<a name="uo-pausescriptsondisconnect-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — pause après une perte de connexion.

<a name="uo-pausescriptsondisconnect-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `bool` | `true` active la politique indiquée ; `false` la désactive. |

Aucun paramètre. → getter.

<a name="uo-pausescriptsondisconnect-returns"></a>
### Valeur renvoyée

`bool` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `false`.

<a name="uo-pausescriptsondisconnect-ownership"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="uo-pausescriptsondisconnect-behavior"></a>
### Comportement réel

Après une perte de connexion, les points de contrôle mettent cette exécution en pause uniquement avec true. false par défaut autorise des commandes de connexion indépendantes. Le propriétaire d’un Disconnect explicite peut atteindre son Connect suivant.

`BadNewbieRunningScript.ExecutionState → ApplyDisconnectPauseState → cooperative checkpoints`.

<a name="uo-pausescriptsondisconnect-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
bool current = UO.PauseScriptsOnDisconnect();
UO.Print("PauseScriptsOnDisconnect: " + current);
```

```csharp
UO.PauseScriptsOnDisconnect(false);
UO.Print("This run may issue connection commands while offline.");
UO.Print("Pause policy: " + UO.PauseScriptsOnDisconnect());
```

<a name="uo-pausescriptsondisconnect-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,PauseScriptsOnDisconnect
,PauseScriptsOnDisconnect false
```

<a name="uo-pausescriptsondisconnect-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings)

---

<a name="uo-singleprocedureexecution"></a>
## UO.SingleProcedureExecution

[Українська](UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [English](EN-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Русский](RU-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Français](FR-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Italiano](IT-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Español](ES-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [日本語](JA-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [한국어](KO-UO-Topic-gameplay-settings#uo-singleprocedureexecution)

<a name="uo-singleprocedureexecution-signatures"></a>
### Signatures C#

```csharp
bool UO.SingleProcedureExecution();
void UO.SingleProcedureExecution(bool value);
```

<a name="uo-singleprocedureexecution-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — admission d’une seule procédure.

<a name="uo-singleprocedureexecution-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `bool` | `true` active la politique indiquée ; `false` la désactive. |

Aucun paramètre. → getter.

<a name="uo-singleprocedureexecution-returns"></a>
### Valeur renvoyée

`bool` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `false`.

<a name="uo-singleprocedureexecution-ownership"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

Ces options d’API appartiennent au contexte d’exécution du script. Les trois cases de l’interface suivent des [règles de lancement AutoLoad](FR-AutoLoad-and-Macros#autoload-launch-rules) distinctes.

<a name="uo-singleprocedureexecution-behavior"></a>
### Comportement réel

Le gestionnaire contrôle les nouvelles demandes de procédures. true refuse l’admission si une autre procédure s’exécute, est en pause ou s’arrête ; les exécutions existantes ne sont pas terminées.

`ProcedureLaunchRequest.ExecutionState → RejectOverlappingProcedure / TryAddRunning`.

<a name="uo-singleprocedureexecution-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
bool current = UO.SingleProcedureExecution();
UO.Print("SingleProcedureExecution: " + current);
```

```csharp
UO.SingleProcedureExecution(true);
int Square(int value) => value * value;
UO.Print("Ordinary C# call: " + Square(7));
UO.Print("Launch policy: " + UO.SingleProcedureExecution());
```

<a name="uo-singleprocedureexecution-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,SingleProcedureExecution
,SingleProcedureExecution true
```

<a name="uo-singleprocedureexecution-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings)

---

<a name="uo-singleprocedureperfile"></a>
## UO.SingleProcedurePerFile

[Українська](UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [English](EN-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [Русский](RU-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [Français](FR-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [Italiano](IT-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [Español](ES-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [日本語](JA-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [한국어](KO-UO-Topic-gameplay-settings#uo-singleprocedureperfile)

<a name="uo-singleprocedureperfile-signatures"></a>
### Signatures C#

```csharp
bool UO.SingleProcedurePerFile();
void UO.SingleProcedurePerFile(bool value);
```

<a name="uo-singleprocedureperfile-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — exécution séquentielle des procédures d’un fichier.

<a name="uo-singleprocedureperfile-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `bool` | `true` active la politique indiquée ; `false` la désactive. |

Aucun paramètre. → getter.

<a name="uo-singleprocedureperfile-returns"></a>
### Valeur renvoyée

`bool` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `false`.

<a name="uo-singleprocedureperfile-ownership"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

Ces options d’API appartiennent au contexte d’exécution du script. Les trois cases de l’interface suivent des [règles de lancement AutoLoad](FR-AutoLoad-and-Macros#autoload-launch-rules) distinctes.

<a name="uo-singleprocedureperfile-behavior"></a>
### Comportement réel

Les procédures gérées d’un même fichier utilisent une file d’admission annulable. L’attente ne bloque pas le thread du jeu. Les appels directs ordinaires de méthodes C# gardent leur sens habituel.

`ClassicUOInjectionApiBridge.AcquireProcedureAsync → CSharpProcedureGate`.

<a name="uo-singleprocedureperfile-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
bool current = UO.SingleProcedurePerFile();
UO.Print("SingleProcedurePerFile: " + current);
```

```csharp
UO.SingleProcedurePerFile(true);
bool serialWorkers = UO.SingleProcedurePerFile();
UO.Print("Managed file procedures are serial: " + serialWorkers);
```

<a name="uo-singleprocedureperfile-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,SingleProcedurePerFile
,SingleProcedurePerFile true
```

<a name="uo-singleprocedureperfile-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings)
