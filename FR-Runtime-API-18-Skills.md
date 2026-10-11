[Українська](Runtime-API-18-Skills) · [Русский](RU-Runtime-API-18-Skills) · [English](EN-Runtime-API-18-Skills) · [Deutsch](DE-Runtime-API-18-Skills) · [Français](FR-Runtime-API-18-Skills) · [Italiano](IT-Runtime-API-18-Skills) · [Español](ES-Runtime-API-18-Skills) · [繁體中文](ZH-TW-Runtime-API-18-Skills) · [日本語](JA-Runtime-API-18-Skills) · [한국어](KO-Runtime-API-18-Skills)

# Runtime API - Compétences

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-getskillcap"></a>
### [UO.GetSkillCap](FR-UO-Topic-skills#uo-getskillcap)

[Compétences](FR-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getskillcurrentvalue"></a>
### [UO.GetSkillCurrentValue](FR-UO-Topic-skills#uo-getskillcurrentvalue)

[Compétences](FR-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getskilllockstate"></a>
### [UO.GetSkillLockState](FR-UO-Topic-skills#uo-getskilllockstate)

[Compétences](FR-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getskillvalue"></a>
### [UO.GetSkillValue](FR-UO-Topic-skills#uo-getskillvalue)

[Compétences](FR-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-setskilllockstate"></a>
### [UO.SetSkillLockState](FR-UO-Topic-skills#uo-setskilllockstate)

[Compétences](FR-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-skilllockstate"></a>
### [UO.SkillLockState](FR-UO-Topic-skills#uo-skilllockstate)

[Compétences](FR-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-skillval"></a>
### [UO.SkillVal](FR-UO-Topic-skills#uo-skillval)

[Compétences](FR-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-ticksskill"></a>
### [UO.TicksSkill](FR-UO-Topic-skills#uo-ticksskill)

[Compétences](FR-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-useskill"></a>
### [UO.UseSkill](FR-UO-Topic-skills#uo-useskill)

[Compétences](FR-UO-Topic-skills)

Envoie une demande d’utilisation d’un sort/compétence. La forme chaîne avec un argument renvoie 1 si le client accepte la demande et 0 si le nom est inconnu ou rejeté. Ceci ne constitue pas une confirmation d'un effet réussi sur le serveur. Le formulaire avec cible met d’abord la cible en file d’attente, puis distribue l’action. Formulaires compacts avec target=0/-1 recherche d'un caractère à l'aide de filtres ; explicite serial est utilisé directement. Le dernier flag UO.Wait/waitTarget permet d'attendre que la file d'attente cible soit consommée jusqu'à 1000 ms ; lorsque le délai d'attente se produit, 0 est renvoyé et la file d'attente est effacée. L'indicateur n'est pas une durée en millisecondes.
