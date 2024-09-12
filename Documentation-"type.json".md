# Documentation du fichier `type.json`

Le fichier `type.json` contient des informations relatives à un projet. Ce fichier peut être modifié manuellement pour ajuster les paramètres du projet, tels que le type de site, l'état actuel, la visibilité et les langages de programmation utilisés.

## Structure du fichier

Le fichier est structuré au format JSON et contient les clés suivantes :

### Clé: type<br />
- **Description**: <br />
     Définit le type de projet.<br />
- **Exemple**:<br />
     "type": "Game website"<br />

### Clé: state<br />
- **Description**: <br />
     Représente l'état actuel du projet.<br />
- **Valeurs possibles**:<br />
     1. "Stoped" : Le projet est abandonné.<br />
     2. "Standby" : Le projet est en pause.<br />
     3. "Development" : Le projet est en cours de développement.<br />
     4. "Finished" : Le projet est terminé.<br />
- **Exemple**:<br />
    "state": "StandBy"<br />

### Clé: visual<br />
- **Description**: <br />
     Détermine la visibilité du projet.<br />
- **Valeurs possibles**:<br />
     1. "hidden" : Le projet est masqué.<br />
     2. "visible" : Le projet est visible.<br />
- **Exemple**:<br />
     "visual": "hidden"<br />

### Clé: language<br />
- **Description**: <br />
    Liste les langages de programmation utilisés dans le projet.<br />
- **Valeurs possibles**:<br />
    - Chaîne de caractères listant un ou plusieurs langages de programmation, séparés par des barres obliques (/).<br />
- **Exemple**:<br />
    "language": "PHP/HTML/CSS/JS/SQL"<br /><br />


### So this is en complete exemple for the file "type.json":<br />
{<br />
    "type": "Game website",<br />
    "state": "Standby",<br />
    "visual": "hidden",<br />
    "language": "PHP/HTML/CSS/JS/SQL"<br />
}
