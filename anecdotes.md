sequenceDiagram
    participant Utilisateur
    participant Navigateur
    participant Serveur

    Utilisateur->>Navigateur: Écrit une note et clique sur "Save"
    
    Note right of Navigateur: JS intercepte l'événement submit et empêche le rechargement
    
    Navigateur->>Serveur: POST /new_note_spa (données JSON avec le contenu de la note)
    Serveur-->>Navigateur: 201 Created (confirmation que la note est sauvegardée)
    
    Note right of Serveur: Le serveur ajoute la note et renvoie un statut de succès

    Note right of Navigateur: JS met à jour directement le DOM → la nouvelle note apparaît sans recharger la page
