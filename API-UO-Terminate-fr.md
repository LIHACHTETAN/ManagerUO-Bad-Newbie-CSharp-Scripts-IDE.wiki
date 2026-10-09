# UO.Terminate

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Demande un arrêt d'urgence pour la procédure Basic. Sans arguments, sélectionne la dernière procédure en cours d'exécution qui ne s'est pas encore arrêtée. Avec nom arrête toutes les exécutions portant ce nom ; une clé exacte de la forme harvest.sc::Main sélectionne une procédure spécifique dans un fichier. Pour arrêter tous les scripts en général, un UO.TerminateAll() distinct est fourni.

## Syntaxe exacte

```text
UO.Terminate() -> Unit
UO.Terminate(subrutineName:String) -> Unit
```

## Paramètres

- `subrutineName` — Chaîne facultative : nom de la procédure en cours d'exécution, par exemple Harvest ; ou la clé exacte du répertoire, par exemple harvest.sc::Main. Le cas n'est pas important. "all" signifie arrêter tout le monde et équivaut à UO.TerminateAll(). Une chaîne vide, comme aucun argument, sélectionne la dernière procédure en cours d'exécution. Un nom inconnu non vide n'arrête rien.

## Retour

Unit : la commande ne renvoie pas de nombre et n'attend pas la fin du thread de travail. Elle demande immédiatement une annulation. L'exécution s'arrête au prochain contrôle d'annulation ; les pauses, les points d'arrêt et les attentes intégrées sont interrompus. Les actions du serveur déjà envoyées avant l'annulation ne sont pas annulées.

## Comportement

- UO.Terminate() sélectionne une procédure par ordre d'exécution, et non par nom, ligne d'éditeur, heure de la dernière action ou ordre d'affichage. Une procédure en pause est également considérée comme en cours d'exécution.
- Des courses individuelles sont sélectionnées. Les appels normaux vers SUB/FUNCTION imbriqués fonctionnent dans la même exécution ; Lorsqu'il est arrêté, toute sa chaîne d'appels est terminée. La commande ne met pas fin au client ou aux processus Windows.
- La cible locale appartenant à ce parcours est effacée et la route automatique restante est annulée. L'annulation du mouvement est effectuée sur le fil de jeu ; si l'itinéraire a déjà été remplacé par un autre trajet ou un autre utilisateur, l'ancien propriétaire ne l'arrête pas. Les étapes envoyées au serveur ne sont pas rappelées.
- Si vous créez un nouveau SUB StopLast() et appelez UO.Terminate() à partir de celui-ci, StopLast lui-même peut être la dernière exécution. Pour un raccourci clavier de jeu, utilisez l'action macro "Basic Command" avec le texte UO.Terminate() : un tel appel est traité directement, sans exécuter de procédure supplémentaire.
- Pour lier, ouvrez paramètres → macros, créez une macro, sélectionnez l'action Basic Command, entrez la commande, attribuez un raccourci clavier et enregistrez. Pour une procédure spécifique, saisissez UO.Terminate("Harvest").
- La commande reste disponible lorsque le paramètre pour un lancement simultané est activé. Une procédure annulée libère de l'espace uniquement après que son thread de travail a été effacé ; Avant cela, le nouveau lancement est ignoré.
- L'arrêt par nom annule également les démarrages en attente correspondants. Les procédures terminées ne sont pas modifiées. Le client signale l'absence de lancement approprié dans le statut. Un appel bloqué vers un plugin natif tiers qui ne prend pas en charge l'annulation ne peut pas être interrompu en toute sécurité en supprimant de force le thread.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. Terminate

Demande un arrêt d'urgence pour la procédure Basic. Sans arguments, sélectionne la dernière procédure en cours d'exécution qui ne s'est pas encore arrêtée. Avec nom arrête toutes les exécutions portant ce nom ; une clé exacte de la forme harvest.sc::Main sélectionne une procédure spécifique dans un fichier. Pour arrêter tous les scripts en général, un UO.TerminateAll() distinct est fourni.

Formulaires enregistrés :
```text
UO.Terminate() -> Unit
UO.Terminate(subrutineName:String) -> Unit
```

UO.Terminate() sélectionne une procédure par ordre d'exécution, et non par nom, ligne d'éditeur, heure de la dernière action ou ordre d'affichage. Une procédure en pause est également considérée comme en cours d'exécution.

Fragment testé C# :
```csharp
public void Terminate(string subrutineName) => bridge.Terminate(subrutineName);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Terminate`.

#### 2. Terminate

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Des courses individuelles sont sélectionnées. Les appels normaux vers SUB/FUNCTION imbriqués fonctionnent dans la même exécution ; Lorsqu'il est arrêté, toute sa chaîne d'appels est terminée. La commande ne met pas fin au client ou aux processus Windows.

Fragment testé C# :
```csharp
public void Terminate() => bridge.Terminate(string.Empty);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Terminate`.

#### 3. Terminate

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

La cible locale appartenant à ce parcours est effacée et la route automatique restante est annulée. L'annulation du mouvement est effectuée sur le fil de jeu ; si l'itinéraire a déjà été remplacé par un autre trajet ou un autre utilisateur, l'ancien propriétaire ne l'arrête pas. Les étapes envoyées au serveur ne sont pas rappelées.

Fragment testé C# :
```csharp
public void Terminate(string subrutineName)
        {
            // Control operations must not wait on the game thread or a paused worker.
            _manager.TerminateProcedures(subrutineName);
            _cancellationToken.ThrowIfCancellationRequested();
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `Terminate`.

Unit : la commande ne renvoie pas de nombre et n'attend pas la fin du thread de travail. Elle demande immédiatement une annulation. L'exécution s'arrête au prochain contrôle d'annulation ; les pauses, les points d'arrêt et les attentes intégrées sont interrompus. Les actions du serveur déjà envoyées avant l'annulation ne sont pas annulées.


## Exemples

### Raccourci pour la dernière procédure en cours d'exécution

```text
UO.Terminate()
```

**Explication des paramètres et du déroulement:**

- Il n'y a pas d'arguments : des parenthèses vides sont utilisées. Collez cette ligne dans la macro action Basic Command, puis attribuez une clé.
- Si Harvest est lancé en premier puis Heal, la première pression annulera Heal. La pression suivante peut annuler Harvest. Une nouvelle pression ne reprend pas une analyse arrêtée.
- Cet exemple est le texte de commande d'une macro. Ne l'encapsulez pas dans un SUB StopLast() distinct si vous devez arrêter un script précédemment en cours d'exécution.

### Arrêtez la récolte par son nom, laissant d'autres procédures

```vb
# Arrêtez la récolte par son nom, laissant d'autres procédures
#
# Demande un arrêt d'urgence pour la procédure Basic. Sans arguments, sélectionne le dernier en cours d'exécution
# une procédure qui ne s’est pas encore arrêtée. Avec nom arrête toutes les exécutions portant ce nom ;
# une clé exacte de la forme harvest.sc::Main sélectionne une procédure spécifique dans un fichier. Pour arrêter complètement
# Tous les scripts ont un UO.TerminateAll() distinct.
#
# Unit : la commande ne renvoie pas de nombre et n'attend pas la fin du thread de travail. Elle immédiatement
# demande l'annulation. L'exécution s'arrête au prochain contrôle d'annulation ; pauses, points
# les arrêts et les attentes intégrées sont interrompus. Les actions du serveur déjà soumises avant l'annulation ne sont pas
# reculer.

# Le seul paramètre subrutineName reçoit la valeur procedureName, c'est-à-dire la chaîne Harvest.
# Toutes les procédures exécutées simultanément portant le nom Harvest sont annulées, y compris de différentes
# fichiers. Une procédure portant un nom différent, tel que Heal, continue de s'exécuter.
# Print indique qu'une demande d'annulation a été envoyée, plutôt que de confirmer que toutes les threads sont terminées. Celui-ci
# le service SUB doit pouvoir démarrer ; lorsque l'interdiction parallèle est activée
# procédures, utilisez le même UO.Terminate("Harvest") directement dans la macro de commande.

SUB StopHarvest()
    VAR procedureName = 'Harvest'
    UO.Terminate(procedureName)
    UO.Print('Cancellation requested for Harvest')
END SUB
```

**Explication des paramètres et du déroulement:**

- Le seul paramètre subrutineName reçoit la valeur procedureName, c'est-à-dire la chaîne Harvest.
- Toutes les procédures exécutées simultanément portant le nom Harvest sont annulées, y compris à partir de différents fichiers. Une procédure portant un nom différent, tel que Heal, continue de s'exécuter.
- Print indique qu'une demande d'annulation a été envoyée, plutôt que de confirmer que toutes les threads sont terminées. Cet utilitaire SUB doit pouvoir démarrer ; lorsque l'interdiction des procédures parallèles est activée, utilisez le même UO.Terminate("Harvest") directement dans la macro de commande.

### Sélectionnez Main uniquement à partir d'un fichier spécifique

```vb
# Sélectionnez Main uniquement à partir d'un fichier spécifique
#
# Demande un arrêt d'urgence pour la procédure Basic. Sans arguments, sélectionne le dernier en cours d'exécution
# une procédure qui ne s’est pas encore arrêtée. Avec nom arrête toutes les exécutions portant ce nom ;
# une clé exacte de la forme harvest.sc::Main sélectionne une procédure spécifique dans un fichier. Pour arrêter complètement
# Tous les scripts ont un UO.TerminateAll() distinct.
#
# Unit : la commande ne renvoie pas de nombre et n'attend pas la fin du thread de travail. Elle immédiatement
# demande l'annulation. L'exécution s'arrête au prochain contrôle d'annulation ; pauses, points
# les arrêts et les attentes intégrées sont interrompus. Les actions du serveur déjà soumises avant l'annulation ne sont pas
# reculer.

# Le paramètre subrutineName obtient la clé complète harvest.sc::Main : nom de fichier relatif à Autoload,
# deux deux-points et le nom de la procédure.
# Remplacez l'exemple de clé par la clé exacte de votre procédure. Pour la deuxième annonce du même nom
# le répertoire peut contenir le suffixe #2.
# Cette clé ne correspond pas à heal.sc::Main : l'autre fichier reste en cours d'exécution. Si la clé n'est pas trouvée,
# aucune procédure aléatoire n'est sélectionnée.

SUB StopOneFile()
    VAR procedureKey = 'harvest.sc::Main'
    UO.Terminate(procedureKey)
    UO.Print('Cancellation requested: ' + procedureKey)
END SUB
```

**Explication des paramètres et du déroulement:**

- Le paramètre subrutineName reçoit la clé complète harvest.sc::Main : le nom du fichier relatif à Autoload, deux deux-points et le nom de la procédure.
- Remplacez l'exemple de clé par la clé exacte de votre procédure. Pour la deuxième annonce du même nom, l'annuaire peut contenir le suffixe #2.
- Cette clé ne correspond pas à heal.sc::Main : l'autre fichier reste en cours d'exécution. Si la clé n'est pas trouvée, aucune procédure aléatoire n'est sélectionnée.

### Forme de console compatible via Exec

```vb
# Forme de console compatible via Exec
#
# Demande un arrêt d'urgence pour la procédure Basic. Sans arguments, sélectionne le dernier en cours d'exécution
# une procédure qui ne s’est pas encore arrêtée. Avec nom arrête toutes les exécutions portant ce nom ;
# une clé exacte de la forme harvest.sc::Main sélectionne une procédure spécifique dans un fichier. Pour arrêter complètement
# Tous les scripts ont un UO.TerminateAll() distinct.
#
# Unit : la commande ne renvoie pas de nombre et n'attend pas la fin du thread de travail. Elle immédiatement
# demande l'annulation. L'exécution s'arrête au prochain contrôle d'annulation ; pauses, points
# les arrêts et les attentes intégrées sont interrompus. Les actions du serveur déjà soumises avant l'annulation ne sont pas
# reculer.

# UO.Exec reçoit un paramètre de chaîne command. À l'intérieur de la ligne terminate se trouve une commande, et Harvest
# — son seul argument avec le nom de la procédure.
# Il s'agit de la même demande d'arrêt que UO.Terminate("Harvest"). Chat en jeu avec standard
# le préfixe est ,terminate Harvest.
# N'ajoutez pas le nom du fichier à la place du nom de la procédure sans le ::; séparateur. pour une sélection précise
# utilisez la forme de l’exemple précédent.

SUB StopGathering()
    VAR command = 'terminate Harvest'
    UO.Exec(command)
    UO.Print('Stop command sent')
END SUB
```

**Explication des paramètres et du déroulement:**

- UO.Exec reçoit un paramètre de chaîne command. À l'intérieur de la ligne terminate se trouve une commande et Harvest est son seul argument avec le nom de la procédure.
- Il s'agit de la même demande d'arrêt que UO.Terminate("Harvest"). Dans le chat de jeu, le préfixe standard est terminate Harvest.
- N'ajoutez pas le nom du fichier à la place du nom de la procédure sans le ::; séparateur. Pour une sélection précise, utilisez le formulaire de l’exemple précédent.

---

[ru](API-UO-Terminate) · [en](API-UO-Terminate-en) · [uk](API-UO-Terminate-uk) · [de](API-UO-Terminate-de) · [fr](API-UO-Terminate-fr) · [it](API-UO-Terminate-it) · [es](API-UO-Terminate-es) · [zh-tw](API-UO-Terminate-zh-tw) · [ja](API-UO-Terminate-ja) · [ko](API-UO-Terminate-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
