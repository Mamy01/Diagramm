sequenceDiagram
    participant Utilisateur
    participant Navigateur
    participant Serveur

    Utilisateur->>Navigateur: Accède à https://studies.cs.helsinki.fi/exampleapp/spa
    Navigateur->>Serveur: GET /spa
    Serveur-->>Navigateur: Retourne HTML (spa)

    Navigateur->>Serveur: GET main.css
    Serveur-->>Navigateur: Fichier CSS

    Navigateur->>Serveur: GET spa.js
    Serveur-->>Navigateur: Fichier JavaScript (SPA)

    Note right of Navigateur: Le navigateur exécute spa.js

    Navigateur->>Serveur: GET data.json
    Serveur-->>Navigateur: JSON (liste des notes existantes)

    Note right of Navigateur: spa.js construit dynamiquement la page et affiche les notes depuis le JSON
