# 🩺 Sous-module `client-staff-ejb/` — Client Médecin & Secrétaire (WildFly EJB)

> **Responsable :** 👤 Samir (Dev B)  
> **Dépendances :** `med-common` + `wildfly-ejb-client-bom` (client JNDI WildFly)

---

## 🎯 Objectif
Application cliente permettant à un **Médecin** ou un(e) **Secrétaire / Admin** de se connecter à WildFly via JNDI avec authentification Elytron et d'invoquer les Session Beans distants.

---

## 🛠️ Ce que vous devez implémenter ici

1. **Configuration JNDI (`wildfly-config.xml` ou `Properties` JNDI)**
   - Paramètres `Context.INITIAL_CONTEXT_FACTORY` (`org.wildfly.naming.client.WildFlyInitialContextFactory`).
   - URL `remote+http://localhost:8080`.
   - Passage des identifiants (`SECURITY_PRINCIPAL`, `SECURITY_CREDENTIALS`) saisis à la connexion.

2. **`StaffAppMain.java`** *(Menu interactif CLI ou UI)*
   - **Connexion :** Saisie email + mot de passe → initialisation du `InitialContext` authentifié.
   - **Menu Médecin :**
     1. Consulter mon planning journalier (permet de voir immédiatement les RDV pris par les patients via RMI !)
     2. Ouvrir / fermer un créneau de disponibilité
     3. Valider un RDV et saisir diagnostic + ordonnance
     4. **Déclarer une absence sur une journée** (avec option pour activer/désactiver la simulation d'erreur au 3ᵉ RDV afin de démontrer le rollback `REQUIRED` vs `REQUIRES_NEW` en soutenance)
   - **Menu Secrétaire / Admin :**
     1. Créer / gérer un compte médecin
     2. Consulter le planning global du cabinet
     3. Reprogrammer ou annuler des RDV en masse
     4. Consulter les statistiques d'activité
   - **Test sécurité :** Prévoir la gestion propre de `EJBAccessException` si un utilisateur tente une action hors de son rôle.

---

## ✅ Checklist locale
- [ ] Lookup JNDI vers les `@Remote` EJB de WildFly fonctionnel.
- [ ] Authentification Elytron transmise correctement depuis le client.
- [ ] Option de démonstration du rollback (Scénario 2) facilement déclenchable.
- [ ] Gestion propre de `EJBAccessException` et des exceptions métier.
