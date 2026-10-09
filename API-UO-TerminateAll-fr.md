# UO.TerminateAll

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Demande un arrêt d'urgence de tous les scripts Basic actifs pour ce client : procédures individuelles, scripts réguliers, Autoload et exemples intégrés. Annule les procédures en attente, y compris celles en attente de préparation d'un fichier et de redémarrage du débogueur, afin qu'elles ne s'exécutent pas après avoir été arrêtées.

## Syntaxe exacte

```text
UO.TerminateAll() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit : aucun résultat. La commande demande l'annulation de toutes les exécutions en cours et rend le contrôle au code appelant s'il n'a pas lui-même été annulé. Les threads de travail sont nettoyés après le déclenchement de leurs contrôles d'annulation.

## Comportement

- La syntaxe exacte est UO.TerminateAll(), sans espace dans le nom ni argument. UO.Terminate("all") est pris en charge comme entrée alternative compatible.
- Arrête les procédures en cours, les procédures mises en pause et avec point d'arrêt manuellement, les attentes intégrées et les exécutions retardées enregistrées. Il est sécuritaire de rappeler lorsqu’il n’y a pas de travail.
- La suppression des sites touristiques locaux et des itinéraires automatiques prend en compte leurs propriétaires. Le parcours restant du script arrêté est annulé sur le thread de jeu ; le nouvel itinéraire de l'utilisateur qui l'a remplacé est enregistré. Les packages de mouvements déjà envoyés ne sont pas annulés.
- Si vous appelez une commande depuis un SUB en cours d'exécution, ce SUB est également annulé : les lignes après TerminateAll() ne doivent pas être exécutées. Le client partagé et sa connexion réseau continuent de fonctionner.
- La case à cocher pour un lancement simultané ne bloque pas la commande. Pour éviter que la clé de secours ne dépende du lancement d'un autre SUB, utilisez la macro-action Basic Command avec le texte UO.TerminateAll().
- La commande s'applique aux scripts Basic de ce client. Il ne désactive pas les services AutoLoot/AutoBuy/AutoSell individuels dans Bad Newbie et n'affecte aucun autre client en cours d'exécution.
- L'annulation n'annule pas les actions déjà envoyées au serveur. Le code de plug-in natif tiers sans prise en charge de l'annulation ne peut pas être détruit en toute sécurité avec le flux. Les nouveaux démarrages explicites après l'exécution de la commande sont autorisés ; lorsque la case est cochée, ils attendent que l'espace se libère dans le sens où la tentative est ignorée plutôt que mise en file d'attente jusqu'à ce que le nettoyage soit terminé.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. TerminateAll

Demande un arrêt d'urgence de tous les scripts Basic actifs pour ce client : procédures individuelles, scripts réguliers, Autoload et exemples intégrés. Annule les procédures en attente, y compris celles en attente de préparation d'un fichier et de redémarrage du débogueur, afin qu'elles ne s'exécutent pas après avoir été arrêtées.

Formulaires enregistrés :
```text
UO.TerminateAll() -> Unit
```

La syntaxe exacte est UO.TerminateAll(), sans espace à l'intérieur du nom ni argument. UO.Terminate("all") est pris en charge comme entrée alternative compatible.

Fragment testé C# :
```csharp
public void TerminateAll() => bridge.Terminate("all");
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `TerminateAll`.

#### 2. Terminate

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Arrête les procédures en cours, les procédures mises en pause et avec point d'arrêt manuellement, les attentes intégrées et les exécutions retardées enregistrées. Il est sécuritaire de rappeler lorsqu’il n’y a pas de travail.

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

Unit : aucun résultat. La commande demande l'annulation de toutes les exécutions en cours et rend le contrôle au code appelant s'il n'a pas lui-même été annulé. Les threads de travail sont nettoyés après le déclenchement de leurs contrôles d'annulation.


## Exemples

### Attribuer une clé de secours générale

```text
UO.TerminateAll()
```

**Explication des paramètres et du déroulement:**

- Il n'y a pas de paramètres. Collez la ligne dans la macro avec l'action Basic Command, attribuez un raccourci clavier pratique et enregistrez.
- En cliquant dessus, l'annulation est envoyée directement à tous les scripts. Aucun SUB supplémentaire n'est créé, donc la désactivation des procédures simultanées n'interfère pas avec l'arrêt.
- La même commande est disponible dans le chat : ,terminateall avec le préfixe standard virgule.

### Empêcher tous les scripts de vérifier à l'intérieur d'un script de travail

```vb
# Empêcher tous les scripts de vérifier à l'intérieur d'un script de travail
#
# Demande un arrêt d'urgence de tous les scripts Basic actifs de ce client : individuel
# procédures, scripts réguliers, Autoload et exemples intégrés. Annule les lancements en attente
# routines, y compris celles qui attendent de préparer le fichier et de redémarrer le débogueur pour qu'elles ne le fassent pas
# démarré après s'être arrêté.
#
# Unit : aucun résultat. La commande demande l'annulation de toutes les exécutions en cours et rend le contrôle
# au code appelant, à moins qu'il n'ait lui-même été annulé. Les threads de travail sont nettoyés après
# déclenchant leurs chèques d'annulation.

SUB Main()
    # TerminateAll n’a aucun paramètre. La condition UO.Dead() vérifie la mort du personnage avant le prochain
    # itération.
    # Lorsque la condition est remplie, le Main actuel et les exécutions restantes du Basic sont annulés. Message Print
    # situé avant l'arrêt, car après cela, le code de cette procédure s'arrête.
    # WAIT(250) spécifie la pause 250 en millisecondes entre les vérifications dans cet exemple. La commande d'arrêt n'est pas
    # modifie la durée des pauses normales du script.

    VAR cycle
    FOR cycle = 1 TO 10
        IF UO.Dead() THEN
            UO.Print('Character is dead: stopping all Basic scripts')
            UO.TerminateAll()
        END IF
        # C'est ici qu'une itération sûre de votre travail est effectuée.
        WAIT(250)
    NEXT
END SUB
```

**Explication des paramètres et du déroulement:**

- TerminateAll n’a aucun paramètre. La condition UO.Dead() vérifie la mort du personnage avant la prochaine itération.
- Lorsque la condition est remplie, le Main actuel et les exécutions restantes du Basic sont annulés. Le message Print se situe avant l'arrêt, car après celui-ci le code de cette procédure s'arrête.
- WAIT(250) spécifie la pause 250 en millisecondes entre les vérifications dans cet exemple. La commande stop ne modifie pas la durée des pauses normales du script.

### Forme compatible avec all

```vb
# Forme compatible avec all
#
# Demande un arrêt d'urgence de tous les scripts Basic actifs de ce client : individuel
# procédures, scripts réguliers, Autoload et exemples intégrés. Annule les lancements en attente
# routines, y compris celles qui attendent de préparer le fichier et de redémarrer le débogueur pour qu'elles ne le fassent pas
# démarré après s'être arrêté.
#
# Unit : aucun résultat. La commande demande l'annulation de toutes les exécutions en cours et rend le contrôle
# au code appelant, à moins qu'il n'ait lui-même été annulé. Les threads de travail sont nettoyés après
# déclenchant leurs chèques d'annulation.

# Cette notation alternative utilise UO.Terminate avec un paramètre subrutineName="all".
# C'est l'équivalent de UO.TerminateAll().
# La chaîne all est une valeur spéciale et non le nom de la procédure qui doit être déclarée. Annulé
# et EmergencyStop.
# Pour la clé de jeu d'urgence, utilisez la commande sur une ligne du premier exemple : séparer
# la procédure EmergencyStop elle-même est soumise à l'interdiction des parcours parallèles.

SUB EmergencyStop()
    UO.Print('Stopping all Basic scripts')
    UO.Terminate('all')
END SUB
```

**Explication des paramètres et du déroulement:**

- Cette notation alternative utilise UO.Terminate avec un paramètre subrutineName="all". C'est l'équivalent de UO.TerminateAll().
- La chaîne all est une valeur spéciale et non le nom de la procédure qui doit être déclarée. EmergencyStop est également annulé.
- Pour la touche de jeu d'urgence, utilisez la commande sur une ligne du premier exemple : la procédure distincte EmergencyStop est elle-même soumise à l'interdiction des exécutions parallèles.

### Arrêter le fonctionnement général si un objet requis devient indisponible

```vb
# Arrêter le fonctionnement général si un objet requis devient indisponible
#
# Demande un arrêt d'urgence de tous les scripts Basic actifs de ce client : individuel
# procédures, scripts réguliers, Autoload et exemples intégrés. Annule les lancements en attente
# routines, y compris celles qui attendent de préparer le fichier et de redémarrer le débogueur pour qu'elles ne le fassent pas
# démarré après s'être arrêté.
#
# Unit : aucun résultat. La commande demande l'annulation de toutes les exécutions en cours et rend le contrôle
# au code appelant, à moins qu'il n'ait lui-même été annulé. Les threads de travail sont nettoyés après
# déclenchant leurs chèques d'annulation.

# GetSerial sauvegarde serial de l'objet recherché, ici son propre sac à dos. Exists=0
# signifie que cet objet est actuellement inconnu du client.
# TerminateAll est appelé sans arguments uniquement lorsque la condition sélectionnée n'est pas respectée. Cette politique
# arrête toutes les procédures, pas seulement le travail avec ce sac à dos.
# Tout d'abord, le motif de l'arrêt s'affiche. Une fois la demande d'annulation effectuée, la procédure en cours prend également fin ;
# on ne peut pas compter sur la prochaine action.

SUB GuardBackpack()
    VAR bag = UO.GetSerial('backpack')
    IF UO.Exists(bag) = 0 THEN
        UO.Print('Required backpack is unavailable: stopping all scripts')
        UO.TerminateAll()
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- GetSerial sauvegarde serial de l'objet recherché, ici son propre sac à dos. Exists=0 signifie que cet objet est actuellement inconnu du client.
- TerminateAll est appelé sans arguments uniquement lorsque la condition sélectionnée n'est pas respectée. Cette politique arrête toutes les procédures, pas seulement le travail sur un sac à dos donné.
- Tout d'abord, le motif de l'arrêt s'affiche. Une fois la demande d'annulation effectuée, la procédure en cours prend également fin ; on ne peut pas compter sur la prochaine action.

---

[ru](API-UO-TerminateAll) · [en](API-UO-TerminateAll-en) · [uk](API-UO-TerminateAll-uk) · [de](API-UO-TerminateAll-de) · [fr](API-UO-TerminateAll-fr) · [it](API-UO-TerminateAll-it) · [es](API-UO-TerminateAll-es) · [zh-tw](API-UO-TerminateAll-zh-tw) · [ja](API-UO-TerminateAll-ja) · [ko](API-UO-TerminateAll-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
