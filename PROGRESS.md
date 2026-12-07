# 📊 Suivi de l'Avancement du Projet (Binôme)

Ce document permet de suivre l'avancement du mini-projet **MedAppoint (Groupe 6)** par rapport aux exigences du cahier des charges (`Mini projet 2627.pdf`).

> 🤖 **Note pour l'Agent IA :** Consultez [AGENTS.md](AGENTS.md) pour les règles de suivi. Après chaque tâche terminée, cochez automatiquement la ligne correspondante ici (`⬜ À faire` → `✅ Fait`, `[ ]` → `[x]`) ainsi que dans le `README.md` du module concerné.

**Légende des responsables :**
- 👤 **AYOUB (Dev A)** : Socle commun, Serveur RMI/JDBC, Client Patient
- 👤 **Samir (Dev B)** : Base de données, Serveur EJB/JPA/WildFly, Client Médecin & Secrétaire
- 🤝 **Binôme (AYOUB & Samir)** : Travail collaboratif, intégration, tests & soutenance

---

## 🏁 Phase 1 : Architecture, Base de Données & Socle Commun

| Tâche | Responsable | Statut | Notes |
| :--- | :---: | :---: | :--- |
| Validation de l'architecture et répartition RMI/EJB | 🤝 AYOUB & Samir | ✅ Fait | Voir `README.md` |
| Initialisation structure Maven multi-modules (`pom.xml` parent + sous-modules) | 👤 AYOUB | ⬜ À faire | |
| Rédaction de `database/schema.sql` (6 tables + contraintes FK/UK) | 👤 Samir | ⬜ À faire | |
| Rédaction de `database/seed.sql` (patients, médecins, créneaux, rôles) | 👤 Samir | ⬜ À faire | Mots de passe hashés |
| Création des Enums et DTOs `Serializable` dans `med-common` | 👤 AYOUB | ⬜ À faire | |
| Création des Exceptions métier (`CreneauIndisponibleException`, etc.) | 👤 AYOUB | ⬜ À faire | |
| Définition des interfaces RMI (`AuthRemote`, `PatientRendezVousRemote`) | 👤 AYOUB | ⬜ À faire | |
| Définition des interfaces EJB `@Remote` (`PlanningServiceRemote`, etc.) | 👤 Samir | ⬜ À faire | |

---

## ☕ Phase 2 : Développement Java RMI (Pôle Patient)

| Tâche | Responsable | Statut | Notes |
| :--- | :---: | :---: | :--- |
| Configuration connexion JDBC (`DatabaseConnectionManager`) | 👤 AYOUB | ⬜ À faire | |
| Implémentation `AuthRemoteImpl` (inscription, login, `SessionToken` + expiration) | 👤 AYOUB | ⬜ À faire | |
| Contrôle d'autorisation par rôle `PATIENT` sur chaque méthode RMI | 👤 AYOUB | ⬜ À faire | Lève `SecurityException` |
| Implémentation consultation médecins et créneaux disponibles | 👤 AYOUB | ⬜ À faire | |
| **Scénario Transactionnel 1** : Prise de RDV (`setAutoCommit(false)`, `FOR UPDATE`, `commit`, `rollback`) | 👤 AYOUB | ⬜ À faire | Exigence 4.3 |
| Annulation / modification de RDV par le patient | 👤 AYOUB | ⬜ À faire | |
| Démarrage du registre RMI (`LocateRegistry.createRegistry(1099)`) | 👤 AYOUB | ⬜ À faire | |
| Développement du client `client-patient-rmi` (menu interactif / UI + gestion erreurs réseau) | 👤 AYOUB | ⬜ À faire | |

---

## 🦅 Phase 3 : Développement EJB / WildFly (Pôle Médecin & Secrétaire)

| Tâche | Responsable | Statut | Notes |
| :--- | :---: | :---: | :--- |
| Configuration DataSource JTA sur WildFly pointant vers la BDD commune | 👤 Samir | ⬜ À faire | |
| Configuration `persistence.xml` avec `<shared-cache-mode>NONE</shared-cache-mode>` | 👤 Samir | ⬜ À faire | Indispensable pour synchro JDBC/JPA |
| Création des entités JPA (`Utilisateur`, `Medecin`, `Creneau`, `RendezVous`, `Consultation`, `LogAudit`) | 👤 Samir | ⬜ À faire | |
| Configuration sécurité WildFly Elytron (`jdbc-realm` sur `utilisateurs`) | 👤 Samir | ⬜ À faire | |
| Implémentation `AuditServiceBean` avec `@TransactionAttribute(REQUIRES_NEW)` | 👤 Samir | ⬜ À faire | Exigence 4.3 |
| **Scénario Transactionnel 2** : `PlanningServiceBean` (`REQUIRED`) — absence médecin + rollback démo | 👤 Samir | ⬜ À faire | Exigence 4.3 |
| Implémentation `ConsultationServiceBean` (`@RolesAllowed({"MEDECIN"})`) | 👤 Samir | ⬜ À faire | |
| Implémentation `AdminServiceBean` (`@RolesAllowed({"SECRETAIRE", "ADMIN"})`) | 👤 Samir | ⬜ À faire | |
| Développement du client `client-staff-ejb` (authentification JNDI + menus Médecin & Secrétaire) | 👤 Samir | ⬜ À faire | |

---

## 🔗 Phase 4 : Intégration, Livrables & Démonstration

### Tests d'intégration croisés
- [ ] **Test Synchro 1 (RMI → EJB)** : Le patient réserve un créneau via RMI → le médecin le voit immédiatement `RESERVE` dans son planning WildFly.
- [ ] **Test Synchro 2 (EJB → RMI)** : Le médecin ouvre un créneau ou déclare une absence via EJB → le patient voit le changement immédiatement via RMI.
- [ ] **Test Concurrence RMI** : Deux clients patients tentent de réserver le même créneau simultanément → un seul réussit, l'autre reçoit une erreur propre (`rollback`).
- [ ] **Test Rollback EJB** : Déclaration d'absence échouant au 3ᵉ RDV → les créneaux/RDV restent intacts, mais les lignes dans `logs_audit` (`REQUIRES_NEW`) sont bien persistées.
- [ ] **Test Sécurité** : Un utilisateur `PATIENT` ne peut pas appeler un EJB réservé aux `MEDECIN` (`EJBAccessException`), et un appel RMI sans token valide échoue (`SecurityException`).

### Checklist des 8 Livrables Demandés (Section 6 du PDF)
- [ ] 1. Diagramme de cas d'utilisation (`docs/`)
- [ ] 2. Diagramme de classes (`docs/`)
- [ ] 3. Schéma de la base de données (`docs/`)
- [ ] 4. Code source des services RMI (`med-rmi-server/`)
- [ ] 5. Code source des composants EJB (`med-ejb-server/`)
- [ ] 6. Code source des applications clientes (`med-clients/`)
- [ ] 7. Scripts de création de la base de données (`database/`)
- [ ] 8. Démonstration fonctionnelle de l'application (scénario de démo répété à deux)
