# ☕ Module `med-rmi-server/` — Serveur Java RMI (Pôle Patient)

> **Responsable :** 👤 Développeur A  
> **Livrable associé :** #4 — *Le code source des services RMI*  
> **Dépendances :** `med-common` + Driver JDBC (PostgreSQL / MySQL)

---

## 🎯 Objectif du module
Héberger les objets distants Java RMI dédiés à l'acteur **Patient**, avec accès direct à la base de données commune via **JDBC**, gestion des sessions, contrôle d'autorisation et **Scénario transactionnel 1**.

---

## 🛠️ Ce que vous devez implémenter ici

Organisez les sources sous `src/main/java/com/medapp/rmi/` :

1. **`config/DatabaseConnectionManager.java`**
   - Lecture des paramètres JDBC (`url`, `user`, `password`) depuis `src/main/resources/db.properties`.
   - Méthode `getConnection()` retournant une `java.sql.Connection`.

2. **`security/SessionManager.java`**
   - Stockage thread-safe (`ConcurrentHashMap<String, SessionToken>`) des sessions actives avec durée d'expiration (ex. 30 min).
   - Méthode `validerToken(SessionToken token, RoleUtilisateur roleRequis)` qui vérifie l'existence, l'expiration et le rôle, et lève `AutorisationException` / `SecurityException` sinon.

3. **`service/AuthRemoteImpl.java`** *(étend `UnicastRemoteObject`, implémente `AuthRemote`)*
   - Inscription d'un nouveau patient (`INSERT INTO utilisateurs ...`).
   - Authentification (`SELECT ... FROM utilisateurs WHERE email = ?`) avec vérification du mot de passe hashé et génération du `SessionToken`.

4. **`service/PatientRendezVousImpl.java`** *(étend `UnicastRemoteObject`, implémente `PatientRendezVousRemote`)*
   - **Scénario Transactionnel 1 (Obligatoire — Exigence 4.3)** dans `prendreRendezVous(...)` :
     ```java
     connection.setAutoCommit(false);
     // 1. SELECT statut FROM creneaux WHERE id = ? FOR UPDATE
     // 2. Vérifier statut == LIBRE (sinon rollback + CreneauIndisponibleException)
     // 3. INSERT INTO rendez_vous (...)
     // 4. UPDATE creneaux SET statut = 'RESERVE' WHERE id = ?
     connection.commit();
     // Dans catch(SQLException) -> connection.rollback();
     ```
   - `annulerRendezVous(...)` : transaction JDBC pour passer le RDV à `ANNULE` et libérer le créneau (`LIBRE`).
   - `listerMedecins(...)`, `listerCreneauxLibres(...)`, `historiqueRendezVous(...)`.

5. **`RmiServerMain.java`**
   - Démarre le registre : `Registry registry = LocateRegistry.createRegistry(1099);`
   - Enregistre les services : `registry.rebind("AuthService", authService);` et `registry.rebind("PatientRdvService", rdvService);`
   - Affiche un log clair de démarrage.

---

## ✅ Checklist locale
- [ ] Connexion JDBC fonctionnelle vers la BDD commune.
- [ ] Registre RMI démarré sur le port `1099`.
- [ ] Authentification par `SessionToken` + contrôle du rôle `PATIENT` actifs sur toutes les méthodes.
- [ ] `setAutoCommit(false)`, `commit()`, `rollback()` et `FOR UPDATE` implémentés et testés.
- [ ] Gestion propre des `SQLException` et `RemoteException` (fermeture des connexions dans `try-with-resources` / `finally`).
