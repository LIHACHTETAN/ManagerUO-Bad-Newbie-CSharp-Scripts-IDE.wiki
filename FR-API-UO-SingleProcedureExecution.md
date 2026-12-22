<a name="uo-singleprocedureexecution"></a>
# UO.SingleProcedureExecution

[Implémentation du point d’entrée](FR-Runtime-Entry-Points#entry-uo-singleprocedureexecution)

[Українська](UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [English](EN-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Русский](RU-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Français](FR-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Italiano](IT-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Español](ES-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [日本語](JA-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [한국어](KO-UO-Topic-gameplay-settings#uo-singleprocedureexecution)

<a name="uo-singleprocedureexecution-signatures"></a>
## Signatures C#

```csharp
bool UO.SingleProcedureExecution();
void UO.SingleProcedureExecution(bool value);
```

<a name="uo-singleprocedureexecution-purpose"></a>
## Rôle

Lire sans argument ; modifier avec un argument — admission d’une seule procédure.

<a name="uo-singleprocedureexecution-parameters"></a>
## Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `bool` | `true` active la politique indiquée ; `false` la désactive. |

Aucun paramètre. → getter.

<a name="uo-singleprocedureexecution-returns"></a>
## Valeur renvoyée

`bool` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `false`.

<a name="uo-singleprocedureexecution-ownership"></a>
## Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

Ces options d’API appartiennent au contexte d’exécution du script. Les trois cases de l’interface suivent des [règles de lancement AutoLoad](FR-AutoLoad-and-Macros#autoload-launch-rules) distinctes.

<a name="uo-singleprocedureexecution-behavior"></a>
## Comportement réel

Le gestionnaire contrôle les nouvelles demandes de procédures. true refuse l’admission si une autre procédure s’exécute, est en pause ou s’arrête ; les exécutions existantes ne sont pas terminées.

`ProcedureLaunchRequest.ExecutionState → RejectOverlappingProcedure / TryAddRunning`.

<a name="uo-singleprocedureexecution-examples"></a>
## Exemples autonomes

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
## Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,SingleProcedureExecution
,SingleProcedureExecution true
```

<a name="uo-singleprocedureexecution-related"></a>
## Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings)
