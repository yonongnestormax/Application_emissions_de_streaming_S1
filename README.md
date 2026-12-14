#  Application d'émissions de streaming — Flutter (version classique et version MVC)

Projet réalisé dans le cadre de la formation **D-CLIC — Développement Mobile, Niveau Approfondi**, **Activité n°1 : « Application du modèle MVC »**.

L'application affiche une grille réactive d'émissions de streaming. Un clic sur une émission ouvre un écran de détail avec l'image (animation **Hero**), le nom, la chaîne et une liste de diffusions aux dates aléatoires. Elle est développée **deux fois**, pour comparer deux façons d'organiser le même code :

| Version | Dossier | Principe |
|---|---|---|
| 1. Classique | `emission_streaming_version_classique/` | Tout le code dans un seul fichier, `lib/main.dart` |
| 2. MVC | `emission_streaming_version_mvc/` | Code séparé en trois couches : Modèle, Vue, Contrôleur |

## 📦 Contenu du rendu

```text
Activite1_MVC.zip
├── README.md                              ← ce fichier
├── schema_mvc_couches.png                 ← schéma des échanges entre les 3 couches
├── schema_mvc_sequence.png                ← schéma du déroulement d'un clic sur une émission
├── emission_streaming_version_classique/  ← version 1
└── emission_streaming_version_mvc/        ← version 2
```

## 🎯 Fonctionnalités (identiques dans les deux versions)

- Barre d'application **ambre** : loupe, titre « Vos émissions en streaming », icône liste.
- Grille **réactive** de 6 émissions (le nombre de colonnes s'adapte à la largeur de l'écran).
- Chaque carte affiche l'image, le nom de l'émission et la chaîne radio, avec ombre et coins arrondis.
- Clic sur une carte : navigation vers l'écran de détail, avec transition **Hero** de l'image.
- Écran de détail : image, bandeau violet (nom et chaîne), puis **5 diffusions** avec icône de volume et date, triées de la plus récente à la plus ancienne.
- Barre de navigation inférieure (Accueil, Recherche, Profil). Les onglets sont sélectionnables, mais ils n'ouvrent pas encore d'écran, comme le prévoit l'énoncé.

## 🛠️ Technologies utilisées

- **Flutter** et **Dart**
- Package **`responsive_grid`** (grille réactive)
- Widgets : `Scaffold`, `AppBar`, `BottomNavigationBar`, `Hero`, `GestureDetector`, `ClipRRect`, `ListenableBuilder` (version MVC)
- **Aucune base de données** : l'application peut donc être testée sur navigateur (Chrome) comme sur Android.

---

# 1️⃣ Version classique

Tout le code est dans `lib/main.dart`, réparti en cinq classes :

| Classe | Type | Rôle |
|---|---|---|
| `MonApplication` | `StatelessWidget` | Point d'entrée, configure le `MaterialApp` |
| `MapremierePage` | `StatefulWidget` | Page d'accueil : `AppBar`, corps et barre du bas (elle retient l'onglet sélectionné) |
| `PartieGrilleImage` | `StatelessWidget` | Grille `ResponsiveGridList` contenant les 6 émissions, écrites en dur |
| `IdentificationStreaming` | `StatelessWidget` | Carte d'une émission, cliquable, qui contient le `Navigator.push` |
| `AlbumStreaming` | `StatelessWidget` | Page de détail, qui génère elle-même les dates aléatoires |

**Limites de cette version** (c'est ce que MVC va corriger) :

- Les données, l'affichage et la navigation sont mélangés dans les mêmes classes.
- Les dates aléatoires sont générées dans `build()` : elles **changent** à chaque reconstruction de l'écran.
- La logique de génération est impossible à tester sans lancer l'interface.

---

# 2️⃣ Version MVC

## Arborescence

```text
emission_streaming_version_mvc/
├── lib/
│   ├── main.dart                          # assemble l'application
│   ├── models/                            # MODÈLE
│   │   ├── emission.dart
│   │   └── diffusion.dart
│   ├── controllers/                       # CONTRÔLEUR
│   │   └── emission_controller.dart
│   └── views/                             # VUE
│       ├── home_page.dart
│       ├── grille_emissions.dart
│       ├── carte_emission.dart
│       └── detail_page.dart
├── assets/images/                         # 6 images des émissions
├── test/widget_test.dart                  # tests automatisés
└── pubspec.yaml
```

## Répartition des responsabilités

### 🟩 Modèle (`models/`) : les données et les règles

| Fichier | Rôle |
|---|---|
| `emission.dart` | Classe `Emission` : `id`, `nom`, `chaine`, `cheminImage`, et l'étiquette `tagHero` utilisée pour l'animation Hero |
| `diffusion.dart` | Classe `Diffusion` : `numero`, `date`, `dureeMinutes`, `dateFormatee`, et la méthode `genererAleatoires()` qui produit les diffusions triées |

- Il ne contient **aucun import de `flutter/material.dart`**, ni `BuildContext`, ni `setState`.
- Il ne sait pas comment les données seront affichées.

### 🟨 Contrôleur (`controllers/`) : la coordination

| Élément de `EmissionController` | Rôle |
|---|---|
| `loadEmissions()` | Construit la liste des 6 émissions (données simulées) |
| `getEmissions()` | Fournit cette liste à la Vue (liste non modifiable) |
| `onEmissionSelected(emission)` | Reçoit le choix de l'utilisateur et renvoie l'émission, **sans naviguer** |
| `getDiffusions(emission)` | Obtient les diffusions auprès du Modèle **une seule fois** par émission, puis les mémorise |
| `ongletCourant`, `changerOnglet()` | Retiennent l'onglet sélectionné dans la barre du bas |
| `notifyListeners()` | Prévient la Vue que les données ont changé |

- Il étend `ChangeNotifier`, mais ne contient **aucun widget** et **aucun `Navigator`**.

### 🟦 Vue (`views/`) : l'affichage et les interactions

| Fichier | Rôle |
|---|---|
| `home_page.dart` | Écran principal. Il écoute le Contrôleur (`ListenableBuilder`) et **déclenche la navigation** (`Navigator.push`) |
| `grille_emissions.dart` | Reçoit une liste d'émissions et un callback `onEmissionTap`, affiche la grille |
| `carte_emission.dart` | Widget purement visuel : reçoit une `Emission` et une fonction `onTap` |
| `detail_page.dart` | Reçoit une `Emission` et ses diffusions déjà prêtes, et les affiche |

- Les Vues ne contiennent **ni calcul métier, ni génération de dates, ni accès aux données**.

### ⚙️ `main.dart` : l'assemblage

Il crée **une seule fois** le Contrôleur, charge les données (`loadEmissions()`), puis le passe à `HomePage` par le constructeur.

## Règles à retenir

1. Le **Modèle** n'importe jamais Flutter.
2. La **Vue** n'a aucune logique métier : elle affiche et remonte les clics.
3. Le **Contrôleur** ne dessine rien et ne navigue pas : la navigation est la responsabilité de la Vue.

## 🔄 Schéma des échanges entre les trois couches

Lecture du schéma :

1. L'utilisateur interagit avec la **Vue**.
2. La Vue transmet l'action au **Contrôleur** (`onEmissionSelected()`, `getDiffusions()`).
3. Le Contrôleur lit ou construit les données dans le **Modèle**.
4. Le Modèle renvoie des objets `Emission` et `Diffusion`.
5. Le Contrôleur prévient la Vue (`notifyListeners()`) et lui fournit les données.
6. La Vue affiche le résultat et gère elle-même la navigation.

### Déroulement détaillé d'un clic sur une émission

## ✅ Bénéfices constatés de MVC

| Point | Version classique | Version MVC |
|---|---|---|
| Données des émissions | Écrites en dur dans la grille | `loadEmissions()` dans le Contrôleur |
| Paramètres d'une carte | 4 chaînes de caractères | Un objet `Emission` |
| Dates aléatoires | Recalculées dans `build()`, donc instables | Générées une fois et mémorisées : elles ne changent plus |
| Onglet du bas | `setState` dans la Vue | `changerOnglet()` dans le Contrôleur |
| Navigation | Dans la carte | Dans `HomePage` ; la carte reçoit seulement un `onTap` |
| Tests | Logique enfouie dans `build()`, difficile à tester | Modèle et Contrôleur testables sans interface |
| Évolution (API, base de données) | Tout le code est à modifier | Seul le Contrôleur (et le Modèle) change ; les Vues restent intactes |

---

# 🚀 Exécuter l'application

## Prérequis

- **Flutter SDK** installé et configuré ([guide officiel](https://docs.flutter.dev/get-started/install))
- **VS Code** avec les extensions Flutter et Dart
- Un navigateur Chrome, un émulateur Android ou un appareil physique

## Étapes (à répéter pour chaque version)

1. Ouvrir le dossier de la version voulue dans VS Code :
   - `emission_streaming_version_classique`, ou
   - `emission_streaming_version_mvc`

2. Récupérer les dépendances :
   ```bash
   flutter pub get
   ```

3. Lancer l'application :
   ```bash
   flutter run -d chrome     # sur navigateur
   flutter run               # sur émulateur ou appareil (choisir l'appareil proposé)
   ```

> **Remarque** : les dossiers `build/` et `.dart_tool/` sont volontairement absents du rendu (supprimés avec `flutter clean` pour alléger le ZIP). Ils sont régénérés automatiquement par `flutter pub get` et `flutter run`.

# 🧪 Tester l'application

## Test manuel (les deux versions)

| Action | Résultat attendu |
|---|---|
| Lancer l'application | Grille de 6 émissions, barre ambre, barre de navigation en bas |
| Redimensionner la fenêtre Chrome | Le nombre de colonnes de la grille change |
| Toucher une émission | L'écran de détail s'ouvre, l'image « voyage » (animation Hero) |
| Observer le détail | Nom, chaîne, 5 diffusions triées avec icône de volume et date |
| Appuyer sur la flèche retour | Retour à la grille, avec l'animation Hero inverse |
| Appuyer sur un onglet du bas | L'onglet est sélectionné (aucune page ne s'ouvre) |
| **Version MVC** : rouvrir plusieurs fois la même émission | Les **dates restent identiques** |
| **Version classique** : rouvrir la même émission | Les dates **changent** à chaque ouverture |

---

# 👤 Auteur

Projet réalisé par **Yonong Nestor Max**, dans le cadre de la formation D-CLIC — Développement Mobile, Niveau Approfondi.
