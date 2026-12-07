# 📦 Module `med-common/` — Contrats, DTOs & Exceptions Partagés

> **Responsable principal :** 👤 Développeur A (interfaces RMI & DTOs) avec 👤 Développeur B (interfaces EJB `@Remote`)  
> **Dépendances :** Aucune dépendance vers RMI Server ou EJB Server (module pur Java + API Jakarta EJB pour `@Remote`).

---

## 🎯 Objectif du module
Fournir un contrat commun compilé en JAR et partagé par :
- `med-rmi-server`
- `med-ejb-server`
- `med-clients` (`client-patient-rmi` et `client-staff-ejb`)

---

## 🛠️ Ce que vous devez implémenter ici

Organisez les sources sous `src/main/java/com/medapp/common/` :

1. **`enums/`**
   - `RoleUtilisateur.java` (`PATIENT`, `MEDECIN`, `SECRETAIRE`)
   - `StatutCreneau.java` (`LIBRE`, `RESERVE`, `INDISPONIBLE`)
   - `StatutRendezVous.java` (`CONFIRME`, `ANNULE`, `TERMINE`)

2. **`dto/`** *(toutes les classes doivent implémenter `java.io.Serializable` avec `serialVersionUID`)*
   - `SessionToken.java` (`tokenId`, `utilisateurId`, `role`, `dateExpiration`)
   - `UtilisateurDTO.java`, `MedecinDTO.java`, `CreneauDTO.java`, `RendezVousDTO.java`, `ConsultationDTO.java`
   - `StatistiquesDTO.java` (nombre de RDV confirmés/annulés, par spécialité, etc.)

3. **`exceptions/`** *(héritant de `Exception`, sérialisables)*
   - `AuthentificationException.java`
   - `AutorisationException.java`
   - `CreneauIndisponibleException.java`
   - `RessourceIntrouvableException.java`
   - `AbsenceRollbackException.java` (pour démontrer le rollback EJB)

4. **`rmi/`** *(interfaces étendant `java.rmi.Remote`, méthodes lançant `RemoteException`)*
   - `AuthRemote.java` : `inscrirePatient(...)`, `login(email, password)`, `logout(token)`
   - `PatientRendezVousRemote.java` : `listerMedecins(token, specialite)`, `listerCreneauxLibres(token, medecinId)`, `prendreRendezVous(token, creneauId, motif)`, `annulerRendezVous(token, rdvId)`, `historiqueRendezVous(token)`

5. **`ejb/`** *(interfaces annotées `@Remote` pour les clients EJB)*
   - `PlanningServiceRemote.java` (gestion créneaux, planning journalier, `declarerAbsence(...)`)
   - `ConsultationServiceRemote.java` (valider RDV, rédiger diagnostic/ordonnance)
   - `AdminServiceRemote.java` (gestion comptes médecins, reprogrammation en masse, statistiques)

---

## ✅ Checklist locale
- [ ] `pom.xml` du module `med-common` configuré.
- [ ] Tous les DTOs et Exceptions implémentent `Serializable`.
- [ ] Toutes les interfaces RMI étendent `Remote` et déclarent `RemoteException`.
- [ ] `mvn clean install` réussit sur `med-common`.
