# 🖥️ Module `med-clients/` — Applications Clientes

> **Responsables :** 👤 Développeur A (`client-patient-rmi`) & 👤 Développeur B (`client-staff-ejb`)  
> **Livrable associé :** #6 — *Le code source des applications clientes*

---

## 🎯 Objectif du module
Regrouper les applications clientes permettant de tester et démontrer l'ensemble des fonctionnalités de la plateforme répartie :

1. **[`client-patient-rmi/`](client-patient-rmi/README.md)** *(👤 Dev A)* — Client dédié aux **Patients** communicant exclusivement via **Java RMI**.
2. **[`client-staff-ejb/`](client-staff-ejb/README.md)** *(👤 Dev B)* — Client dédié aux **Médecins et Secrétaires** communicant via **JNDI / EJB (WildFly)**.

---

## 💡 Recommandation d'interface
Un **menu console interactif propre et structuré** (ou une interface JavaFX/Swing si vous avez le temps) est largement suffisant et très efficace en soutenance pour montrer clairement les appels distants, les jetons/rôles et les rollbacks transactionnels.
