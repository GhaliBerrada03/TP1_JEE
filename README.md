# ⚙️ TP JEE1 — Programmation Dynamique en Java

## 📌 Objectif du TP

L'objectif de ce TP est de comprendre l'utilisation de la **programmation dynamique en Java** pour :

* 🔍 Instancier des classes dynamiquement
* 🔗 Injecter des dépendances entre objets
* 🧠 Invoquer des méthodes à l'aide de la **réflexion (Reflection API)**

Cette approche permet de **charger des classes dynamiquement** et de configurer une application **sans dépendre d'une configuration statique dans le code**.

---

## 🏗️ Architecture du projet

Le projet suit une architecture simple inspirée du **pattern DAO**.

```id="b5n3l1"
src
│
├── dao
│   ├── IDao.java
│   └── DaoImpl.java
│
├── metier
│   ├── IMetier.java
│   └── MetierImpl.java
│
└── presentation
    └── Presentation2.java
```

### 📦 Description des packages

| Package             | Description                                            |
| ------------------- | ------------------------------------------------------ |
| 📁 **dao**          | Contient l'interface DAO et son implémentation         |
| 📁 **metier**       | Contient la logique métier de l'application            |
| 📁 **presentation** | Contient la classe principale qui utilise la réflexion |

---
▶️ Exécution du projet
![img.png](img.png)