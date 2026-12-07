# 🤖 Instructions pour l'Agent IA (Workflow Binôme)

Ce fichier permet à tout assistant IA travaillant sur ce dépôt de comprendre immédiatement l'état du projet, la répartition du travail entre les deux membres du binôme, et les règles de mise à jour du suivi.

---

## 1. Avant de commencer une tâche
1. **Lire `README.md`** pour comprendre l'architecture globale (Java RMI + JDBC pour les Patients, EJB WildFly + JPA pour les Médecins/Secrétaires, Base de données relationnelle commune).
2. **Lire `PROGRESS.md`** pour connaître l'avancement exact du projet et les tâches restantes (`⬜ À faire` / `[ ]`).
3. **Lire le `README.md` du sous-dossier concerné** (`database/`, `docs/`, `med-common/`, `med-rmi-server/`, `med-ejb-server/`, `med-clients/...`) pour connaître les spécifications techniques exactes, les noms de classes et la checklist locale.

## 2. Répartition du binôme
- **👤 AYOUB (Développeur A)** : Socle `med-common` (DTOs, Exceptions, Interfaces RMI), `med-rmi-server` (RMI + JDBC + Scénario transactionnel 1), et `med-clients/client-patient-rmi`.
- **👤 Samir (Développeur B)** : `database/` (`schema.sql`, `seed.sql`), `med-common` (Interfaces EJB `@Remote`), `med-ejb-server` (JPA + EJB + Elytron `@RolesAllowed` + Scénario transactionnel 2), et `med-clients/client-staff-ejb`.
- **🤝 Binôme (AYOUB & Samir)** : `docs/` (UML & scénario démo) et tests d'intégration croisés (visibilité RMI ↔ EJB).

## 3. Règle obligatoire après chaque tâche terminée
Dès qu'une tâche est implémentée et validée :
1. **Mettre à jour `PROGRESS.md`** : passer le statut de `⬜ À faire` à `✅ Fait` (ou `[ ]` à `[x]`) et ajouter une courte note si nécessaire (ex. nom de la classe créée ou test passé).
2. **Mettre à jour la checklist locale** dans le `README.md` du module concerné (`[ ]` → `[x]`).
3. **Signaler à l'utilisateur** quelle est la prochaine tâche logique pour son profil (**AYOUB / Dev A** ou **Samir / Dev B**).
