# 🏥 MedAppoint — Gestion des Rendez-vous Médicaux (Java RMI & EJB)

> **Module :** Applications Réparties (Master M2I — Semestre 3)  
> **Sujet :** Groupe 6 — Gestion des rendez-vous médicaux  
> **Travail en binôme :** Développeur A (`Binôme 1`) & Développeur B (`Binôme 2`)

---

## 📋 1. Contexte et Objectifs

**MedAppoint** est une application répartie d'entreprise conçue en **Java** combinant deux architectures complémentaires autour d'une **base de données relationnelle unique** :

- **Java RMI + JDBC** pour les services externes à faible latence destinés aux **Patients**.
- **EJB 3 / Jakarta EE (WildFly) + JPA** pour les services métier critiques, transactionnels et sécurisés destinés aux **Médecins** et **Secrétaires / Administrateurs**.

Toute opération effectuée par une technologie (ex. réservation d'un créneau par un patient via RMI) est immédiatement visible par l'autre (ex. consultation du planning par le médecin via EJB/WildFly).

---

## 🏗️ 2. Architecture Générale

```mermaid
flowchart TB
    subgraph Clients["🖥️ Machines Clientes"]
        C1["Client Patient<br/>(CLI / Swing / JavaFX)"]
        C2["Client Médecin & Secrétaire<br/>(CLI / Swing / JavaFX)"]
    end

    subgraph RMI_Server["☕ Serveur Java RMI (Standalone)"]
        Reg["RMI Registry (Port 1099)"]
        AuthRMI["AuthRemoteImpl<br/>(Tokens de session)"]
        PatRMI["PatientRendezVousImpl<br/>(JDBC + Transactions explicites)"]
        Reg --> AuthRMI
        Reg --> PatRMI
    end

    subgraph WildFly["🦅 Serveur d'Applications WildFly (EJB)"]
        Elytron["Sécurité Elytron<br/>(@RolesAllowed)"]
        PlanEJB["PlanningServiceBean<br/>(CMT: REQUIRED)"]
        ConsEJB["ConsultationServiceBean<br/>(JPA / EntityManager)"]
        AdminEJB["AdminServiceBean<br/>(Statistiques & Comptes)"]
        AuditEJB["AuditServiceBean<br/>(CMT: REQUIRES_NEW)"]
        PlanEJB --> AuditEJB
        Elytron -.-> PlanEJB
        Elytron -.-> ConsEJB
        Elytron -.-> AdminEJB
    end

    DB[("🗄️ Base de Données Relationnelle Commune<br/>(PostgreSQL / MySQL)")]

    C1 -->|"Appels RMI (JRMP)"| Reg
    C2 -->|"Appels EJB (JNDI / HTTP-Remoting)"| WildFly
    PatRMI -->|"JDBC (Connection, FOR UPDATE)"| DB
    AuthRMI -->|"JDBC"| DB
    PlanEJB -->|"JPA / JTA DataSource"| DB
    ConsEJB -->|"JPA / JTA DataSource"| DB
    AdminEJB -->|"JPA / JTA DataSource"| DB
    AuditEJB -->|"JPA / JTA (Nouvelle Tx)"| DB
```

---

## 👥 3. Répartition des Acteurs et Justification (RMI vs EJB)

| Acteur | Technologie | Fonctionnalités principales | Justification technique & métier |
| :--- | :--- | :--- | :--- |
| **Patient** | **Java RMI** (JDBC) | • S'inscrire et s'authentifier (jeton de session)<br>• Rechercher des médecins et créneaux libres<br>• Prendre, modifier ou annuler un rendez-vous<br>• Consulter son historique | Opérations ciblées et rapides à faible latence adaptées à un client externe léger sans nécessiter la lourdeur d'un conteneur Jakarta EE complet. |
| **Médecin** | **EJB / WildFly** (JPA) | • Ouvrir / fermer ses créneaux de disponibilité<br>• Consulter son planning journalier<br>• Valider un RDV et rédiger un diagnostic / ordonnance<br>• Déclarer une absence urgente (annulation en cascade) | Règles métier critiques, confidentialité stricte des données médicales (`@RolesAllowed`), et transactions complexes gérées par le conteneur (CMT). |
| **Secrétaire / Admin** | **EJB / WildFly** (JPA) | • Gérer les comptes médecins et spécialités<br>• Gérer le planning global du cabinet<br>• Reprogrammer ou annuler des RDV en masse<br>• Consulter les statistiques d'activité | Exige un contrôle d'accès rigoureux par rôles (`ADMIN`, `SECRETAIRE`) et des transactions atomiques lors de la réorganisation des plannings. |

---

## 🗄️ 4. Modèle de Données (Base Commune)

```mermaid
erDiagram
    UTILISATEURS ||--o| MEDECINS : "est (si role=MEDECIN)"
    UTILISATEURS ||--o{ RENDEZ_VOUS : "prend (patient_id)"
    UTILISATEURS ||--o{ LOGS_AUDIT : "génère"
    MEDECINS ||--o{ CRENEAUX : "possède"
    MEDECINS ||--o{ RENDEZ_VOUS : "reçoit"
    CRENEAUX ||--o| RENDEZ_VOUS : "associé à"
    RENDEZ_VOUS ||--o| CONSULTATIONS : "donne lieu à"

    UTILISATEURS {
        bigint id PK
        varchar nom
        varchar prenom
        varchar email UK
        varchar mot_de_passe_hash
        varchar role "PATIENT | MEDECIN | SECRETAIRE"
        varchar telephone
    }
    MEDECINS {
        bigint utilisateur_id PK,FK
        varchar specialite
        varchar numero_ordre UK
        decimal tarif_consultation
    }
    CRENEAUX {
        bigint id PK
        bigint medecin_id FK
        timestamp date_heure_debut
        timestamp date_heure_fin
        varchar statut "LIBRE | RESERVE | INDISPONIBLE"
    }
    RENDEZ_VOUS {
        bigint id PK
        bigint patient_id FK
        bigint medecin_id FK
        bigint creneau_id FK,UK
        timestamp date_creation
        varchar statut "CONFIRME | ANNULE | TERMINE"
        varchar motif
    }
    CONSULTATIONS {
        bigint id PK
        bigint rendez_vous_id FK,UK
        text diagnostic
        text prescription
        timestamp date_consultation
    }
    LOGS_AUDIT {
        bigint id PK
        varchar action
        bigint utilisateur_id FK
        timestamp date_action
        text details
    }
```

---

## 🔄 5. Scénarios Transactionnels Obligatoires

### Scénario 1 : Transaction explicite JDBC via Java RMI (Prise de RDV Patient)

```mermaid
sequenceDiagram
    actor Patient
    participant ClientRMI
    participant ServeurRMI
    participant BDD as Base de données (JDBC)

    Patient->>ClientRMI: Confirmer réservation (creneauId)
    ClientRMI->>ServeurRMI: prendreRendezVous(token, creneauId, motif)
    ServeurRMI->>ServeurRMI: Vérifier SessionToken & rôle PATIENT
    ServeurRMI->>BDD: connection.setAutoCommit(false)
    ServeurRMI->>BDD: SELECT statut FROM creneaux WHERE id=? FOR UPDATE
    alt Créneau == LIBRE
        ServeurRMI->>BDD: INSERT INTO rendez_vous (...)
        ServeurRMI->>BDD: UPDATE creneaux SET statut='RESERVE' WHERE id=?
        ServeurRMI->>BDD: connection.commit()
        ServeurRMI-->>ClientRMI: RendezVousDTO (Confirmé)
    else Créneau déjà RESERVE / Erreur SQL
        ServeurRMI->>BDD: connection.rollback()
        ServeurRMI-->>ClientRMI: CreneauIndisponibleException
    end
```

### Scénario 2 : Transaction CMT via EJB WildFly (Absence Médecin & Audit `REQUIRES_NEW`)

```mermaid
sequenceDiagram
    actor Medecin
    participant PlanEJB as PlanningServiceBean (REQUIRED)
    participant AuditEJB as AuditServiceBean (REQUIRES_NEW)
    participant BDD as Base de données (JPA)

    Medecin->>PlanEJB: declarerAbsence(medecinId, date)
    Note over PlanEJB: Début Tx1 (REQUIRED)
    PlanEJB->>BDD: Passer les créneaux du jour à INDISPONIBLE
    loop Pour chaque RDV confirmé du jour
        PlanEJB->>AuditEJB: loggerAction("ANNULATION_RDV", ...)
        Note over AuditEJB: Suspend Tx1, Démarre Tx2 (REQUIRES_NEW)
        AuditEJB->>BDD: INSERT INTO logs_audit (...)
        AuditEJB-->>PlanEJB: Commit Tx2 (Persistant même si Tx1 échoue)
        PlanEJB->>BDD: Passer RDV à ANNULE
    end
    alt Exception simulée ou erreur sur le 3ème RDV
        PlanEJB->>BDD: Rollback Tx1 (Créneaux & RDV restaurés)
        Note over BDD: logs_audit créés par Tx2 restent en base !
    else Tout réussit
        PlanEJB->>BDD: Commit Tx1
    end
```

---

## 🤝 6. Organisation du Travail en Binôme

Le projet est structuré en modules indépendants pour permettre un développement parallèle efficace entre les deux membres du binôme :

### 👤 Développeur A (Moi) — *Pôle Socle, Java RMI & Client Patient*
1. **Conception partagée (avec Binôme B)** : Validation du schéma BDD (`database/`) et des contrats dans `med-common/`.
2. **Module `med-rmi-server`** :
   - Mise en place du registre RMI (`LocateRegistry.createRegistry(1099)`).
   - Service d'authentification (`AuthRemoteImpl`) avec gestion de `SessionToken` en mémoire et expiration.
   - Service patient (`PatientRendezVousImpl`) avec pool JDBC et **Scénario transactionnel 1** (`setAutoCommit(false)`, `FOR UPDATE`, `commit()`, `rollback()`).
   - Gestion des exceptions distantes et de sécurité.
3. **Module `med-clients/client-patient-rmi`** :
   - Client complet permettant l'inscription, la connexion, la recherche de médecins/créneaux, la prise/annulation de RDV et la consultation de l'historique.

### 👤 Développeur B (Mon Collègue) — *Pôle EJB WildFly, Sécurité & Client Staff*
1. **Conception partagée (avec Binôme A)** : Scripts SQL (`database/schema.sql`, `seed.sql`) et configuration DataSource WildFly.
2. **Module `med-ejb-server`** :
   - Entités JPA (`persistence.xml` avec `<shared-cache-mode>NONE</shared-cache-mode>`).
   - Session Beans `@Stateless` : `PlanningServiceBean`, `ConsultationServiceBean`, `AdminServiceBean`, `AuditServiceBean`.
   - **Scénario transactionnel 2** (`REQUIRED` + `REQUIRES_NEW` + `@ApplicationException(rollback = true)`).
   - Sécurité déclarative `@RolesAllowed({"MEDECIN"})` / `@RolesAllowed({"MEDECIN", "SECRETAIRE"})` + configuration Elytron sur WildFly.
3. **Module `med-clients/client-staff-ejb`** :
   - Client JNDI/EJB authentifié pour le parcours **Médecin** (planning, absence, ordonnances) et **Secrétaire** (gestion comptes, statistiques).

### 🔗 Travail Commun (Fin de sprint)
- Tests d'intégration croisés (**Visibilité RMI ↔ EJB** sur la même base de données).
- Rédaction des livrables UML (`docs/`) et préparation de la **démonstration fonctionnelle**.

> 📊 **Suivi de l'avancement :** Consultez [PROGRESS.md](PROGRESS.md) pour les checklists détaillées et l'état d'avancement du binôme.

---

## 📁 7. Structure du Projet

```text
Projet/
├── README.md                        # Documentation principale & architecture
├── PROGRESS.md                      # Suivi d'avancement du binôme & checklists
├── pom.xml                          # POM parent Maven multi-modules
├── database/                        # Scripts SQL (DDL, données de test)
│   └── README.md
├── docs/                            # Diagrammes UML (Cas d'utilisation, Classes, BDD) & scénario démo
│   └── README.md
├── med-common/                      # DTOs Serializable, Enums, Exceptions, Interfaces Remote
│   └── README.md
├── med-rmi-server/                  # Serveur Java RMI autonome + JDBC
│   └── README.md
├── med-ejb-server/                  # Composants EJB3 + JPA + Sécurité WildFly
│   └── README.md
└── med-clients/                     # Applications clientes
    ├── README.md
    ├── client-patient-rmi/          # Client Patient (appels RMI)
    │   └── README.md
    └── client-staff-ejb/            # Client Médecin & Secrétaire (appels JNDI/EJB)
        └── README.md
```

---

## 🚀 8. Guide de Démarrage Rapide (Cible)

1. **Base de données** : Exécuter les scripts dans `database/` pour créer le schéma et insérer les jeux de test.
2. **WildFly** : Configurer la DataSource JDBC et le domaine de sécurité Elytron (voir `med-ejb-server/README.md`).
3. **Compilation Maven** :
   ```bash
   mvn clean install
   ```
4. **Déploiement EJB** : Déployer `med-ejb-server/target/med-ejb-server.jar` sur WildFly.
5. **Lancement Serveur RMI** : Exécuter la classe principale de `med-rmi-server`.
6. **Lancement Clients** : Lancer `client-patient-rmi` et `client-staff-ejb` pour tester la synchronisation en temps réel.
