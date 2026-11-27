[Українська](CSharp-IDE) · [Русский](RU-CSharp-IDE) · [English](EN-CSharp-IDE) · [Deutsch](DE-CSharp-IDE) · [Français](FR-CSharp-IDE) · [Italiano](IT-CSharp-IDE) · [Español](ES-CSharp-IDE) · [繁體中文](ZH-TW-CSharp-IDE) · [日本語](JA-CSharp-IDE) · [한국어](KO-CSharp-IDE)

# C# Scripts IDE

L'éditeur Monaco s'exécute dans le shell Eclipse Theia. Roslyn fournit une vérification de la compilation, des conseils de remplacement d'extraits de code actuels, des informations sur le type de survol, un accès à la définition, à la structure des fichiers et aux signatures de surcharge.

## Créer, ouvrir et enregistrer

| Formater | Comment utiliser |
| --- | --- |
| `.csx` | C#-scénario de la session de jeu en cours. `UO`, `Args`, `Cancellation`, `WaitAsync` et `Checkpoint` sont disponibles. |
| `.cs` | Un programme C# complet typique avec des espaces de noms et des classes : `ICSharpScript`, `Main` ou des opérateurs de niveau supérieur. |
| `.csproj` | Projet SDK avec `NuGet`, `ProjectReference` et build/run normal. |
| `.sln`, `.slnx` | Fichiers texte de l'espace de travail : ouverture et sauvegarde. Ce ne sont pas des scripts autonomes à exécuter. |
| `.dll` | Une assembly managée possédant un point d’entrée de script peut être exécutée comme artefact. Référencez une bibliothèque sans point d’entrée avec Reference/HintPath ou #r. Après Compile, transférez aussi .dll.csharp.json et les dépendances. |
| `.cse` | Script protégé : Run fonctionne sans mot de passe ; la protection et la récupération du source par Decrypt demandent un mot de passe. |
| Autres formats de texte | Créez, ouvrez et enregistrez avec l'extension d'origine, sans être obligé de la renommer en `.csx`. |
| Formats binaires | Visualisation disponible ou application associée. Ne décodez pas et ne stockez pas de données binaires sous forme de texte C#. |

## Travailler avec le script

- Créez un fichier au format sélectionné ou ouvrez-en un existant.
- `Validate` affiche les erreurs de compilation.
- `Run` exécute un script ou un projet pris en charge dans la session en cours.
- `Pause`/`Resume` contrôle l'exécution en cours ; `Stop` demande l'annulation.
- Les info-bulles après `UO.` montrent les méthodes de jeu, après la variable - les membres de son type C#. Au survol, des informations sur le type et la signature sont visibles ; Aller à la définition ouvre l’emplacement du code correspondant.

## Débogage par lignes de code source

Pour `.csx` et `.cs` régulier, arrêtez-vous à la première ligne exécutable, fichier et ligne actuels, points d'arrêt, `Pause`/`Continue`, passez à la ligne suivante (`Step`) et annulez (`Stop`) sont disponibles.

La pause et l’arrêt agissent aux points de contrôle du code source. Un appel bloquant à une bibliothèque tierce nécessite sa propre prise en charge de l’annulation. `Step` passe à la prochaine ligne source instrumentée ; un `StepInto`/`StepOut` arbitraire nécessite un débogueur managé.

## Instantanés des variables de l’exécution sélectionnée

`Locals`, les champs et les constantes du code source C# affichent des instantanés enregistrés aux points de contrôle par le code instrumenté en cours d’exécution. Sélectionnez l’exécution réelle et son cadre source : ses valeurs appartiennent uniquement à cette exécution, même si d’autres scripts s’exécutent en parallèle. L’instantané reste stable pendant la pause ; les dernières valeurs capturées sont conservées après la fin.

L’aperçu utilise des données copiées et n’appelle aucun getter utilisateur, énumérateur, `ToString` ou expression arbitraire. Il s’agit de cadres source, pas d’une pile CLR complète. Les valeurs pointeur, `ref`, ref-like et non capturées sont indiquées comme indisponibles. `Watch` lit uniquement un identifiant capturé dans la portée C# sélectionnée ; les expressions telles que `count + 1` et les appels de méthodes ne sont pas évalués.

Exemple complet `inspection.csx` : lancez Debug et placez un point d’arrêt sur `UO.Print`. Examinez `count`, `state` et `limit` ; saisissez dans `Watch` un nom capturé comme `count`.

~~~csharp
const int limit = 3;
int count = 2;
string state = "ready";
UO.Print(state + ": " + count + "/" + limit);
~~~

## Erreurs de la tentative de lancement actuelle

Un script chargé conserve ses erreurs après sa fin et sa modification jusqu’à sa prochaine tentative de lancement. Une nouvelle tentative efface uniquement les anciennes erreurs de son fichier propriétaire et affiche les erreurs de cette tentative ; une exécution réussie laisse sa liste vide. Pour un projet, le `.csproj` lancé possède les diagnostics, même si l’erreur se trouve dans un autre fichier source. Le déchargement efface les erreurs de ce propriétaire ; celles des autres scripts restent intactes. Les réponses tardives d’une ancienne exécution ou validation sont ignorées. Les documents jamais lancés conservent la validation courante de l’éditeur.

Le fichier éditeur et l'ensemble d'exécution automatique sont gérés séparément. Pour l'exécuter au prochain démarrage du profil de gestionnaire, enregistrez le script pris en charge dans l'ensemble Scripts de ce profil.

[Structure du programme](FR-CSharp-Structure) · [Manuel C#](FR-CSharp-Language-Manual) · [Référence complète C#](FR-CSharp-Complete-Reference) · [Commandes de jeu](FR-UO-API-by-Topic)

<!-- CSharp-ENTRY-START -->
Dans le code `.cs` ou `.csproj` ordinaire, `Main` ou les instructions de niveau supérieur ont priorité, même si l’assembly contient `ICSharpScript`. Sans point d’entrée exécutable, fournissez une seule classe `ICSharpScript` publique et non abstraite avec un constructeur public sans paramètre. L’API du jeu est accessible via un contexte transmis ou `CSharpScriptContext.Current`, pas via une variable globale `UO` non déclarée.
<!-- CSharp-ENTRY-END -->

<!-- CSHARP-ARTIFACT-GUIDES -->

- [Compiler et décompiler C#](FR-CSharp-Compile-and-Decompile)
- [Scripts C# protégés et mot de passe](FR-CSharp-Protected-Scripts)


<!-- SHARED_CSHARP_SESSION -->

Client et Full_Client incluent les scripts C# et AutoLoad et partagent une session avec Manager. Fermer puis rouvrir la fenêtre du jeu conserve la connexion et les scripts en cours. Le C# Scripts IDE intégré est disponible dans Full_Client. Dans Client, gérez les scripts avec Manager et Macros ; activez ou désactivez C# et AutoLoad dans Bad Newbie.


[Info / Hide / Mount / Global](FR-Information-and-Shared-Globals)

[Modes de commande et IDE hors ligne](FR-Command-Modes-and-Offline-IDE)
<!-- MANAGER-NATIVE-API-OBSERVATION -->

Dans Manager, l’onglet Scripts sous la liste des personnages ouvre le débogage. Le panneau affiche les appels UO natifs réellement exécutés, leurs arguments, résultats et erreurs. Sélectionnez une ligne pour voir les arguments. L’observation démarre à l’ouverture, sans redémarrer le script. Les opérations traitées directement par C#, dont UO.Wait, peuvent ne pas apparaître dans cette liste. La sortie du script reste disponible séparément.

<!-- CSHARP-ENTRY-SELECTION -->
## Main et le fichier sélectionné

Écrivez les commandes directement dans un fichier .csx. Main désigne son exécution principale dans la liste. Un fichier .cs accepte les instructions de niveau supérieur, static Main ou ICSharpScript. Start, Pause et Stop ciblent le fichier et l’exécution sélectionnés. Pause et Stop sont désactivés pour un fichier chargé qui n’a pas démarré.


<!-- CSHARP-COMPILER-SAFETY -->
## Le code C# valide reste prioritaire

Les règles C# sont vérifiées sur le code source original de l’utilisateur. Les véritables erreurs du compilateur conservent le fichier, la ligne et la colonne d’origine ; le code d’inspection généré ne doit pas introduire d’erreurs dans du code valide.

Une constante locale n’est capturée qu’après sa déclaration, lorsque sa lecture est permise dans la portée courante. Une valeur indisponible est omise et peut apparaître à un point de contrôle ultérieur. Les constantes de champ conservent les règles C# habituelles.

Si l’inspection des variables est incompatible avec une construction, la compilation est retentée sans lecture des valeurs. Les points de contrôle de l’exécution sont conservés lorsqu’ils peuvent être insérés correctement. En dernier recours, le C# original est utilisé sans transformation générée : ce mode ne fournit ni captures des variables locales/champs C# ni points de contrôle du code source pour `Pause`/`Step`. Le stockage partagé de `UO.SetGlobal`/`UO.GetGlobal` reste indépendant de l’inspection des variables locales.

Cet exemple `.csx` complet affiche `5`. Le débogueur ne lit pas la constante locale `limit` avant sa déclaration.

~~~csharp
int CalculateTotal()
{
    int value = 2;
    const int limit = 3;
    return value + limit;
}

UO.Print(CalculateTotal());
~~~


<!-- CSHARP-RUNNING-AND-PROCEDURES -->
## Grands fichiers et inspection des valeurs

`.cs` et `.csproj` restent du C# ordinaire et complet. Lorsque les captures répétées de variables gonfleraient trop le code généré, seule la capture facultative des valeurs est omise. Ce mode conserve les points de contrôle, les points d’arrêt et Pause/Step/Stop ; il ne limite ni la longueur, ni la syntaxe, ni l’exécution. Les variables locales et champs peuvent être indisponibles ; les valeurs d’une exécution précédente ne sont pas réutilisées. Les valeurs UO partagées par `UO.SetGlobal`/`UO.GetGlobal` restent disponibles indépendamment.

## Comprendre une erreur

Problems, les infobulles et le message détaillé conservent le véritable code et texte de l’erreur, le fichier, la ligne et la colonne. Causes, attentes justifiables et exemples utilisent la langue choisie. Un jeton n’est affiché qu’avec une capture source correspondante ; la ligne actuelle peut déjà différer du code vérifié. L’exemple illustre une catégorie d’erreur, sans garantir une réparation automatique. Une erreur native conserve son origine : la mention de `CSxxxx` n’en fait pas une erreur du compilateur.

## Scripts ouverts explicitement

Un fichier de sous-dossier chargé explicitement conserve son entrée Main exécutable après actualisation du catalogue. L’indexation de l’espace de travail ne charge ni n’exécute à elle seule les autres documents. Actualiser le catalogue n’est pas une commande de déchargement.

## Deux options de procédures indépendantes

Ces options d’API appartiennent au contexte d’exécution du script. Les trois cases de l’interface suivent des [règles de lancement AutoLoad](FR-AutoLoad-and-Macros#autoload-launch-rules) distinctes.

Le gestionnaire contrôle les nouvelles demandes de procédures. true refuse l’admission si une autre procédure s’exécute, est en pause ou s’arrête ; les exécutions existantes ne sont pas terminées.

Les procédures gérées d’un même fichier utilisent une file d’admission annulable. L’attente ne bloque pas le thread du jeu. Les appels directs ordinaires de méthodes C# gardent leur sens habituel.

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

La case C# IDE graphique commande l’éditeur et non l’exécution du moteur. L’autorisation explicite du module d’une session dans Manager est un contrôle distinct.

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

~~~csharp
UO.SingleProcedureExecution(false);
UO.SingleProcedurePerFile(true);
{
    using var healing = Callbacks.Register("Healing", async _ => { UO.Print("healing-start"); await WaitAsync(200); UO.Print("healing-end"); });
    using var weapon = Callbacks.Register("Weapon", _ => { UO.Print("weapon"); return System.Threading.Tasks.Task.CompletedTask; });
    UO.Exec("Healing");
    UO.Exec("Weapon");
    while (UO.FunRunning("Healing") != 0 || UO.FunRunning("Weapon") != 0)
        await WaitAsync(10);
}
~~~

## Exemples C# autonomes

Les sources locales Client et Full_Client contiennent 22 programmes autonomes lisibles dans `Project_Client/tests/CSharpLanguageSemantics/Scripts` et `Project_Full/tests/CSharpLanguageSemantics/Scripts`. Les résultats attendus figurent dans `language-cases.json`. La matrice comporte 88 cas : source ou forme compilée sérialisée, avec observation activée ou désactivée. Ces exemples ne prétendent pas couvrir tous les programmes possibles ni toute l’API .NET.

<!-- CSHARP-CANCELLATION-CLEANUP -->
## Gestionnaires d’annulation CLR

Les appels directs à CancellationToken.Register et UnsafeRegister préservent le nettoyage pour les callbacks à bloc ou expression, les groupes de méthodes et les variables delegate. Les autres exécutions ordinaires du script respectent toujours Stop.

Les inscriptions indirectes par delegate d’inscription, dynamic, réflexion, bibliothèque tierce ou arbre d’expression ne sont pas réécrites automatiquement. Appliquez explicitement ClassicUO.CSharp.CSharpExecutionScope.CancellationCleanup au callback, comme dans le deuxième exemple complet. Il s’agit d’une API de nettoyage et non d’une syntaxe distincte.

Après Stop, les commandes de jeu UO restent bloquées. Le nettoyage CLR peut libérer les ressources. CancelAsync n’attend pas la fin d’un callback async void; sa continuation est un travail CLR séparé.

Inscription directe; l’annulation crée cleanup-direct.log à côté du programme.

~~~csharp
{
    var log = System.IO.Path.Combine(System.AppContext.BaseDirectory, "cleanup-direct.log");
    using var registration = Cancellation.Register(() =>
    {
        System.IO.File.AppendAllText(log, "cleanup" + System.Environment.NewLine);
    });
    while (true)
        await WaitAsync(100);
}
~~~

Wrapper explicite pour un appel indirect du mécanisme d’inscription; cleanup-indirect.log est également enregistré à côté du programme.

~~~csharp
{
    var log = System.IO.Path.Combine(System.AppContext.BaseDirectory, "cleanup-indirect.log");
    System.Action cleanup = () => System.IO.File.AppendAllText(log, "cleanup" + System.Environment.NewLine);
    System.Func<System.Action, System.Threading.CancellationTokenRegistration> register = Cancellation.Register;
    using var registration = register(
        global::ClassicUO.CSharp.CSharpExecutionScope.CancellationCleanup(cleanup)!);
    while (true)
        await WaitAsync(100);
}
~~~
<!-- /CSHARP-CANCELLATION-CLEANUP -->

<!-- /CSHARP-RUNNING-AND-PROCEDURES -->
<!-- EXECUTION-OWNERSHIP -->

## État d’exécution et paramètres de jeu

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

La case C# IDE graphique commande l’éditeur et non l’exécution du moteur. L’autorisation explicite du module d’une session dans Manager est un contrôle distinct.

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings)

[Sessions de jeu et reconnexion](FR-Sessions-and-Reconnect) · [Numéros d’erreur et dépannage](FR-Errors)
