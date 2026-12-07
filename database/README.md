# 🗄️ Module `database/` — Base de Données Relationnelle Commune

> **Responsable principal :** 👤 Développeur B (en validation avec 👤 Développeur A)  
> **Livrable associé :** #7 — *Les scripts de création de la base de données*

---

## 🎯 Objectif du dossier
Ce dossier contient les scripts SQL permettant de créer et d'initialiser l'unique base de données relationnelle partagée entre **Java RMI (JDBC)** et **WildFly EJB (JPA)**.

---

## 🛠️ Ce que vous devez créer ici

1. **`schema.sql`** — Script DDL de création des 6 tables :
   - `utilisateurs` (`id`, `nom`, `prenom`, `email` UNIQUE, `mot_de_passe_hash`, `role`, `telephone`)
   - `medecins` (`utilisateur_id` PK/FK, `specialite`, `numero_ordre` UNIQUE, `tarif_consultation`)
   - `creneaux` (`id`, `medecin_id` FK, `date_heure_debut`, `date_heure_fin`, `statut`)
   - `rendez_vous` (`id`, `patient_id` FK, `medecin_id` FK, `creneau_id` FK UNIQUE, `date_creation`, `statut`, `motif`)
   - `consultations` (`id`, `rendez_vous_id` FK UNIQUE, `diagnostic`, `prescription`, `date_consultation`)
   - `logs_audit` (`id`, `action`, `utilisateur_id` FK, `date_action`, `details`)

2. **`seed.sql`** — Jeu de données initial pour les tests et la démonstration :
   - Au moins 2 comptes `PATIENT`
   - Au moins 2 comptes `MEDECIN` (avec spécialités différentes)
   - Au moins 1 compte `SECRETAIRE`
   - Des créneaux `LIBRE` et quelques `rendez_vous` préexistants (utile pour tester l'annulation en cascade d'au moins 3 RDV lors du Scénario 2).

---

## ⚠️ Points techniques importants
- **Moteur recommandé :** PostgreSQL ou MySQL (avec InnoDB) pour supporter le verrouillage pessimiste `SELECT ... FOR UPDATE` utilisé dans le Scénario 1 (RMI/JDBC).
- **Contraintes d'unicité :** `rendez_vous.creneau_id` doit être `UNIQUE` (ou géré via contrainte) pour garantir au niveau BDD qu'un créneau ne peut jamais avoir deux rendez-vous actifs simultanément.
- **Sécurité Elytron (WildFly) :** Si vous utilisez un `jdbc-realm` dans WildFly, assurez-vous que l'algorithme de hachage de `mot_de_passe_hash` dans `seed.sql` (ex. SHA-256 / Base64 ou Hex) correspond exactement à celui configuré côté WildFly et côté `AuthRemoteImpl` (RMI).

---

## ✅ Checklist locale
- [ ] `schema.sql` s'exécute sans erreur sur une base vierge.
- [ ] `seed.sql` insère un jeu de données complet (incluant ≥ 3 RDV confirmés sur une même journée pour un médecin).
- [ ] Les deux binômes utilisent exactement la même structure et les mêmes identifiants de test.
