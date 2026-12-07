# 🦅 Module `med-ejb-server/` — Composants EJB3 & JPA sur WildFly

> **Responsable :** 👤 Samir (Dev B)  
> **Livrable associé :** #5 — *Le code source des composants EJB*  
> **Dépendances :** `med-common` + Jakarta EE / EJB API + JPA (Hibernate sous WildFly)

---

## 🎯 Objectif du module
Développer les composants métier déployés sur **WildFly** pour les acteurs **Médecin** et **Secrétaire / Administrateur**, en utilisant **JPA** pour la persistance, **CMT** pour les transactions (**Scénario 2**) et **Elytron + `@RolesAllowed`** pour la sécurité déclarative.

---

## 🛠️ Ce que vous devez implémenter ici

1. **`src/main/resources/META-INF/persistence.xml`**
   - Pointer vers la DataSource JTA configurée dans WildFly (ex. `java:jboss/datasources/MedAppointDS`).
   - **CRITIQUE :** Ajouter `<shared-cache-mode>NONE</shared-cache-mode>` pour éviter que le cache L2 JPA ne masque les modifications effectuées par le serveur RMI en JDBC.

2. **`src/main/java/com/medapp/ejb/entity/`** *(Entités JPA mappées sur les 6 tables)*
   - `Utilisateur.java`, `Medecin.java`, `Creneau.java`, `RendezVous.java`, `Consultation.java`, `LogAudit.java`.

3. **`src/main/java/com/medapp/ejb/service/`** *(Session Beans `@Stateless`)*
   - **`AuditServiceBean.java`** *(Interface `@Local`)* :
     - Annoté `@TransactionAttribute(TransactionAttributeType.REQUIRES_NEW)`.
     - Enregistre une entrée dans `logs_audit` dans une **nouvelle transaction indépendante**.
   - **`PlanningServiceBean.java`** *(Implémente `PlanningServiceRemote`)* :
     - Sécurité : `@RolesAllowed({"MEDECIN", "SECRETAIRE"})`.
     - **Scénario Transactionnel 2 (Obligatoire — Exigence 4.3)** dans `declarerAbsence(Long medecinId, LocalDate date, boolean simulerErreur)` :
       - Annoté `@TransactionAttribute(TransactionAttributeType.REQUIRED)`.
       - Passe les créneaux du médecin à `INDISPONIBLE`.
       - Boucle sur les RDV confirmés : appelle `auditService.enregistrerLog(...)` (`REQUIRES_NEW`) puis passe le RDV à `ANNULE`.
       - Si `simulerErreur` est activé au 3ᵉ RDV : lève une exception annotée `@ApplicationException(rollback = true)` → **tous les créneaux et RDV sont annulés (rollback), mais les logs d'audit restent en base**.
   - **`ConsultationServiceBean.java`** *(Implémente `ConsultationServiceRemote`)* :
     - Sécurité : `@RolesAllowed({"MEDECIN"})`.
     - Valider un RDV (`TERMINE`) et enregistrer diagnostic/ordonnance dans `consultations`.
   - **`AdminServiceBean.java`** *(Implémente `AdminServiceRemote`)* :
     - Sécurité : `@RolesAllowed({"SECRETAIRE", "ADMIN"})`.
     - Créer/gérer des comptes médecins, reprogrammer des RDV en masse, calculer les statistiques.

4. **Configuration WildFly (à documenter dans ce dossier ou un sous-fichier `wildfly-setup.md`)**
   - Commandes CLI WildFly (`jboss-cli`) pour créer la `DataSource` et le `jdbc-realm` Elytron lié à la table `utilisateurs`.

---

## ✅ Checklist locale
- [ ] `persistence.xml` configuré avec `<shared-cache-mode>NONE</shared-cache-mode>`.
- [ ] Toutes les entités JPA mappées et testées avec la BDD commune.
- [ ] `@RolesAllowed` configuré et validé avec Elytron sur WildFly.
- [ ] Scénario 2 (`REQUIRED` + `REQUIRES_NEW` + rollback partiel démontrable) fonctionnel.
- [ ] Déploiement du `.jar` sur WildFly sans erreur.
