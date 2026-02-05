Ce document définit **la stratégie de branches**, **les règles de Pull Requests** et **les conventions de commits** à respecter afin de garantir un développement propre, collaboratif et maintenable.

---

## Stratégie de branches (Git Flow simplifié)

Nous utilisons une stratégie inspirée de **Git Flow**, avec trois types de branches.

### Branches principales

#### `main`

* Contient uniquement du **code stable et déployable**
* Toujours fonctionnelle
* Aucun commit direct autorisé
* Mise à jour **uniquement via PR depuis `develop`**

#### `develop`

* Branche d’intégration
* Base de création de toutes les branches `feature/*`
* Aucun commit direct (PR obligatoire)

---

### 🧩 Branches de fonctionnalités

#### `feat(...):<nom-court>`

* Une branche = une fonctionnalité ou un correctif
* Créée depuis `develop`

---

###Commits conventionnels (OBLIGATOIRE)

Tous les commits doivent respecter la norme **Conventional Commits** :

#### Types autorisés

* `feat` : nouvelle fonctionnalité
* `fix` : correction de bug
* `chore` : maintenance / configuration

#### Exemples valides

```text
feat(backend): ajout endpoint /health
fix(db): correction des variables d'environnement
docs(contributing): ajout des règles git
chore(docker): mise à jour du docker-compose
```

##Pull Requests (PR)

### Règles générales

* Une PR = une fonctionnalité
* Branche source : `feat(...):*`
* Branche cible : `develop`
* PR claire, lisible et testable
