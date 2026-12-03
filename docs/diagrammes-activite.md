# Diagrammes d'activité — BiblioTech

Ce document présente les principaux parcours des deux profils de l'application : **Étudiant** et **Gestionnaire**.

Les diagrammes sont écrits en Mermaid. GitHub les affiche directement dans les fichiers Markdown.

## 1. Diagramme d'activité — Espace Étudiant

L'étudiant crée son compte ou se connecte depuis la page de connexion unique. Après authentification, il accède au catalogue pour rechercher, filtrer et consulter les fiches des ouvrages. Son espace est limité à la consultation : il ne peut ni ajouter, ni modifier, ni supprimer un livre, ni gérer les exemplaires.

```mermaid
flowchart TD
    A([Début]) --> B[Ouvrir BiblioTech]
    B --> C[Afficher la page de connexion]
    C --> D{Possède déjà un compte ?}
    D -->|Non| E[Créer un compte étudiant]
    E --> F[Valider les informations]
    F --> G{Inscription valide ?}
    G -->|Non| E
    G -->|Oui| H[Ouvrir une session étudiant]
    D -->|Oui| I[Saisir e-mail et mot de passe]
    I --> J{Identifiants corrects ?}
    J -->|Non| C
    J -->|Oui| K[Ouvrir une session étudiant]
    H --> L[Afficher le catalogue]
    K --> L
    L --> M[Rechercher un ouvrage ou appliquer des filtres]
    M --> N[Afficher les résultats]
    N --> O{Choisir un ouvrage ?}
    O -->|Oui| P[Consulter la fiche et la disponibilité]
    P --> Q{Poursuivre la consultation ?}
    Q -->|Oui| L
    Q -->|Non| R[Se déconnecter]
    O -->|Non| Q
    R --> S([Fin])
```

### Fonctionnalités accessibles à l'étudiant

- Créer un compte étudiant et se connecter.
- Consulter le catalogue et les couvertures des ouvrages.
- Rechercher par titre, auteur ou ISBN.
- Filtrer les ouvrages, notamment selon leur disponibilité.
- Consulter les informations détaillées d'un ouvrage.
- Se déconnecter.

**Limitation du profil :** l'étudiant dispose d'un accès en consultation uniquement. Les opérations de gestion du catalogue et du stock sont réservées au gestionnaire.

## 2. Diagramme d'activité — Espace Gestionnaire

Le gestionnaire se connecte à l'aide de son compte précréé. Il peut consulter le catalogue et les statistiques, ajouter un ouvrage par scan du code-barres ou par saisie manuelle, modifier ses informations bibliographiques, supprimer un ouvrage, ainsi qu'enregistrer un emprunt ou un retour.

```mermaid
flowchart TD
    A([Début]) --> B[Ouvrir BiblioTech]
    B --> C[Afficher la page de connexion]
    C --> D[Saisir e-mail et mot de passe]
    D --> E{Identifiants gestionnaire corrects ?}
    E -->|Non| C
    E -->|Oui| F[Ouvrir l'espace Gestionnaire]
    F --> G[Afficher le catalogue et les statistiques]
    G --> H{Choisir une opération}

    H -->|Consulter| I[Rechercher ou filtrer les ouvrages]
    I --> G

    H -->|Ajouter| J[Ouvrir le formulaire d'ajout]
    J --> K{Mode de saisie}
    K -->|Scanner| L[Scanner le code-barres ISBN]
    L --> M[Récupérer les métadonnées du livre]
    K -->|Manuel| N[Saisir les informations du livre]
    M --> O[Vérifier et compléter les informations]
    N --> O
    O --> P[Saisir le nombre total et emprunté]
    P --> Q{ISBN déjà présent ?}
    Q -->|Oui| J
    Q -->|Non| R[Enregistrer le livre]
    R --> Z[Recalculer les exemplaires disponibles et le statut]

    H -->|Modifier| S[Choisir un ouvrage et modifier sa fiche]
    S --> T[Enregistrer les changements]
    T --> Z

    H -->|Supprimer| U[Choisir un ouvrage]
    U --> V{Confirmer la suppression ?}
    V -->|Non| G
    V -->|Oui| W[Supprimer l'ouvrage]
    W --> G

    H -->|Emprunt| X[Choisir un ouvrage]
    X --> Y{Exemplaire disponible ?}
    Y -->|Non| G
    Y -->|Oui| AA[Ajouter un exemplaire au nombre emprunté]
    AA --> Z

    H -->|Retour| AB[Choisir un ouvrage]
    AB --> AC{Un exemplaire est emprunté ?}
    AC -->|Non| G
    AC -->|Oui| AD[Retirer un exemplaire du nombre emprunté]
    AD --> Z

    Z --> AE[Mettre à jour le catalogue et les statistiques]
    AE --> G
    G --> AF{Terminer la session ?}
    AF -->|Non| H
    AF -->|Oui| AG[Se déconnecter]
    AG --> AH([Fin])
```

### Règle de calcul automatique de la disponibilité

La disponibilité n'est pas modifiée manuellement. Elle est calculée à partir du nombre total d'exemplaires et du nombre d'exemplaires empruntés :

`Exemplaires disponibles = Total des exemplaires - Exemplaires empruntés`

- Si le nombre d'exemplaires disponibles est supérieur à zéro, le statut est **Disponible**.
- Si le nombre d'exemplaires disponibles est égal à zéro, le statut est **Indisponible**.
- Lors d'un emprunt, le nombre d'exemplaires empruntés augmente et la disponibilité est recalculée.
- Lors d'un retour, le nombre d'exemplaires empruntés diminue et la disponibilité est recalculée.

Le catalogue et les statistiques sont ainsi actualisés à partir des quantités enregistrées.

## 3. Synthèse des droits d'accès

| Fonctionnalité | Étudiant | Gestionnaire |
|---|:---:|:---:|
| Se connecter | Oui | Oui |
| Créer un compte étudiant | Oui | Non |
| Consulter le catalogue | Oui | Oui |
| Rechercher et filtrer | Oui | Oui |
| Consulter une fiche ouvrage | Oui | Oui |
| Ajouter un ouvrage | Non | Oui |
| Modifier une fiche ouvrage | Non | Oui |
| Supprimer un ouvrage | Non | Oui |
| Enregistrer un emprunt ou un retour | Non | Oui |
| Gérer manuellement le statut de disponibilité | Non | Non |

