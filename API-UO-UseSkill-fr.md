# UO.UseSkill

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Demande au serveur d'utiliser la compétence par son nom. Exactement un paramètre : skillName. UO.UseSkill("Hiding") essaie de cacher son propre personnage. Si la compétence a besoin d'une cible, sélectionnez-la avec le viseur du jeu ou à l'avance avec une commande séparée WaitTargetObject.

## Syntaxe exacte

```text
UO.UseSkill(skillName:String) -> Integer
```

## Paramètres

- `skillName` — La ligne requise est le nom anglais exact de la compétence, par exemple "Hiding", "Anatomy" ou "Meditation". Le cas n’est pas important ; les espaces et les traits de soulignement ne sont pas automatiquement corrigés. Le numéro de compétence, serial, self, la distance, notoriety, maxZ et l'attente ne sont pas transférés ici. [Tous les noms] (Catalog.Skills.md).

## Retour

Integer : 1/TRUE - le client a accepté la demande ; 0/FALSE – nom inconnu ou panne locale. Il ne s’agit pas d’une réussite de compétence, d’une croissance de compétence ou d’un signe de furtivité. Pour la furtivité, lisez Hidden(). Vous pouvez écrire IF UO.UseSkill("Hiding") THEN ou comparer avec 1/TRUE. Un argument manquant ou supplémentaire est une erreur d'appel.

## Comportement

- Forme unique : UO.UseSkill(skillName). Il n'y a pas de deuxième paramètre ou de paramètres ultérieurs. La recherche, la cible et l'attente sont effectuées par d'autres commandes.
- Hiding et Meditation ne nécessitent pas la sélection d'un autre objet. Ne préparez pas WaitTargetObject pour eux : la rafale restante peut répondre à la vue du prochain étranger.
- Anatomy utilise une étendue. Appelez UseSkill("Anatomy") et sélectionnez le personnage avec la souris. Pour une réponse automatique, exécutez d'abord WaitTargetObject, puis UseSkill : vous ne manquerez ainsi pas la réponse rapide du serveur.
- UseSkill ne crée ni n'efface la file d'attente target. Si vous avez préparé une réponse, effacez-la CancelWaitTarget en cas d'échec/expiration du délai. N'exécutez pas d'autres scénarios d'observation en même temps.
- Poisoning, Provocation et d'autres compétences en plusieurs étapes nécessitent un traitement séparé de cibles/outils supplémentaires. Un objet présélectionné ne complète aucune compétence.
- Le nom dans le dictionnaire ne garantit pas une utilisation sans outil. L'exploitation minière nécessite un outil ; les sorts sont lancés par Cast. Les règles et le succès sont déterminés par le serveur.
- Une demande acceptée met à jour TicksSkill. L'équipe ne s'attend pas à de la furtivité, à des effets, à une augmentation des compétences ou à une consommation de file d'attente.

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. ConvertSkillName

Recherche un nom qui ne respecte pas la casse dans le dictionnaire intégré.

Ne convertit pas le numéro en titre.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ConvertSkillName`.

#### 2. UseSkillCore

Résout le nom, appelle bridge et met à jour TicksSkill lors de l'acceptation.

Ne recherche pas de caractère et ne modifie pas target.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `UseSkillCore`.

#### 3. UseSkill

Vérifie la connexion et transmet la requête GameActions.UseSkill au flux de jeu.

L'acceptation ne prouve pas le succès sur le serveur.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `UseSkill`.

Vous trouverez ci-dessous des scénarios autonomes. UseSkill reçoit toujours uniquement le nom.


## Exemples

### Masquer via Hiding

```vb
SUB Main()
    IF NOT UO.Connected() OrElse UO.Dead() OrElse UO.Hidden() THEN
        RETURN
    END IF
    IF NOT UO.UseSkill("Hiding") THEN
        UO.Print("Hiding request rejected")
        RETURN
    END IF
    # Un exemple de pause, pas un paramètre de compétence.
    WAIT(1000)
    IF UO.Hidden() THEN
        UO.Print("Character is hidden")
    ELSE
        UO.Print("Not hidden yet; check the game journal")
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Hiding est le seul argument. WAIT(1000) donne le temps de répondre ; Hidden lit le drapeau reçu. Rendre 1 de UseSkill ne signifie pas que vous vous êtes échappé.

### Anatomy avec une cible préparée séparément

```vb
SUB Main()
    # Tout d'abord, sélectionnez le personnage souhaité à l'aide du viseur du jeu.
    VAR mobile = ASC(UO.GetSerial("lasttarget"), 0)
    IF mobile <= 0 OrElse mobile >= 0x40000000 OrElse NOT UO.Exists(mobile) THEN
        RETURN
    END IF
    UO.CancelWaitTarget()
    TRY
        UO.WaitTargetObject(mobile)
        IF UO.UseSkill("Anatomy") THEN
            WAIT(1500)
        END IF
    FINALLY
        UO.CancelWaitTarget()
    END TRY
END SUB
```

**Explication des paramètres et du déroulement:**

- Anatomy est le seul paramètre UseSkill ; mobile fait référence à WaitTargetObject. ASC convertit la chaîne hex GetSerial en un nombre pour la vérification de la plage. 1500 - millisecondes à attendre dans l'exemple. Finally efface la file d'attente restante ; voir le résultat Anatomy dans le jeu.

### Meditation et surveillance du mana

```vb
SUB Main()
    IF NOT UO.Connected() OrElse UO.Dead() THEN
        RETURN
    END IF
    VAR before = UO.Mana()
    IF NOT UO.UseSkill("Meditation") THEN
        UO.Print("Meditation request rejected")
        RETURN
    END IF
    # N'interférez pas avec la méditation avec des mouvements ou d'autres activités.
    WAIT(2000)
    IF UO.Mana() > before THEN
        UO.Print("Mana increased")
    ELSE
        UO.Print("No mana increase observed yet")
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Meditation est appelé sans cible. before stocke le même mana, 2000 stocke la période d'observation. La croissance du mana peut avoir d’autres raisons ; Ce n’est pas une preuve de méditation ni une promesse d’un taux de récupération fixe.

## Skills / Навыки

[Skills / Навыки](Skill-Catalog)

---

[ru](API-UO-UseSkill) · [en](API-UO-UseSkill-en) · [uk](API-UO-UseSkill-uk) · [de](API-UO-UseSkill-de) · [fr](API-UO-UseSkill-fr) · [it](API-UO-UseSkill-it) · [es](API-UO-UseSkill-es) · [zh-tw](API-UO-UseSkill-zh-tw) · [ja](API-UO-UseSkill-ja) · [ko](API-UO-UseSkill-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
