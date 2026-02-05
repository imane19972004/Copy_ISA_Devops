# 📋 SYNTHÈSE COMPLÈTE - PROJET SKIMASTER
## ISA-DevOps SI4 2025/26

*✨ Document de référence à conserver - Version complète avec tous les cours*

---

## 📅 CALENDRIER & ÉVALUATION CRITIQUE

### Dates clés (DÉJÀ PASSÉ le 21 janvier!)
| Date | Livrable | Poids | Contenu |
|------|----------|-------|---------|
| **21 janvier 2026** | ~~Architecture Feature 1~~ | **35%** | ~~Document Markdown (ChoixArchi.md)~~ |
| **22 janvier 2026** | Tests automatisés | - | Run automatique des tests via CI |
| **29 janvier ou 2 février** | Changelog automatique | - | Log des changements automatique |
| **2 ou 5 mars** | **Démo Feature 1** | **35%** | Démonstration fonctionnelle MVP |
| **2 avril** | Contrôle écrit | **20%** | Examen théorique |
| **8 avril** | Entretien technique | **10%** | Sur le projet (ISA+DevOps) |
| **7 avril** | Projet final | - | Présentation + Code |

### ⚠️ PROCHAINE DEADLINE CRITIQUE : **2 ou 5 MARS - DÉMO FEATURE 1**

---

## 🎯 VUE D'ENSEMBLE DU PROJET

### Objectif général
**SkiMaster** : Système moderne de gestion de stations de ski pour:
- ✅ Vente et contrôle de forfaits via cartes NFC
- 🌍 Gestion de flux (impact environnemental)
- 📊 Statistiques et optimisation
- 🚠 Visualisation temps réel de l'affluence
- 🎿 Services innovants aux usagers

---

## 👥 PERSONAS (Acteurs du système)

### 1. **Julien** (23 ans - Skieur régulier)
- Possède déjà une carte NFC
- Veut acheter sur smartphone avant d'arriver
- Utilise la **SuperCarte** (télépéage ski)
- Attentif aux avantages (réductions, 1ère heure gratuite, 8ème journée offerte)
- Consulte consommations a posteriori
- Sensible aux temps d'attente

### 2. **Stéphanie** (31 ans - Famille)
- Vient quelques jours/an en famille
- Achète en ligne avant arrivée
- Sensible au prix et aux packs famille
- Peut ne pas avoir de carte NFC (retrait en station à 3€)
- Veut simplicité et clarté

### 3. **Cléopâtre** (11 ans - Enfant)
- Utilisatrice indirecte (responsable légal)
- Forfait spécifique -12 ans
- **BIP sonore obligatoire** au portique (alerte perchiste)
- Contraintes de sécurité fortes

### 4. **Loris** (26 ans - Agent de caisse)
- Vente physique des forfaits
- Associe cartes NFC
- Gère retraits de cartes commandées en ligne
- Gère cas exceptionnels (fermeture station, litiges)
- Besoin d'un système rapide et fiable

### 5. **Marc** (38 ans - Perchiste)
- Interface simplifiée (tablette/terminal)
- Surveille portiques
- **Signale problèmes** (panne, météo, affluence)
- Alerté par bip enfants
- Remonte infos terrain vers système central

### 6. **Sophie** (43 ans - Gestionnaire station)
- **Dashboard temps réel** (rafraîchissement 1 min)
- Configure jauges d'alerte
- Ferme/ouvre portiques et remontées
- Configure messages panneaux dynamiques
- Analyse stats pour décisions stratégiques
- Interagit avec mairie/préfecture

### 7. **Claire** (56 ans - Commerçante)
- Magasin de location + restaurant
- Consomme statistiques anonymisées
- Adapte stocks et planning personnel
- Compare fréquentation actuelle vs années précédentes

---

## 🚀 MVP ÉTAPE 1 (DEMO 2-5 MARS)

### ✅ Scénarios fonctionnels obligatoires

#### 1. Achat de forfaits
- Client peut **connaître les forfaits possibles**
- **Julien** achète une **SuperCarte** (cotisation 15€/an)
- **Stéphanie** achète un **forfait famille** (2 adultes + 2 enfants)
- Paiement via **banque** (système simplifié CookieFactory)
- Tout est **automatiquement enregistré** dans le système

#### 2. Passage aux portiques
- Client passe avec sa carte NFC
- **Validation automatique**
- **Détection enfants** → bip sonore
- **Gestion SuperCarte** :
  - Facturation a posteriori sur CB
  - Première heure gratuite
  - Réductions selon date
  - 8ème journée offerte / 7 jours consommés

#### 3. Signalement problème (Marc)
- Marc signale un problème sur SON portique
- **Fermeture automatique** du portique
- **Affichage sur panneau principal** de la fermeture
- Passages **refusés** sur ce portique
- Passages **toujours acceptés** sur les autres

#### 4. Dashboard gestionnaire (Sophie)
- Configure **jauges d'alerte** des portiques
- Voit **temps réel** (refresh 1 min) :
  - Nombre de passages par portique
- Voit la fermeture du portique de Marc
- Peut **rouvrir le portique**
- Après réouverture :
  - Passages de nouveau possibles
  - Données remontées dans dashboard

#### 5. Statistiques fin de journée
- Agrégation automatique :
  - Temps d'ouverture par portique
  - Nombre de passages par portique
  - Nombre total de skieurs sur pistes

### 🏗️ Architecture MVP étape 1

**Composants obligatoires :**
```
├── CLI (Command Line Interface)
│   └── Inspirée de CookieFactory
├── Backend (SpringBoot)
│   └── Réalise tous les scénarios
├── Services externes
│   ├── 2 Portiques de passage
│   ├── 1 Panneau d'affichage
│   └── 1 Banque (ultra-simplifiée de CookieFactory)
└── Simulation temps accéléré
    └── Rafraîchissement données accéléré
```

---

## 🎬 DÉMONSTRATION FINALE (Projet complet)

### Architecture finale obligatoire

```
├── Backend SpringBoot
├── CLI (simule client + pisteur)
├── Services externes (Docker)
│   ├── 4 Badgeuses (4 containers identiques)
│   │   ├── 3 domaines différents
│   │   └── 1 domaine "débutant"
│   ├── 1 Panneau d'affichage (domaine débutant)
│   └── 1 Banque
└── Pas de notifications (récupération polling)
```

### ⚠️ Configuration système
- Badgeuses et domaines **configurés au démarrage**
- **Pas de découverte dynamique**
- Système **NON dynamique**

---

## ❌ HORS SUJET (Ne PAS implémenter)

### Fonctionnalités simplifiées
- ❌ Cartes NFC → Seulement ID en entrée
- ❌ Mails/notifications → Juste rapport journalier
- ❌ Application mobile pisteurs → Appels JSON simulés par CLI
- ❌ IHM graphique → **Tout passe par CLI**
- ❌ Sécurité (authentification/autorisation)
- ❌ Vraie banque → Version ultra-simplifiée fournie
- ❌ Gestion avancée pannes services externes → Tests basiques seulement
- ❌ Déploiement hors cadre DevOps demandé

---

## 🔧 CONTRAINTES TECHNIQUES ABSOLUES

### ⚠️ RÈGLE D'OR - VIOLATION = FAUTE GRAVE

> **"Toute variation sera considérée comme une faute grave et pénalisera lourdement l'évaluation"**

### Stack technologique IMPOSÉE (CookieFactory)

```yaml
Référence: https://github.com/CookieFactoryInSpring/simpleTCFS

Backend:
  - SpringBoot 3.5.9
  - pom.xml IDENTIQUE (dépendances à la version près)
  - Organisation du code IDENTIQUE
  
CLI:
  - Une ou plusieurs CLI de pilotage
  - Inspirée de CookieFactory
  
Services externes:
  - NestJS (comme bank CookieFactory) OU
  - SpringBoot (comme backend)
  
Frameworks INTERDITS:
  - ❌ Lombok
  - ❌ MapStruct
  - ❌ WebFlux (blocking/synchronous OBLIGATOIRE)
  - ❌ Tout autre framework non présent dans CookieFactory
```

---

## 🏛️ ARCHITECTURE SPRING (Principes à respecter)

### Architecture 3-tiers obligatoire

```
┌─────────────────────────────────┐
│   Presentation Layer            │
│   (@RestController)             │
│   - Gère interopérabilité       │
│   - JSON par défaut             │
│   - Stateless OBLIGATOIRE       │
└─────────────────────────────────┘
           ↓ appels Java
┌─────────────────────────────────┐
│   Domain Layer                  │
│   (@Component / @Service)       │
│   - Logique métier              │
│   - Components = Verbes         │
└─────────────────────────────────┘
           ↓
┌─────────────────────────────────┐
│   Data Source Layer             │
│   (@Repository / @Entity)       │
│   - Repositories = Noms         │
│   - Persistence JPA/Hibernate   │
└─────────────────────────────────┘
```

### 🚨 RÈGLES CRITIQUES Spring

#### 1. **Controllers (@RestController)**
```java
// ✅ BON
@RestController
@RequestMapping("/passes")
public class PassController {
    private final PassService passService;
    
    // Injection par constructeur (1 seul constructeur → pas besoin @Autowired)
    public PassController(PassService passService) {
        this.passService = passService;
    }
    
    @PostMapping
    public ResponseEntity<PassDTO> buyPass(@RequestBody PassDTO dto) {
        // Pas de logique métier ici !
        // Juste coordination + gestion erreurs
        Pass pass = passService.buyPass(dto.toEntity());
        return ResponseEntity.ok(PassDTO.from(pass));
    }
}
```

**❌ INTERDIT dans les controllers:**
- Logique métier
- État conversationnel (stateful)
- @Autowired sur attributs (OK seulement dans tests)

#### 2. **Components (@Service)**
```java
// ✅ BON - Interface = Verbe
public interface PassPurchaser {
    Pass buyPass(PassRequest request);
}

@Service
public class PassPurchaserBean implements PassPurchaser {
    private final PassRepository passRepo;
    private final BankProxy bankProxy;
    
    public PassPurchaserBean(PassRepository passRepo, BankProxy bankProxy) {
        this.passRepo = passRepo;
        this.bankProxy = bankProxy;
    }
    
    @Transactional
    public Pass buyPass(PassRequest request) {
        // Logique métier ici
        // ...
    }
}
```

#### 3. **Entities (@Entity)**
```java
// ✅ BON
@Entity
public class Pass {
    @Id
    @GeneratedValue(strategy = GenerationType.AUTO)
    private Long id;
    
    private String cardId;
    private PassType type;
    
    // Constructeur vide OBLIGATOIRE
    public Pass() {}
    
    // equals() et hashCode() OBLIGATOIRES
    // ⚠️ JAMAIS sur l'ID de base de données
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Pass)) return false;
        Pass pass = (Pass) o;
        return Objects.equals(cardId, pass.cardId);
    }
    
    @Override
    public int hashCode() {
        return Objects.hash(cardId);
    }
}
```

**❌ INTERDIT pour equals/hashCode:**
- Utiliser l'ID de base de données
- Utiliser Lombok (génère du code JPA incompatible)

#### 4. **Repositories**
```java
// ✅ BON - Interface = Nom
public interface PassRepository extends CrudRepository<Pass, Long> {
    Optional<Pass> findByCardId(String cardId);
}
```

#### 5. **DTO Pattern**
```java
// ✅ BON - Séparation modèle interne/externe
public class PassDTO {
    private String cardId;
    private String passType;
    // Pas d'ID exposé
    
    public static PassDTO from(Pass pass) {
        PassDTO dto = new PassDTO();
        dto.setCardId(pass.getCardId());
        dto.setPassType(pass.getType().name());
        return dto;
    }
    
    public Pass toEntity() {
        Pass pass = new Pass();
        pass.setCardId(this.cardId);
        // ...
        return pass;
    }
}
```

#### 6. **Transactions (@Transactional)**
```java
// ✅ BON - Sur les services
@Service
public class PassPurchaserBean {
    
    @Transactional // Read-write par défaut
    public Pass buyPass(PassRequest request) {
        Pass pass = new Pass();
        passRepository.save(pass);
        // Commit automatique à la fin
        return pass;
    }
    
    @Transactional(readOnly = true) // Optimisation lecture
    public List<Pass> getAllPasses() {
        return passRepository.findAll();
    }
}

// ❌ JAMAIS sur les Controllers
// (mauvais conceptuellement + performance)
```

### 🗄️ Persistence & ORM

#### Configuration DB (2 bases obligatoires)
```yaml
# src/main/resources/application.yaml (DEV)
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/skimaster
  jpa:
    hibernate:
      ddl-auto: update
    show-sql: true # Afficher SQL généré
  mvc:
    controllers:
      transactional: false # ⚠️ OBLIGATOIRE

# src/test/resources/application.yaml (TEST)
spring:
  datasource:
    # H2 en mémoire par défaut
```

#### Relations JPA
```java
// 1-N : Un Pass a plusieurs Passages
@Entity
public class Pass {
    @OneToMany(mappedBy="pass")
    private Set<Passage> passages;
}

@Entity
public class Passage {
    @ManyToOne
    private Pass pass;
}

// Annotations disponibles:
// @OneToOne, @OneToMany, @ManyToOne, @ManyToMany
```

---

## 🧪 TESTING (Stratégie obligatoire)

### Types de tests requis

#### 1. Tests unitaires (Components)
```java
@SpringBootTest
class PassPurchaserTest {
    @Autowired
    private PassPurchaser passPurchaser;
    
    @MockBean // Mocker les dépendances
    private BankProxy bankProxy;
    
    @BeforeEach
    void setup() {
        when(bankProxy.pay(...)).thenReturn(true);
    }
    
    @Test
    @Transactional // Rollback auto à la fin
    void shouldBuyPass() {
        // Test
    }
}
```

#### 2. Tests Controllers (isolation)
```java
@WebMvcTest(PassController.class)
class PassControllerTest {
    @Autowired
    private MockMvc mockMvc;
    
    @MockBean
    private PassService passService;
    
    @Test
    void shouldBuyPass() throws Exception {
        mockMvc.perform(post("/passes")
                .contentType(MediaType.APPLICATION_JSON)
                .content("{\"cardId\":\"123\"}"))
                .andExpect(status().isOk());
    }
}
```

#### 3. Tests intégration (full backend)
```java
@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)
class PassIntegrationTest {
    @Autowired
    private MockMvc mockMvc;
    
    // Tous les composants réels chargés
}
```

#### 4. Tests REST Clients
```java
@RestClientTest(BankProxy.class)
class BankProxyTest {
    @Autowired
    private MockRestServiceServer server;
    
    @Test
    void shouldCallBank() {
        server.expect(requestTo("/pay"))
              .andRespond(withSuccess());
    }
}
```

#### 5. BDD avec Cucumber (optionnel mais recommandé)
```gherkin
# features/pass_purchase.feature
Feature: Pass Purchase
  Scenario: Buy a family pass
    Given Stéphanie wants a family pass
    When she pays with her credit card
    Then the pass is created for 4 people
```

```java
// Tests Cucumber
@CucumberContextConfiguration
@SpringBootTest
@Transactional
public class CucumberConfig {
    // Configuration
}
```

### 📦 Dépendances tests (dans pom.xml)
```xml
<!-- Cucumber -->
<dependency>
    <groupId>io.cucumber</groupId>
    <artifactId>cucumber-java</artifactId>
    <version>7.31.0</version>
</dependency>
<dependency>
    <groupId>io.cucumber</groupId>
    <artifactId>cucumber-spring</artifactId>
    <version>7.31.0</version>
</dependency>

<!-- JUnit 5 -->
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>5.14.0</version>
</dependency>

<!-- Mockito -->
<dependency>
    <groupId>org.mockito</groupId>
    <artifactId>mockito-core</artifactId>
    <version>5.20.0</version>
</dependency>
```

---

## 🔄 DEVOPS (Contraintes OBLIGATOIRES)

### 1. Stratégie de Branching

**Obligatoire :**
- ✅ Branche `main` (stable)
- ✅ Branche `dev` (instable)
- ✅ **Pull Requests OBLIGATOIRES**
- ✅ Code review avant merge
- ✅ Fichier `CONTRIBUTING.md` à la racine

**Document à créer : CONTRIBUTING.md**
```markdown
# Stratégie de branching

## Branches
- `main` : Production-ready code
- `dev` : Integration branch

## Workflow
1. Créer feature branch depuis `dev`
2. Développer + commits conventionnels
3. Ouvrir PR vers `dev`
4. Code review
5. Merge dans `dev`
6. Release : PR `dev` → `main`

## Commits
Format: Conventional Commits
```

### 2. Conventional Commits (OBLIGATOIRE)

**Format :**
```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

**Types obligatoires :**
- `feat` : nouvelle fonctionnalité
- `fix` : correction de bug
- `chore` : maintenance (dépendances, etc.)
- `refactor` : refactoring sans fix ni feature
- `docs` : documentation
- `style` : formatage (whitespace, etc.)
- `test` : ajout/correction tests
- `perf` : amélioration performance
- `ci` : CI/CD
- `build` : build system
- `revert` : annulation commit précédent

**✅ Exemples BONS :**
```
feat(pass): add family pass purchase
fix(turnstile): correct child detection bug
docs(readme): update installation instructions
test(pass): add unit tests for SuperCard
```

**❌ Exemples MAUVAIS :**
```
Corrigé le bug du démarrage
Comportement changé
Oups
Je pense que j'ai fix cette fois ?
```

**Test de qualité :**
> "If applied, this commit will _______"
> - ✅ "add family pass purchase"
> - ✅ "fix child detection bug"
> - ❌ "corriger le bug"

### 3. GitHub Actions (CI/CD)

**Fichiers obligatoires dans `.github/workflows/`**

#### `tests.yml` (obligatoire avant 22/01)
```yaml
name: Tests

on:
  pull_request:
  push:
    branches: [main, dev]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up JDK 17
        uses: actions/setup-java@v3
        with:
          java-version: '17'
      - name: Run tests
        run: mvn test
```

#### `semantic-pr.yml` (validation PR)
```yaml
name: Semantic PR

on:
  pull_request:
    types: [opened, edited, synchronize]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: amannn/action-semantic-pull-request@v5
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

### 4. Versioning Sémantique (Semantic Versioning)

**Format : MAJOR.MINOR.PATCH**
- MAJOR : breaking changes
- MINOR : nouvelles features (backward compatible)
- PATCH : bug fixes

**Exemples :**
- `1.0.0` : Première release stable
- `1.1.0` : Ajout SuperCarte
- `1.1.1` : Fix bug détection enfant

**Outil : release-it**
```bash
npm install --save-dev release-it
# Génère changelog + version + tag automatiquement
```

### 5. Workflow DevOps complet

```
┌──────────────┐
│  Code        │
│  (Feature)   │
└──────┬───────┘
       │ commit (conventional)
       ↓
┌──────────────┐
│  Branch      │
│  feature/x   │
└──────┬───────┘
       │ PR → dev
       ↓
┌──────────────┐
│  Build       │ ← GitHub Actions
│  + Tests     │   - mvn test
└──────┬───────┘   - checkstyle
       │             - coverage
       ↓
┌──────────────┐
│  Review      │
│  + Approve   │
└──────┬───────┘
       │ merge
       ↓
┌──────────────┐
│  dev branch  │
│  (unstable)  │
└──────┬───────┘
       │ PR → main (release)
       ↓
┌──────────────┐
│  Release     │ ← release-it
│  + Tag       │   - changelog
│  + Deploy    │   - version bump
└──────────────┘
```

### 6. Attendus DevOps pour le 22/01

- [x] `CONTRIBUTING.md` (stratégie de branching)
- [x] `.github/workflows/tests.yml` (tests auto)
- [x] `.github/workflows/semantic-pr.yml` (validation PR)
- [x] Au moins 1 PR mergée avec review
- [x] Tous les commits en conventional commits
- [ ] Changelog automatique (29/01 ou 02/02)

---

## 📝 MÉTHODE DE DÉMARRAGE (How to Start)

### Étape 1 : Composant simple + tests
```java
// 1. Créer une entité simple
@Entity
public class Pass { ... }

// 2. Créer le repository
public interface PassRepository extends CrudRepository<Pass, Long> { }

// 3. Créer le test
@SpringBootTest
class PassRepositoryTest {
    @Test
    void shouldSavePass() { ... }
}
```

### Étape 2 : CLI → Controller → Component
```java
// 1. CLI (commande)
public class BuyPassCommand implements Command {
    public void execute() {
        // Appel REST au controller
    }
}

// 2. Controller
@RestController
public class PassController {
    @PostMapping("/passes")
    public ResponseEntity<PassDTO> buyPass(...) { ... }
}

// 3. Component
@Service
public class PassPurchaser {
    public Pass buyPass(...) { ... }
}
```

### Étape 3 : Intégrer la banque
- Copier `bank` de CookieFactory
- Créer `BankProxy` dans le backend
- Tester end-to-end

### Étape 4 : Étendre (Rince and repeat)
- Ajouter portiques
- Ajouter panneau
- Ajouter statistiques
- etc.

---

## 🎓 PHILOSOPHIE SPRING & FRAMEWORKS

### Pourquoi Spring existe ?

**Les 5 objectifs de Spring :**
1. ✅ **Aider à coder proprement** (separation of concerns)
2. ✅ **Mettre l'accent sur l'essentiel** (la logique métier)
3. ✅ **Éviter la réécriture de code similaire** (DRY principle)
4. ✅ **Ne pas polluer la logique métier** (annotations, injection)
5. ✅ **Faciliter l'hétérogénéité** (interopérabilité avec systèmes externes)

### Les 3 piliers de Spring

#### 1. **Composants** (au centre de tout)
> "Une brique permettant la programmation par assemblage en se centrant sur la logique métier"

```java
// Interface = CONTRAT
public interface PassPurchaser {
    Pass buyPass(PassRequest request);
}

// Composant = IMPLÉMENTATION
@Component
public class PassPurchaserBean implements PassPurchaser {
    // Logique métier ici
}
```

**Règle d'or** : 
- **Interfaces = VERBES** (actions métier)
- **Entities = NOMS** (objets métier)

#### 2. **Containers** (gestion automatique)
> "Gère l'assemblage, le cycle de vie des composants et l'intégration des services orthogonaux"

Le container Spring :
- Crée les objets (instantiation)
- Injecte les dépendances (wiring)
- Gère le cycle de vie (création → destruction)
- Intègre les services (persistence, sécurité, transactions)

#### 3. **Separation of Concerns** (préoccupations orthogonales)

**Préoccupations orthogonales** = fonctionnalités qui "coupent" le code :
- 📝 Logging
- 🔒 Sécurité
- 💾 Persistance
- 🔄 Transactions
- 📊 Statistiques

**Solution : AOP (Aspect-Oriented Programming)**
```
Code métier pur
     +
Annotations (préoccupations orthogonales)
     =
Code final (tissé/woven)
```

### Concepts avancés Spring

#### Injection de dépendances (Hollywood Principle)
> "Don't call us, we'll call you"

```java
// ❌ MAUVAIS : Vous créez vos dépendances
public class MyService {
    private Repository repo = new RepositoryImpl(); // Couplage fort
}

// ✅ BON : Le container injecte
public class MyService {
    private final Repository repo;
    
    public MyService(Repository repo) { // Injection par constructeur
        this.repo = repo;
    }
}
```

#### Annotations (métadonnées de configuration)
```java
@Component      // → Spring gère le cycle de vie
@Service        // → Composant métier (= @Component sémantique)
@Repository     // → Accès données (= @Component sémantique)
@RestController // → Exposition REST
@Transactional  // → Gestion transactions
@Entity         // → Objet persistant
```

#### Intercepteurs (AOP en pratique)
Les intercepteurs permettent d'insérer du code **avant/après** une méthode sans modifier le code métier.

**Exemples d'utilisation :**
1. **Logs** : Afficher les paramètres avant/après chaque méthode
2. **Statistiques** : Compter les appels, mesurer le temps d'exécution
3. **Validation** : Vérifier les données reçues
4. **Sécurité** : Vérifier les droits d'accès
5. **Transactions** : Gérer commit/rollback automatiquement

#### Introspection (Reflection)
Spring utilise **java.lang.reflect** pour :
- Découvrir les méthodes/attributs d'une classe à l'exécution
- Invoquer des méthodes dynamiquement
- Créer des objets sans connaître leur type à la compilation
- Générer du code (proxies, repositories)

**Utilisations concrètes :**
- Auto-complétion dans IDE
- Génération des repositories Spring Data
- Sérialisation/désérialisation JSON
- Création des proxies pour @Transactional

### Interopérabilité (Communication externe)

#### Concepts clés
```
Client ←→ [Transport] ←→ [Marshalling/Unmarshalling] ←→ Serveur
         (HTTP/RMI)      (JSON/XML)
```

**Questions importantes :**
- Que passer en paramètre ? → **Identifiants, DTOs** (jamais les entities !)
- Quel contrat exposer ? → **Interfaces REST, OpenAPI**
- Comment sérialiser ? → **JSON par défaut** (Spring)

#### DTOs (Data Transfer Objects)
> "Découpler le modèle interne du modèle externe"

```java
// ❌ NE JAMAIS exposer directement l'entity
@GetMapping("/passes/{id}")
public Pass getPass(@PathVariable Long id) { // DANGER !
    return passRepository.findById(id);
}

// ✅ Toujours utiliser un DTO
@GetMapping("/passes/{id}")
public PassDTO getPass(@PathVariable Long id) {
    Pass pass = passRepository.findById(id);
    return PassDTO.from(pass); // Conversion
}
```

**Avantages des DTOs :**
- 🔒 Sécurité (ne pas exposer données sensibles)
- 🔧 Évolutivité (changer le modèle interne sans casser l'API)
- 📦 Optimisation (réduire la taille des échanges)

### Technologies d'interopérabilité Spring

Spring supporte plusieurs technologies de remoting :
- ✅ **REST (recommandé)** : HTTP + JSON
- RMI : Remote Method Invocation (Java pur)
- HTTP Invoker : Spring propriétaire
- JAX-WS : Web Services SOAP
- JMS : Messaging

**Pour SkiMaster : REST UNIQUEMENT** (avec JSON)

---

## 🏭 THE COOKIE FACTORY (TCF) - Projet de référence

### Vue d'ensemble TCF

**TCF = Votre bible architecturale**
> Repo : https://github.com/CookieFactoryInSpring/simpleTCFS

```
┌─────────────────────────────────────────────┐
│           The Cookie Factory                │
│  Système de vente de cookies personnalisés  │
└─────────────────────────────────────────────┘

Composants :
├── Backend (Spring Boot)
│   ├── Controllers REST
│   ├── Services métier
│   ├── Repositories
│   └── Entities
├── CLI (Spring Shell) - Interface ligne de commande
├── Bank (NestJS) - Service externe simplifié
└── PostgreSQL - Base de données
```

### Architecture TCF (Clean Architecture)

```
┌──────────────────────────────────────┐
│   CLI (Command Line Interface)      │ ← Spring Shell
└──────────────┬───────────────────────┘
               │ HTTP/JSON
┌──────────────▼───────────────────────┐
│   Presentation Layer                 │
│   (@RestController)                  │
│   - CustomerController               │
│   - CartController                   │
│   - OrderController                  │
└──────────────┬───────────────────────┘
               │ appels Java
┌──────────────▼───────────────────────┐
│   Domain Layer (Business Logic)     │
│   (@Component / @Service)            │
│   - CustomerRegistry                 │
│   - CartHandler                      │
│   - OrderProcessor                   │
└──────────────┬───────────────────────┘
               │
┌──────────────▼───────────────────────┐
│   Data Source Layer                  │
│   (@Repository / @Entity)            │
│   - CustomerRepository               │
│   - OrderRepository                  │
│   - Customer (Entity)                │
│   - Order (Entity)                   │
└──────────────────────────────────────┘
```

### Couches TCF (MVPLayers)

#### 1. **Controllers** (@RestController)
**Responsabilités :**
- DTO (Data Transfer Object) avec encoding/decoding
- Validation RAW des inputs (pas de logique métier)
- Gestion des erreurs HTTP (status codes)
- Coordination vers la couche métier

**Ce qu'ils NE font PAS :**
- ❌ Logique métier
- ❌ Accès direct à la DB
- ❌ État conversationnel (stateful)

```java
@RestController
@RequestMapping("/customers")
public class CustomerController {
    private final CustomerRegistry registry;
    
    public CustomerController(CustomerRegistry registry) {
        this.registry = registry;
    }
    
    @PostMapping
    public ResponseEntity<CustomerDTO> register(
        @RequestBody CustomerDTO dto
    ) {
        try {
            Customer customer = registry.register(
                dto.getName(), 
                dto.getCreditCard()
            );
            return ResponseEntity.ok(CustomerDTO.from(customer));
        } catch (AlreadyExistingCustomerException e) {
            return ResponseEntity.status(409).build();
        }
    }
}
```

#### 2. **Services** (@Component / @Service)
**Responsabilités :**
- **Façade de la logique métier** (actions visibles utilisateur)
- **DTOs ou IDs** en entrée/sortie
- **Démarrent les transactions** (@Transactional)

```java
@Component
public class CustomerRegistry {
    private final CustomerRepository repository;
    
    @Transactional
    public Customer register(String name, String creditCard) 
        throws AlreadyExistingCustomerException {
        
        if (repository.findByName(name).isPresent()) {
            throw new AlreadyExistingCustomerException(name);
        }
        
        Customer customer = new Customer(name, creditCard);
        return repository.save(customer);
    }
}
```

#### 3. **Business Components** (@Component)
**Responsabilités :**
- Composants **internes** de la logique métier
- Décomposition des comportements internes
- **Objets métier** en paramètres/résultats
- **Transactions obligatoires** (héritées ou propres)

```java
@Component
public class CartHandler {
    private final CustomerFinder finder;
    
    @Transactional
    public void addItem(Customer customer, Item item, int quantity) {
        Cart cart = customer.getCart();
        cart.add(item, quantity);
        // Pas besoin de save() : transaction gère la persistence
    }
}
```

#### 4. **Repositories** (@Repository)
**Responsabilités :**
- Façade technique vers la DB
- CRUD + requêtes basiques
- **Générés automatiquement** par Spring Data

```java
public interface CustomerRepository 
    extends CrudRepository<Customer, Long> {
    
    Optional<Customer> findByName(String name);
}
```

#### 5. **Connectors** (Proxies)
**Responsabilités :**
- Interfaces vers systèmes externes
- **DTOs en entrée/sortie**
- Gestion des erreurs réseau

```java
@Component
public class BankProxy {
    private final RestClient restClient;
    
    public boolean pay(String creditCard, double amount) {
        // Appel HTTP vers la banque
        return restClient.post()
            .uri("/pay")
            .body(new PaymentRequest(creditCard, amount))
            .retrieve()
            .body(Boolean.class);
    }
}
```

### Clean Architecture Flow (TCF)

```
User Request (CLI)
       ↓
Controller (REST)
       ↓
Service (Facade métier) ← Démarre transaction
       ↓
Business Component      ← Logique métier pure
       ↓
Repository              ← Accès données
       ↓
Database
```

**Règles strictes :**
1. Les dépendances pointent **vers l'intérieur** (vers le métier)
2. Le métier **ne dépend de rien** (pure business logic)
3. Les couches externes **dépendent du métier**, jamais l'inverse

### Structure projet TCF

```
simpleTCFS/
├── backend/              ← Spring Boot
│   ├── src/main/java/
│   │   └── fr.univcotedazur.simpletcfs/
│   │       ├── components/      ← Business logic
│   │       ├── controllers/     ← REST endpoints
│   │       ├── entities/        ← JPA entities
│   │       ├── repositories/    ← Data access
│   │       ├── exceptions/      ← Business exceptions
│   │       └── interfaces/      ← Contracts
│   ├── src/main/resources/
│   │   └── application.yaml     ← Config Spring
│   └── pom.xml
│
├── cli/                  ← Spring Shell
│   ├── src/main/java/
│   │   └── commands/            ← CLI commands
│   └── pom.xml
│
├── bank/                 ← NestJS (service externe)
│   ├── src/
│   └── package.json
│
├── docker-compose.yml    ← Orchestration
└── README.md
```

### Déploiement TCF (Docker Compose)

```yaml
# docker-compose.yml
services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: tcfs
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
    ports:
      - "5432:5432"
  
  backend:
    build: ./backend
    depends_on:
      - postgres
      - bank
    ports:
      - "8080:8080"
  
  bank:
    build: ./bank
    ports:
      - "9090:9090"
  
  cli:
    build: ./cli
    depends_on:
      - backend
```

**Commandes essentielles :**
```bash
# Démarrer tout le stack
docker-compose up

# Rebuild après modifications
docker-compose up --build

# Stopper
docker-compose down
```

### Comment réutiliser TCF pour SkiMaster ?

**Étape 1 : Comprendre TCF**
- ✅ Lire le README complet
- ✅ Étudier l'architecture (diagrammes)
- ✅ Exécuter TCF localement
- ✅ Tester les commandes CLI
- ✅ Analyser le code (un composant à la fois)

**Étape 2 : Extraire une partie utile**
1. **Copier la structure** (packages, pom.xml)
2. **Adapter les entities** (Pass, Turnstile au lieu de Customer, Order)
3. **Réutiliser les patterns** (Controller → Service → Repository)
4. **Garder la config** (application.yaml, docker-compose.yml)

**Étape 3 : Étendre progressivement**
```
TCF Structure
     ↓
SkiMaster Pass Purchase (premier scénario)
     ↓
+ Turnstiles (services externes)
     ↓
+ Dashboard (Sophie)
     ↓
+ Statistics
```

### Analogies TCF ↔ SkiMaster

| TCF | SkiMaster |
|-----|-----------|
| Customer | Skier |
| Recipe | PassType |
| Order | PassPurchase |
| Cart | (pas d'équivalent direct) |
| Bank (externe) | Bank (même système) |
| CLI | CLI (même principe) |
| - | Turnstile (service externe) |
| - | DisplayPanel (service externe) |

### Configuration TCF à respecter

**Fichiers critiques à NE PAS modifier :**

1. **pom.xml** (sauf versions)
```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.5.9</version>
</parent>
```

2. **application.yaml**
```yaml
spring:
  mvc:
    controllers:
      transactional: false  # ⚠️ CRUCIAL !
  jpa:
    hibernate:
      ddl-auto: update
    show-sql: true
```

3. **Structure packages** (respecter la même organisation)

### Points clés TCF pour SkiMaster

✅ **À copier/réutiliser :**
- Structure 3-tiers complète
- Configuration Docker Compose
- Pattern DTO (conversion entity ↔ DTO)
- Gestion exceptions (@RestControllerAdvice)
- Tests (unit, integration, BDD)
- CLI avec Spring Shell

❌ **À adapter :**
- Entities (Pass, Turnstile, DisplayPanel vs Customer, Order)
- Business logic (ski vs cookies)
- Services externes (Turnstiles, Panel vs Bank seulement)

---

## 🎓 CONCEPTS CLÉS À MAÎTRISER

### DevOps
- ✅ CI/CD pipeline
- ✅ Conventional Commits
- ✅ Semantic Versioning
- ✅ Pull Requests + Code Review
- ✅ Branching strategy (Git Flow)
- ✅ Automated testing

### Spring/Java
- ✅ Dependency Injection (constructor)
- ✅ 3-tiers architecture
- ✅ REST controllers (stateless)
- ✅ JPA/Hibernate (entities, repositories)
- ✅ Transactions (@Transactional)
- ✅ DTO pattern
- ✅ Exception handling

### Testing
- ✅ Unit tests (@SpringBootTest)
- ✅ Mocking (@MockBean, Mockito)
- ✅ Controller tests (@WebMvcTest)
- ✅ Integration tests (full backend)
- ✅ REST client tests (@RestClientTest)
- ✅ BDD (Cucumber - optionnel)

---

## ⚠️ PIÈGES À ÉVITER

### ❌ NE JAMAIS FAIRE

1. **Ajouter Lombok ou MapStruct** → Faute grave
2. **Mettre logique métier dans Controller** → Violation architecture
3. **Utiliser WebFlux** → Explicitement interdit
4. **@Autowired sur attributs** (sauf tests) → Mauvaise pratique
5. **Oublier equals/hashCode sur entities** → Bugs JPA
6. **Utiliser l'ID DB dans equals** → Erreur critique
7. **Controller stateful** → Violation REST
8. **Commits non conventionnels** → Échec pipeline
9. **Merger sans PR** → Violation workflow
10. **Pas de tests** → Échec évaluation

### ✅ BONNES PRATIQUES

1. **Toujours** commencer par un test
2. **Injection par constructeur** (1 seul = pas besoin @Autowired)
3. **Controllers stateless** (pas d'état)
4. **@Transactional sur services** (pas sur controllers)
5. **DTO pour isolation** (jamais exposer entities directement)
6. **Commits atomiques** et conventionnels
7. **PR pour tout** (même petits changements)
8. **Code review systématique**
9. **Tests avant chaque commit**
10. **Documentation à jour**

---

## 📚 RESSOURCES ESSENTIELLES

### Référence principale
**CookieFactory** : https://github.com/CookieFactoryInSpring/simpleTCFS
- Architecture de référence OBLIGATOIRE
- Exemples de tests
- Configuration complète
- Documentation détaillée

### Documentation technique
- Spring Boot 3.5.9 : https://spring.io/projects/spring-boot
- Conventional Commits : https://www.conventionalcommits.org
- Semantic Versioning : https://semver.org
- GitHub Actions : https://docs.github.com/en/actions
- Cucumber : https://cucumber.io/docs

### Outils DevOps
- `release-it` : https://github.com/release-it/release-it
- `action-semantic-pull-request` : https://github.com/amannn/action-semantic-pull-request

---

## 📊 CRITÈRES D'ÉVALUATION (Ce qui compte)

### Démo Feature 1 (35%)
- ✅ Tous les scénarios fonctionnels
- ✅ Architecture respectée (CookieFactory)
- ✅ Pas de bugs majeurs
- ✅ Code propre et organisé
- ✅ Tests passent

### Architecture (35% - déjà passé)
- ✅ Diagrammes clairs et justifiés
- ✅ Use cases pertinents
- ✅ Composants bien définis
- ✅ Objets métier cohérents
- ✅ Interfaces Java documentées

### Entretien technique (10%)
- ✅ Compréhension architecture
- ✅ Justification choix techniques
- ✅ Maîtrise Spring/DevOps
- ✅ Qualité du code

### DevOps (intégré)
- ✅ CI/CD fonctionnel
- ✅ Tests automatisés
- ✅ Commits conventionnels
- ✅ PR + reviews
- ✅ Versioning

### Contrôle écrit (20%)
- Théorie ISA + DevOps

---

## 🎯 PLAN D'ACTION IMMÉDIAT

### Cette semaine (avant 22/01)
1. ✅ Setup Git (main + dev)
2. ✅ CONTRIBUTING.md
3. ✅ GitHub Actions (tests)
4. ✅ Validation PR (semantic)
5. ✅ Premier composant + test

### Semaine prochaine
1. ✅ Changelog automatique (29/01 ou 02/02)
2. 🔄 Développement scénarios MVP
3. 🔄 Tests end-to-end
4. 🔄 CLI fonctionnelle

### Avant démo (2-5 mars)
1. 🔄 Tous les scénarios implémentés
2. 🔄 Tests passent
3. 🔄 Docker compose prêt
4. 🔄 Documentation à jour
5. ✅ Répétition démo

---

## 💡 CONSEILS FINAUX

1. **Référez-vous TOUJOURS à CookieFactory** en cas de doute
2. **Testez AVANT de commiter**
3. **Faites des commits petits et fréquents**
4. **Communiquez en équipe** (Slack)
5. **Demandez de l'aide tôt** (feedback 1-2 semaines)
6. **Ne réinventez pas la roue** → Copiez la structure CookieFactory
7. **Documentez au fur et à mesure**
8. **Préparez la démo à l'avance**
9. **Backup régulier** du code
10. **Restez calme** et méthodique

---

## ✨ VERSION DU DOCUMENT

- **Version** : 2.0.0 - COMPLÈTE
- **Date** : 5 février 2026
- **Dernière mise à jour** : Intégration complète de TOUS les cours
- **Statut** : ✅ COMPLET - Prêt pour la démo du 2-5 mars

---

## 📚 RÉCAPITULATIF COMPLET DES COURS INTÉGRÉS

### ✅ Cours intégrés dans ce document

1. **Sujet SkiMaster** (Étape 1 MVP + Démo finale)
2. **DevOps Foundations** (CI/CD, Conventional Commits, Versioning)
3. **Spring Basics** (Components, DI, Containers)
4. **Spring REST Services** (Controllers, DTO, REST APIs)
5. **ORM & Persistence** (JPA, Entities, Repositories, Transactions)
6. **Testing in Spring** (JUnit, Mockito, Cucumber, Integration tests)
7. **How to Start** (Méthodologie de démarrage)
8. **Frameworks** (Philosophie Spring, AOP, Interopérabilité)
9. **The Cookie Factory (TCF)** (Architecture de référence)

### 📖 Contenu par section

| Section | Contenu |
|---------|---------|
| 📅 Calendrier | Toutes les dates + deadlines critiques |
| 👥 Personas | 7 acteurs détaillés (Julien, Sophie, Marc, etc.) |
| 🚀 MVP Étape 1 | 5 scénarios obligatoires pour démo mars |
| 🏗️ Architecture | 3-tiers Spring, Clean Architecture, TCF |
| ⚠️ Contraintes | Stack technique IMPOSÉE, violations = faute grave |
| 🔧 Spring | Components, DI, Transactions, Repositories |
| 🧪 Testing | Stratégie complète (unit, integration, BDD) |
| 🔄 DevOps | Git flow, CI/CD, Conventional Commits |
| 🎓 Philosophie | AOP, IoC, Separation of Concerns |
| 🏭 TCF | Projet de référence complet à réutiliser |

---

## 🎯 CHECKLIST AVANT DÉMO (2-5 MARS)

### Architecture & Code
- [ ] Structure 3-tiers respectée (Presentation/Domain/Data)
- [ ] Tous les composants avec interfaces
- [ ] Injection par constructeur (pas @Autowired sur attributs)
- [ ] Controllers stateless (pas de logique métier)
- [ ] @Transactional sur services (PAS sur controllers)
- [ ] DTOs pour tous les échanges externes
- [ ] equals/hashCode sur toutes les entities (sans l'ID DB)

### Fonctionnalités MVP
- [ ] ✅ Achat forfait (Julien SuperCarte + Stéphanie famille)
- [ ] ✅ Passage portique (validation + détection enfant)
- [ ] ✅ Signalement problème (Marc ferme portique)
- [ ] ✅ Dashboard Sophie (temps réel + réouverture)
- [ ] ✅ Statistiques fin de journée

### Services externes
- [ ] 2 Portiques fonctionnels (NestJS ou Spring)
- [ ] 1 Panneau d'affichage fonctionnel
- [ ] 1 Banque (ultra-simplifiée de TCF)
- [ ] Docker Compose opérationnel

### Tests
- [ ] Tests unitaires (composants)
- [ ] Tests controllers (MockMvc)
- [ ] Tests intégration (full backend)
- [ ] Tests passent dans la CI
- [ ] Coverage > 70% (recommandé)

### DevOps
- [ ] Branches main + dev
- [ ] CONTRIBUTING.md présent
- [ ] Tous commits en Conventional Commits
- [ ] GitHub Actions (tests + semantic PR)
- [ ] Au moins 5 PRs mergées avec review
- [ ] Versioning sémantique (tags)
- [ ] Changelog automatique

### Documentation
- [ ] README.md clair (installation, lancement)
- [ ] Architecture.md (diagrammes justifiés)
- [ ] Commentaires JavaDoc sur interfaces publiques
- [ ] Docker instructions

### Démo préparée
- [ ] Script de démo écrit
- [ ] Scénarios testés end-to-end
- [ ] Backup du code (git tag)
- [ ] Vidéo de secours (optionnel mais recommandé)
- [ ] Slides de présentation (10 min max)

---

## 🆘 FAQ - QUESTIONS FRÉQUENTES

### Q: Puis-je utiliser Lombok ?
**R: NON. Interdiction absolue. Violation = faute grave.**

### Q: Dois-je faire une vraie banque ?
**R: NON. Utiliser la version ultra-simplifiée de TCF.**

### Q: Dois-je créer une IHM graphique ?
**R: NON. Tout passe par la CLI (Command Line Interface).**

### Q: WebFlux ou Spring MVC classique ?
**R: Spring MVC classique UNIQUEMENT. WebFlux est interdit.**

### Q: Où mettre @Transactional ?
**R: Sur les SERVICES (@Component), JAMAIS sur les Controllers.**

### Q: Puis-je modifier le pom.xml de TCF ?
**R: Seulement les versions. La structure doit rester identique.**

### Q: Comment structurer mes packages ?
**R: Exactement comme TCF (components, controllers, entities, repositories).**

### Q: DTOs obligatoires partout ?
**R: OUI pour tout échange externe (REST, services externes). NON en interne.**

### Q: Combien de tests ?
**R: Minimum : 1 test par composant + tests integration critiques.**

### Q: La démo doit durer combien de temps ?
**R: ~15-20 minutes (présentation + démo live).**

---

## 🚨 ERREURS FATALES À ÉVITER

| ❌ Erreur | ✅ Solution |
|----------|-----------|
| Ajouter Lombok/MapStruct | Utiliser Java pur |
| Logique métier dans Controller | Déplacer vers @Service |
| @Autowired sur attributs | Injection par constructeur |
| Exposer Entity directement en REST | Toujours utiliser DTO |
| Utiliser l'ID DB dans equals() | Utiliser attributs métier |
| @Transactional sur Controller | Mettre sur @Service |
| Commits non conventionnels | Format: `type(scope): description` |
| Merger sans PR | TOUJOURS passer par PR + review |
| Pas de tests | Minimum 1 test/composant |
| Modifier structure TCF | Respecter EXACTEMENT la structure |

---

## 📞 RESSOURCES & SUPPORT

### 🔗 Liens essentiels
- **CookieFactory (TCF)** : https://github.com/CookieFactoryInSpring/simpleTCFS
- **Conventional Commits** : https://www.conventionalcommits.org
- **Spring Boot Docs** : https://spring.io/projects/spring-boot
- **GitHub Actions** : https://docs.github.com/en/actions

### 👥 Support enseignants
- **Slack** : #si4-isadevops
- **Délai réponse** : 72h max
- **Feedback rendus** : 1-2 semaines

### 📅 Horaires critiques
- **Tests auto** : Avant 22/01 (PASSÉ)
- **Changelog** : 29/01 ou 02/02
- **DÉMO** : 2 ou 5 mars ⚠️
- **Contrôle écrit** : 2 avril
- **Entretien tech** : 8 avril

---

## 💪 MOTIVATION FINALE

### Ce que vous DEVEZ retenir

1. **TCF est votre meilleur ami** - Copiez sa structure
2. **La démo du 2-5 mars est CRITIQUE** (35% de la note)
3. **Les contraintes techniques sont NON-NÉGOCIABLES**
4. **Testez AVANT de commiter**
5. **Travaillez en équipe** (6 personnes = 6 cerveaux)

### Vous avez TOUT pour réussir

✅ Un sujet clair (SkiMaster MVP)  
✅ Un projet de référence parfait (TCF)  
✅ Une stack technique éprouvée (Spring Boot 3.5.9)  
✅ Ce document de synthèse complet  
✅ Le support des enseignants (Slack)  
✅ Une méthodologie (How to Start)  

### La clé du succès

> **"Commencer petit, tester souvent, livrer régulièrement"**

1. Un composant à la fois
2. Un test pour chaque composant
3. Un commit conventionnel par feature
4. Une PR par fonctionnalité
5. Une review systématique

---

## ✨ VERSION DU DOCUMENT

- **Version** : 2.0.0 - COMPLÈTE
- **Date** : 5 février 2026
- **Dernière mise à jour** : Intégration complète de TOUS les cours
- **Statut** : ✅ COMPLET - Prêt pour la démo du 2-5 mars

---

*🚀 Bon courage pour le projet ! Ce document est votre bible - gardez-le précieusement !*
