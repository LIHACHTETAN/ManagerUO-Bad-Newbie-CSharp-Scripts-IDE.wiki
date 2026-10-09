# UO.UOSay

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Envoie au serveur une parole normale du personnage, par exemple une demande au banquier ou un ordre à un familier.

## Syntaxe exacte

```text
UO.UOSay(Text:Any) -> Unit
```

## Paramètres

- `Text` — Texte du message. Convertissez explicitement les nombres avec CStr ; noms et coordonnées ne sont pas remplacés automatiquement. Les guillemets délimitent le texte et ne sont pas envoyés.

## Retour

Unit : aucune valeur renvoyée. Appelez sur une ligne séparée ; le résultat n’est ni True/False, ni un serial, ni une quantité. La fin de l’appel ne confirme aucune réponse du serveur.

## Comportement

- Nécessite un personnage connecté. Le texte est envoyé comme parole normale sans interpréter le préfixe de commandes Basic. bank et Shadow follow me sont des exemples : adaptez-les au serveur et au nom du familier. Portée, droits et réaction du NPC dépendent du serveur. L’appel n’attend pas de gump et ne garantit aucune action.
- Les versions de protocole 2.0.0 et suivantes envoient de la parole Unicode ; les anciennes utilisent ASCII. SayU ne force pas Unicode sur un ancien protocole. Sans couleur explicite, SpeechHue du profil est utilisé ; 0xFFFF dans UO.UOSayColor le sélectionne aussi. Le texte n’est pas exécuté comme code.
- [UO.Print](API-UO-Print-fr) · [UO.CharPrint](API-UO-CharPrint-fr) · [UO.Say](API-UO-Say-fr) · [UO.ConColor](API-UO-ConColor-fr)

### Fonctions internes : de l’appel au résultat

Nécessite un personnage connecté. Le texte est envoyé comme parole normale sans interpréter le préfixe de commandes Basic. bank et Shadow follow me sont des exemples : adaptez-les au serveur et au nom du familier. Portée, droits et réaction du NPC dépendent du serveur. L’appel n’attend pas de gump et ne garantit aucune action.

#### 1. ExecuteClientApiCompatibility

Texte du message. Convertissez explicitement les nombres avec CStr ; noms et coordonnées ne sont pas remplacés automatiquement. Les guillemets délimitent le texte et ne sont pas envoyés.

Unit : aucune valeur renvoyée. Appelez sur une ligne séparée ; le résultat n’est ni True/False, ni un serial, ni une quantité. La fin de l’appel ne confirme aucune réponse du serveur.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. SendServerSpeech

Envoie au serveur une parole normale du personnage, par exemple une demande au banquier ou un ordre à un familier.

Nécessite un personnage connecté. Le texte est envoyé comme parole normale sans interpréter le préfixe de commandes Basic. bank et Shadow follow me sont des exemples : adaptez-les au serveur et au nom du familier. Portée, droits et réaction du NPC dépendent du serveur. L’appel n’attend pas de gump et ne garantit aucune action.

Source du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `SendServerSpeech`.

#### 3. Say

Texte du message. Convertissez explicitement les nombres avec CStr ; noms et coordonnées ne sont pas remplacés automatiquement. Les guillemets délimitent le texte et ne sont pas envoyés.

Les versions de protocole 2.0.0 et suivantes envoient de la parole Unicode ; les anciennes utilisent ASCII. SayU ne force pas Unicode sur un ancien protocole. Sans couleur explicite, SpeechHue du profil est utilisé ; 0xFFFF dans UO.UOSayColor le sélectionne aussi. Le texte n’est pas exécuté comme code.

Source du projet: `src/ClassicUO.Client/Game/GameActions.cs`; fonction `Say`.




## Exemples

### Demander au banquier

```vb
# Demander au banquier
#
# Envoie au serveur une parole normale du personnage, par exemple une demande au banquier ou un
# ordre à un familier.
#
# Unit : aucune valeur renvoyée. Appelez sur une ligne séparée ; le résultat n’est ni
# True/False, ni un serial, ni une quantité. La fin de l’appel ne confirme aucune réponse du
# serveur.

SUB Main()
    # Connected est vérifié avant l’envoi. bank est une parole, pas un nom API. Un NPC adapté à
    # proximité est généralement nécessaire ; remplacez la phrase selon votre serveur.

    IF UO.Connected() THEN
        UO.UOSay("bank")
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Connected est vérifié avant l’envoi. bank est une parole, pas un nom API. Un NPC adapté à proximité est généralement nécessaire ; remplacez la phrase selon votre serveur.

### Donner un ordre au familier nommé

```vb
# Donner un ordre au familier nommé
#
# Envoie au serveur une parole normale du personnage, par exemple une demande au banquier ou un
# ordre à un familier.
#
# Unit : aucune valeur renvoyée. Appelez sur une ligne séparée ; le résultat n’est ni
# True/False, ni un serial, ni une quantité. La fin de l’appel ne confirme aucune réponse du
# serveur.

SUB Main()
    # petName contient le nom du familier, Shadow ici. Il produit Shadow follow me, un ordre au
    # familier de vous suivre. UO.Follow, elle, déplace votre personnage.

    VAR petName = "Shadow"
    IF UO.Connected() THEN
        UO.UOSay(petName + " follow me")
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- petName contient le nom du familier, Shadow ici. Il produit Shadow follow me, un ordre au familier de vous suivre. UO.Follow, elle, déplace votre personnage.

### Demander la banque seulement en surcharge

```vb
# Demander la banque seulement en surcharge
#
# Envoie au serveur une parole normale du personnage, par exemple une demande au banquier ou un
# ordre à un familier.
#
# Unit : aucune valeur renvoyée. Appelez sur une ligne séparée ; le résultat n’est ni
# True/False, ni un serial, ni une quantité. La fin de l’appel ne confirme aucune réponse du
# serveur.

SUB Main()
    # RequestBankIfHeavy vérifie la connexion et une limite de poids positive connue. Seulement en
    # surcharge, il envoie bank et renvoie 1 pour indiquer une demande envoyée ; sinon 0. Ce
    # résultat appartient à l’auxiliaire, pas à la commande de parole.

    RETURN RequestBankIfHeavy()
END SUB

SUB RequestBankIfHeavy()
    IF NOT UO.Connected() THEN
        RETURN 0
    END IF
    VAR maximum = UO.MaxWeight()
    IF maximum <= 0 OR UO.Weight() < maximum THEN
        RETURN 0
    END IF
    UO.UOSay("bank")
    RETURN 1
END SUB
```

**Explication des paramètres et du déroulement:**

- RequestBankIfHeavy vérifie la connexion et une limite de poids positive connue. Seulement en surcharge, il envoie bank et renvoie 1 pour indiquer une demande envoyée ; sinon 0. Ce résultat appartient à l’auxiliaire, pas à la commande de parole.

---

[ru](API-UO-UOSay) · [en](API-UO-UOSay-en) · [uk](API-UO-UOSay-uk) · [de](API-UO-UOSay-de) · [fr](API-UO-UOSay-fr) · [it](API-UO-UOSay-it) · [es](API-UO-UOSay-es) · [zh-tw](API-UO-UOSay-zh-tw) · [ja](API-UO-UOSay-ja) · [ko](API-UO-UOSay-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
