# File d'attente de mission (Waiting Queue)

## Description

Le système de file d'attente permet de conditionner le lancement d'une mission à la présence d'un nombre suffisant de joueurs dans une zone définie par un trigger. Une fois le seuil atteint, un compte à rebours s'affiche à l'écran de tous les joueurs avant d'exécuter le code souhaité (téléportation, spawn d'unités, briefing, etc.).

## Fonctionnement

### Déroulement général

1. Les joueurs entrent dans la zone du trigger.
2. Le système vérifie chaque seconde si le nombre de joueurs vivants dans la zone dépasse le seuil requis.
3. Une fois le seuil atteint, le compte à rebours démarre et s'affiche à l'écran de tous les joueurs.
4. À la fin du décompte, le code spécifié est exécuté et le système se désactive.

### Cas de sortie de zone

- Si des joueurs quittent la zone et que le seuil n'est plus atteint, le compte à rebours est **réinitialisé** à sa valeur d'origine.
- L'affichage passe en mode attente : `X/Y (Min Z)` indiquant le nombre de joueurs présents, le total connecté et le minimum requis.
- Le décompte reprendra dès que le seuil sera à nouveau atteint.

## Mise en place dans l'éditeur Eden

### Créer le trigger

1. Placez un **trigger** dans l'éditeur Eden à l'endroit où les joueurs devront se rassembler.
2. Définissez la taille et la forme du trigger selon la zone de rassemblement souhaitée.
3. Dans l'onglet **Activation**, configurez le trigger sur :
   - **Activé par :** `Tout joueur`
   - **Activation :** `Présent`
   - **Répétable :** `Oui`
   - **Serveur :** `Oui`

Dans le champ **Condition** du trigger, laissez par défaut:

```sqf
this
```
Dans le champ **Activation**, appelez la fonction :

```sqf
[thisTrigger, thisList, { /* votre code ici */ }, [], 0.5, 10] call AR_missions_fnc_waitingQueue;
```
**Attention `thisTrigger` et `thisList` sont des paramètres obligatoires.**

Dans le champ **Sur Désactivation**, appelez la même fonction (elle se chargera de retirer le handler) :

```sqf
[thisTrigger, thisList] call AR_missions_fnc_waitingQueue;
```
_Vous pouvez aussi si vous le souhaitez exécutez du code sur la désactivation mais cela n'est pas recommandé._

## Paramètres

| Paramètre | Type | Obligatoire | Défaut | Description |
|---|---|---|---|---|
| `_thisTrigger` | `OBJECT` | Oui | `objNull` | Le trigger servant de zone de rassemblement. |
| `_thisList` | `ARRAY` | Oui | `[]` | Liste des entités présentes dans le trigger (utiliser `thisList`). |
| `_code` | `CODE` | Non | `{}` | Code à exécuter une fois le compte à rebours terminé. |
| `_codeArgs` | `ARRAY` | Non | `[]` | Arguments passés au code via `_this`. |
| `_percentageNecessary` | `NUMBER` | Non | `0.51` | Pourcentage de joueurs connectés requis (entre `0.1` et `1`). |
| `_waitTime` | `NUMBER` | Non | `10` | Durée du compte à rebours en secondes (minimum `1`). |

## Exemples

### Exemple basique

Lance un `systemChat` quand 51% des joueurs sont dans la zone, après 10 secondes de décompte :

```sqf
// Sur Activation
[thisTrigger, thisList, {
    systemChat "La mission commence !";
}, []] call AR_missions_fnc_waitingQueue;

// Sur Désactivation
[thisTrigger, thisList] call AR_missions_fnc_waitingQueue;
```

### Exemple avec arguments personnalisés

Téléporte tous les joueurs sur un marqueur quand 75% des joueurs sont présents, avec un décompte de 15 secondes :

```sqf
// Sur Activation
[thisTrigger, thisList, {
    params ["_marker"];
    {
        _x setPos (getMarkerPos _marker);
    } forEach allPlayers;
    systemChat "Téléportation effectuée !";
}, ["marker_depart"], 0.75, 15] call AR_missions_fnc_waitingQueue;

// Sur Désactivation
[thisTrigger, thisList] call AR_missions_fnc_waitingQueue;
```
## Le cas du multijoueur

En interne, la fonction prend en charge le multijoueur : la détection des joueurs est exécutée côté serveur, tandis que l'affichage du compte à rebours et le son de notification sont envoyés à chaque client via `remoteExec`.

En revanche, le code passé en paramètre (`_code`) n'est **pas** automatiquement exécuté en multijoueur. Il s'exécute uniquement là où le trigger est évalué (serveur). C'est au Game Master de gérer la localité de son script si celui-ci doit produire des effets côté client (téléportation, UI, etc.), par exemple en utilisant `remoteExec` dans le code fourni.

## Notes et limitations

- La fonction ne peut gérer qu'**une seule mission à la fois** via la variable `missionStatus`. Une fois le code exécuté, le statut passe à `"started"` et le système ne se redéclenchera plus.
- Le pourcentage est automatiquement corrigé à `0.5` s'il est en dehors de la plage `0.1` – `1`.
- Le temps d'attente est corrigé à `10` s'il est inférieur à `1`.
- Le trigger doit être configuré en **répétable** pour que la désactivation (sortie de zone) puisse réinitialiser le handler.

## FAQ

**Le compte à rebours se relance en boucle, pourquoi ?**
Vérifiez que le champ **Sur Désactivation** du trigger appelle bien la fonction. Sans cela, le handler n'est pas retiré quand les joueurs quittent la zone.

**Peut-on utiliser plusieurs files d'attente en même temps ?**
Non, le système utilise une variable globale `missionStatus` partagée. Une seule file d'attente peut fonctionner à la fois.

**Le décompte ne se lance pas malgré suffisamment de joueurs, que faire ?**
Assurez-vous que le trigger est bien activé par `Tout joueur` et que le pourcentage demandé est cohérent avec le nombre de joueurs connectés. Par exemple, avec 2 joueurs et un seuil de `0.51`, il faut au moins 2 joueurs dans la zone.

