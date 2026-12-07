# 📐 Module `docs/` — Conception UML & Scénario de Démonstration

> **Responsable :** 🤝 Binôme (AYOUB & Samir)  
> **Livrables associés :** #1 (Cas d'utilisation), #2 (Diagramme de classes), #3 (Schéma BDD), #8 (Démonstration)

---

## 🎯 Objectif du dossier
Centraliser tous les supports de conception demandés par le cahier des charges pour le rapport et la soutenance.

---

## 🛠️ Ce que vous devez créer ici

1. **`use-case-diagram.png` / `.puml` (Livrable #1)**
   - Acteurs : `Patient` (RMI), `Médecin` (EJB), `Secrétaire / Admin` (EJB).
   - Cas d'utilisation clairement regroupés par technologie ou par acteur.

2. **`class-diagram.png` / `.puml` (Livrable #2)**
   - Entités métier (`Utilisateur`, `Medecin`, `Creneau`, `RendezVous`, `Consultation`, `LogAudit`).
   - Interfaces et services RMI (`AuthRemote`, `PatientRendezVousRemote`) et EJB (`PlanningServiceRemote`, `ConsultationServiceRemote`, `AdminServiceRemote`, `AuditServiceLocal`).

3. **`database-schema.png` (Livrable #3)**
   - Modèle Relationnel / Entité-Association exporté depuis votre SGBD (DBeaver, pgAdmin, MySQL Workbench) ou PlantUML.

4. **`demo-script.md` (Livrable #8)**
   - Le pas-à-pas exact de la soutenance (~10 minutes) montrant :
     1. Connexion Patient (RMI) + prise de RDV (Transaction JDBC).
     2. Vérification immédiate côté Médecin (EJB WildFly) : le RDV apparaît.
     3. Sécurité : tentative d'accès refusée avec un mauvais rôle.
     4. Absence Médecin (EJB CMT) + simulation d'erreur sur le 3ᵉ RDV → preuve du rollback sur `creneaux`/`rendez_vous` et persistance de `logs_audit` (`REQUIRES_NEW`).

---

## ✅ Checklist locale
- [ ] Diagramme de cas d'utilisation validé et exporté en image haute résolution.
- [ ] Diagramme de classes aligné avec le code réel de `med-common`, `med-rmi-server` et `med-ejb-server`.
- [ ] Schéma de la base de données exporté.
- [ ] Scénario de démonstration testé de bout en bout par le binôme.
