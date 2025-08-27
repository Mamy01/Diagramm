# Diagramme séquence ajout d'une note

```mermaid
sequenceDiagram
    participant Utilisateur
    participant Navigateur
    participant Serveur

    Utilisateur->>Navigateur: Écrit une note et clique sur "Envoyer"
    Navigateur->>Serveur: POST https://studies.cs.helsinki.fi/exampleapp/new_note
    Note right of Navigateur: Le navigateur envoie la donnée de formulaire (champ texte) au serveur

    Serveur-->>Navigateur: Réponse avec HTTP 302 Redirection vers /notes
    Note right of Serveur: Le serveur sauvegarde la note et redirige

    Navigateur->>Serveur: GET https://studies.cs.helsinki.fi/exampleapp/notes
    Serveur-->>Navigateur: Retourne HTML de la page notes

    Navigateur->>Serveur: GET main.css
    Serveur-->>Navigateur: Fichier CSS

    Navigateur->>Serveur: GET main.js
    Serveur-->>Navigateur: Fichier JavaScript

    Navigateur->>Serveur: GET data.json
    Serveur-->>Navigateur: JSON (liste des notes mises à jour)

    Note right of Navigateur: Le navigateur exécute le JavaScript et affiche toutes les notes, y compris la nouvelle
