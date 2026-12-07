# 🧑‍⚕️ Sous-module `client-patient-rmi/` — Client Patient (Java RMI)

> **Responsable :** 👤 Développeur A  
> **Dépendances :** `med-common`

---

## 🎯 Objectif
Application cliente permettant à un **Patient** d'interagir avec `med-rmi-server` via Java RMI.

---

## 🛠️ Ce que vous devez implémenter ici

1. **`RmiClientConnector.java`**
   - Connexion au registre RMI (`LocateRegistry.getRegistry("localhost", 1099)`).
   - Lookup des services `AuthService` et `PatientRdvService`.
   - Gestion propre des erreurs réseau (`ConnectException`, `NotBoundException`, `RemoteException`).

2. **`PatientAppMain.java`** *(Menu interactif CLI ou UI)*
   - **Écran non connecté :**
     1. S'inscrire (créer un compte Patient)
     2. Se connecter (stocke le `SessionToken` en mémoire)
   - **Écran connecté (Patient) :**
     1. Rechercher des médecins (par spécialité)
     2. Voir les créneaux disponibles d'un médecin
     3. **Prendre un rendez-vous** (appelle `prendreRendezVous`, affiche la confirmation ou l'erreur `CreneauIndisponibleException` en cas de concurrence)
     4. Consulter l'historique de mes rendez-vous (permet de constater si un médecin a annulé un RDV via EJB !)
     5. Annuler un rendez-vous
     6. Se déconnecter

---

## ✅ Checklist locale
- [ ] Lookup RMI fonctionnel.
- [ ] Gestion claire des exceptions métier et réseau (aucun crash brutal).
- [ ] Parcours complet Patient testable de bout en bout.
