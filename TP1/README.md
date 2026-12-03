# TP N°1 — CRUD PHP sans base de données
**Gestion de données avec JSON & XML · Arrays & POO**

> **Module M107** · Développer des sites web dynamiques · Partie 2  
> **Niveau :** 1ère année · **Prérequis :** Ch1 + Ch2 + Ch3  
> **Outils :** PHP 8, Bootstrap 5, JSON, XML — pas de JavaScript, pas de BDD

---

## Objectifs du TP

- Implémenter un CRUD complet sans base de données
- Maîtriser la lecture/écriture de fichiers JSON et XML en PHP
- Comparer l'approche procédurale (arrays) et orientée objet (POO)
- Utiliser `__DIR__` pour les chemins absolus portables
- Utiliser les fonctionnalités PHP 8 : `match`, `fn()=>`, `??`, `?->`

---

## Structure du TP

| Document     | Contenu                          | Stockage | Approche    |
|--------------|----------------------------------|----------|-------------|
| Exercice 1   | Tutoriel guidé — Gestion d'étudiants | JSON | Arrays      |
| Exercice 2   | Tutoriel guidé — Gestion d'étudiants | JSON | POO         |
| Exercice 3   | Bibliothèque de livres           | XML      | Arrays + POO |
| Exercice 4   | Catalogue de produits            | JSON     | Arrays + POO |
| Exercice 5   | Répertoire de contacts           | XML      | Arrays + POO |
| Exercice 6   | Agenda de tâches (To-Do)         | JSON     | Arrays + POO |
| Exercice 7   | Gestion de notes de cours        | XML      | Arrays + POO |

---

## Exercice 1 — Tutoriel : Gestion d'étudiants avec Arrays et JSON

> **Format tutoriel · Durée estimée : 2h · Stockage : JSON**

### Contexte

Vous allez construire pas à pas une mini-application web permettant de gérer une liste d'étudiants. Les données sont stockées dans un fichier **etudiants.json**. Chaque étape ajoute une fonctionnalité au projet. À la fin, vous disposerez d'un CRUD complet (Create, Read, Update, Delete) sans base de données.

> ⚠️ **Prérequis :** avoir compris Ch1 (types, boucles, formulaires GET/POST) et Ch2 (fichiers JSON). Pas de JavaScript — tout se passe côté serveur PHP.

### Structure du projet

```
crud_arrays/
├── etudiants.json      ← fichier de données
├── index.php           ← liste + navigation
├── ajouter.php         ← formulaire + traitement ajout
├── modifier.php        ← formulaire pré-rempli + traitement
├── supprimer.php       ← traitement suppression (GET)
└── rechercher.php      ← formulaire de recherche (GET)
```

### Fichier de départ : etudiants.json

Créez ce fichier à la racine du projet. Il servira de base de données :

```json
[
  { "id": 1, "nom": "Alami",   "prenom": "Youssef", "note": 15.5, "filiere": "Informatique" },
  { "id": 2, "nom": "Benali",  "prenom": "Sara",    "note": 12.0, "filiere": "Réseau" },
  { "id": 3, "nom": "Chraibi", "prenom": "Karim",   "note": 8.5,  "filiere": "Informatique" }
]
```

---

### Étape 1 — Lire et afficher la liste (Read)

**Fichier : `index.php`**  
**Objectif :** lire le fichier JSON, décoder les données et afficher la liste dans un tableau Bootstrap.

```php
<?php
$fichier = __DIR__ . "/etudiants.json";

// Lecture du fichier JSON
function lireDonnees(string $fichier): array {
    if (!file_exists($fichier)) return [];
    $json = file_get_contents($fichier);
    return json_decode($json, true) ?? [];
}

$etudiants = lireDonnees($fichier);
?>
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Gestion Étudiants</title>
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css">
</head>
<body class="bg-light">
<div class="container mt-4">
  <h1 class="mb-3">Liste des étudiants</h1>
  <a href="ajouter.php" class="btn btn-success mb-3">+ Ajouter</a>
  <table class="table table-bordered table-hover">
    <thead class="table-dark">
      <tr><th>ID</th><th>Nom</th><th>Prénom</th><th>Note</th><th>Filière</th><th>Actions</th></tr>
    </thead>
    <tbody>
      <?php foreach ($etudiants as $e): ?>
      <tr class="<?= $e['note'] < 10 ? 'table-danger' : '' ?>">
        <td><?= htmlspecialchars($e['id']) ?></td>
        <td><?= htmlspecialchars($e['nom']) ?></td>
        <td><?= htmlspecialchars($e['prenom']) ?></td>
        <td><?= $e['note'] ?>/20
          <?php
          // PHP 8 : match pour la mention
          $mention = match(true) {
            $e['note'] >= 16 => '<span class="badge bg-success">Très bien</span>',
            $e['note'] >= 14 => '<span class="badge bg-primary">Bien</span>',
            $e['note'] >= 12 => '<span class="badge bg-info text-dark">Assez bien</span>',
            $e['note'] >= 10 => '<span class="badge bg-warning text-dark">Passable</span>',
            default          => '<span class="badge bg-danger">Insuffisant</span>',
          };
          echo $mention;
          ?>
        </td>
        <td><?= htmlspecialchars($e['filiere']) ?></td>
        <td>
          <a href="modifier.php?id=<?= $e['id'] ?>" class="btn btn-warning btn-sm">Modifier</a>
          <a href="supprimer.php?id=<?= $e['id'] ?>" class="btn btn-danger btn-sm"
             onclick="return confirm('Supprimer ?')">Supprimer</a>
        </td>
      </tr>
      <?php endforeach; ?>
    </tbody>
  </table>
</div>
</body></html>
```

> 💡 **Points clés :** `file_get_contents()` + `json_decode()` pour lire · `htmlspecialchars()` obligatoire pour afficher · `match` (PHP 8) pour la mention.

---

### Étape 2 — Ajouter un étudiant (Create)

**Fichier : `ajouter.php`**  
**Objectif :** afficher un formulaire POST, valider les données, générer un ID unique et sauvegarder.

```php
<?php
$fichier = __DIR__ . "/etudiants.json";

function lireDonnees(string $f): array {
    if (!file_exists($f)) return [];
    return json_decode(file_get_contents($f), true) ?? [];
}

function sauvegarder(string $f, array $data): void {
    $json = json_encode($data, JSON_PRETTY_PRINT | JSON_UNESCAPED_UNICODE);
    file_put_contents($f, $json);
    error_log("Données sauvegardées : " . count($data) . " entrées");
}

$erreurs = [];

if ($_SERVER["REQUEST_METHOD"] === "POST") {
    $nom     = trim($_POST["nom"]     ?? "");
    $prenom  = trim($_POST["prenom"]  ?? "");
    $note    = $_POST["note"]          ?? "";
    $filiere = trim($_POST["filiere"] ?? "");

    // Validation
    if (empty($nom))    $erreurs[] = "Le nom est obligatoire.";
    if (empty($prenom)) $erreurs[] = "Le prénom est obligatoire.";
    if (!is_numeric($note) || $note < 0 || $note > 20)
        $erreurs[] = "La note doit être entre 0 et 20.";
    if (empty($filiere)) $erreurs[] = "La filière est obligatoire.";

    if (empty($erreurs)) {
        $etudiants = lireDonnees($fichier);
        // Générer un ID unique
        $maxId = empty($etudiants) ? 0 : max(array_column($etudiants, "id"));
        $etudiants[] = [
            "id"      => $maxId + 1,
            "nom"     => $nom,
            "prenom"  => $prenom,
            "note"    => (float)$note,
            "filiere" => $filiere,
        ];
        sauvegarder($fichier, $etudiants);
        header("Location: index.php");
        exit;
    }
}
?>
<!-- HTML : formulaire Bootstrap -->
<form method="post" action="ajouter.php">
  <?php foreach ($erreurs as $e): ?>
    <div class="alert alert-danger"><?= htmlspecialchars($e) ?></div>
  <?php endforeach; ?>
  <div class="mb-3"><label>Nom</label>
    <input name="nom" class="form-control" value="<?= htmlspecialchars($_POST['nom'] ?? '') ?>"></div>
  <div class="mb-3"><label>Prénom</label>
    <input name="prenom" class="form-control"></div>
  <div class="mb-3"><label>Note /20</label>
    <input name="note" type="number" step="0.5" min="0" max="20" class="form-control"></div>
  <div class="mb-3"><label>Filière</label>
    <select name="filiere" class="form-select">
      <option>Informatique</option>
      <option>Réseau</option>
      <option>Développement Digital</option>
    </select></div>
  <button type="submit" class="btn btn-success">Ajouter</button>
  <a href="index.php" class="btn btn-secondary">Annuler</a>
</form>
```

> 💡 **Points clés :** `json_encode()` avec `JSON_PRETTY_PRINT` + `JSON_UNESCAPED_UNICODE` · `array_column()` pour extraire les IDs · validation côté serveur obligatoire.

---

### Étape 3 — Modifier un étudiant (Update)

**Fichier : `modifier.php`**  
**Objectif :** récupérer l'étudiant par son ID (GET), pré-remplir le formulaire, puis sauvegarder les modifications.

```php
<?php
$fichier   = __DIR__ . "/etudiants.json";
$id        = (int)($_GET["id"] ?? 0);
$etudiants = json_decode(file_get_contents($fichier), true) ?? [];

// Trouver l'étudiant par son ID
$index = null;
foreach ($etudiants as $i => $e) {
    if ($e["id"] === $id) { $index = $i; break; }
}

if ($index === null) {
    error_log("Étudiant ID=$id non trouvé");
    header("Location: index.php");
    exit;
}

if ($_SERVER["REQUEST_METHOD"] === "POST") {
    $etudiants[$index]["nom"]     = trim($_POST["nom"]);
    $etudiants[$index]["prenom"]  = trim($_POST["prenom"]);
    $etudiants[$index]["note"]    = (float)$_POST["note"];
    $etudiants[$index]["filiere"] = trim($_POST["filiere"]);
    file_put_contents($fichier,
        json_encode($etudiants, JSON_PRETTY_PRINT | JSON_UNESCAPED_UNICODE));
    error_log("Étudiant ID=$id mis à jour");
    header("Location: index.php");
    exit;
}

$e = $etudiants[$index]; // étudiant à modifier
?>
<form method="post" action="modifier.php?id=<?= $id ?>">
  <input name="nom"    class="form-control" value="<?= htmlspecialchars($e['nom']) ?>">
  <input name="prenom" class="form-control" value="<?= htmlspecialchars($e['prenom']) ?>">
  <input name="note"   class="form-control" type="number" step="0.5"
         value="<?= $e['note'] ?>">
  <button class="btn btn-warning mt-2">Enregistrer</button>
</form>
```

---

### Étape 4 — Supprimer un étudiant (Delete)

**Fichier : `supprimer.php`**  
**Objectif :** filtrer le tableau pour exclure l'étudiant ciblé, puis réécrire le fichier.

```php
<?php
$fichier   = __DIR__ . "/etudiants.json";
$id        = (int)($_GET["id"] ?? 0);
$etudiants = json_decode(file_get_contents($fichier), true) ?? [];

// PHP 7.4 : arrow function + array_filter
$nouveaux = array_values(
    array_filter($etudiants, fn($e) => $e["id"] !== $id)
);

file_put_contents($fichier,
    json_encode($nouveaux, JSON_PRETTY_PRINT | JSON_UNESCAPED_UNICODE));

error_log("Étudiant ID=$id supprimé");
header("Location: index.php");
exit;
```

> 💡 **Points clés :** `array_filter()` + `fn()=>` (PHP 7.4 arrow function) · `array_values()` pour ré-indexer · `header()` + `exit()` pour la redirection.

---

### Étape 5 — Rechercher un étudiant (Search)

**Fichier : `rechercher.php`**  
**Objectif :** filtrer la liste par nom ou filière via un formulaire GET.

```php
<?php
$fichier    = __DIR__ . "/etudiants.json";
$etudiants  = json_decode(file_get_contents($fichier), true) ?? [];
$recherche  = trim($_GET["q"] ?? "");
$filiere    = trim($_GET["filiere"] ?? "");

// Filtrage combiné
$resultats = array_filter($etudiants, function($e) use ($recherche, $filiere) {
    $matchNom     = empty($recherche) ||
        mb_stripos($e["nom"],    $recherche) !== false ||
        mb_stripos($e["prenom"], $recherche) !== false;
    $matchFiliere = empty($filiere) || $e["filiere"] === $filiere;
    return $matchNom && $matchFiliere;
});

// Tri par note décroissante
usort($resultats, fn($a, $b) => $b["note"] <=> $a["note"]);
?>
<form method="get" action="rechercher.php" class="row g-2 mb-3">
  <div class="col"><input name="q" class="form-control"
    placeholder="Nom ou prénom..." value="<?= htmlspecialchars($recherche) ?>"></div>
  <div class="col"><select name="filiere" class="form-select">
    <option value="">Toutes les filières</option>
    <option value="Informatique" <?= $filiere==="Informatique"?"selected":"" ?>>Informatique</option>
    <option value="Réseau"       <?= $filiere==="Réseau"?"selected":"" ?>>Réseau</option>
  </select></div>
  <div class="col-auto"><button class="btn btn-primary">Rechercher</button></div>
</form>
<!-- Affichage des $resultats avec foreach comme dans index.php -->
<p><?= count($resultats) ?> résultat(s) trouvé(s)</p>
```

> 💡 **Points clés :** `mb_stripos()` pour la recherche insensible à la casse et compatible UTF-8 · `use ($var)` pour capturer des variables dans une closure · opérateur spaceship `<=>` pour le tri.

---

### Récapitulatif Exercice 1

| Opération | Fichier           | Fonctions PHP clés                                      |
|-----------|-------------------|---------------------------------------------------------|
| Read      | index.php         | `file_get_contents` · `json_decode` · `foreach` · `match` |
| Create    | ajouter.php       | `json_encode` · `file_put_contents` · `array_column` · `max` |
| Update    | modifier.php      | `json_decode` · modification index · `json_encode`      |
| Delete    | supprimer.php     | `array_filter` · `fn()=>` · `array_values`              |
| Search    | rechercher.php    | `array_filter` · `mb_stripos` · `usort` · `<=>`         |

---

## Exercice 2 — Tutoriel : Gestion d'étudiants avec POO et JSON

> **Format tutoriel · Durée estimée : 2h · Stockage : JSON**

### Contexte

Même application que l'Exercice 1, mais avec une architecture orientée objet. On crée une classe **Etudiant** (modèle) et une classe **EtudiantRepository** (accès aux données). Cette séparation des responsabilités correspond au pattern **Repository**.

### Structure du projet

```
crud_poo/
├── etudiants.json
├── Etudiant.php            ← classe modèle (propriétés + getters/setters)
├── EtudiantRepository.php  ← classe accès données (CRUD)
├── index.php               ← liste
├── ajouter.php             ← formulaire + traitement
├── modifier.php            ← formulaire pré-rempli + traitement
└── supprimer.php           ← suppression
```

---

### Étape 1 — La classe Etudiant (Modèle)

**Fichier : `Etudiant.php`**

```php
<?php
class Etudiant {
    private int    $id;
    private string $nom;
    private string $prenom;
    private float  $note;
    private string $filiere;

    public function __construct(int $id, string $nom, string $prenom,
                                float $note, string $filiere) {
        $this->id      = $id;
        $this->nom     = $nom;
        $this->prenom  = $prenom;
        $this->setNote($note); // validation dans le setter
        $this->filiere = $filiere;
    }

    // Getters
    public function getId():      int    { return $this->id; }
    public function getNom():     string { return $this->nom; }
    public function getPrenom():  string { return $this->prenom; }
    public function getNote():    float  { return $this->note; }
    public function getFiliere(): string { return $this->filiere; }

    // Setter avec validation
    public function setNote(float $note): void {
        if ($note < 0 || $note > 20)
            throw new InvalidArgumentException("Note hors limites : $note");
        $this->note = $note;
    }
    public function setNom(string $nom):       void { $this->nom     = $nom; }
    public function setPrenom(string $prenom): void { $this->prenom  = $prenom; }
    public function setFiliere(string $f):     void { $this->filiere = $f; }

    // Mention (PHP 8 match)
    public function getMention(): string {
        return match(true) {
            $this->note >= 16 => "Très bien",
            $this->note >= 14 => "Bien",
            $this->note >= 12 => "Assez bien",
            $this->note >= 10 => "Passable",
            default           => "Insuffisant",
        };
    }

    // Sérialisation vers array (pour json_encode)
    public function toArray(): array {
        return [
            "id"      => $this->id,
            "nom"     => $this->nom,
            "prenom"  => $this->prenom,
            "note"    => $this->note,
            "filiere" => $this->filiere,
        ];
    }

    // Désérialisation depuis array (factory statique)
    public static function fromArray(array $data): self {
        return new self(
            (int)$data["id"],
            $data["nom"],
            $data["prenom"],
            (float)$data["note"],
            $data["filiere"]
        );
    }
}
```

---

### Étape 2 — La classe EtudiantRepository (Accès données)

**Fichier : `EtudiantRepository.php`**  
Cette classe encapsule toutes les opérations sur le fichier JSON.

```php
<?php
require_once "Etudiant.php";

class EtudiantRepository {
    private string $fichier;

    public function __construct(string $fichier) {
        $this->fichier = $fichier;
    }

    // READ — retourne un tableau d'objets Etudiant
    public function findAll(): array {
        if (!file_exists($this->fichier)) return [];
        $data = json_decode(file_get_contents($this->fichier), true) ?? [];
        // PHP 7.4 arrow function : convertit chaque array en objet
        return array_map(fn($d) => Etudiant::fromArray($d), $data);
    }

    // READ — trouver par ID (retourne null si pas trouvé)
    public function findById(int $id): ?Etudiant {
        $tous = $this->findAll();
        foreach ($tous as $e) {
            if ($e->getId() === $id) return $e;
        }
        return null;
    }

    // CREATE
    public function save(Etudiant $etudiant): void {
        $tous   = $this->findAll();
        $tous[] = $etudiant;
        $this->persister($tous);
        error_log("Ajouté : " . $etudiant->getNom());
    }

    // UPDATE
    public function update(Etudiant $etudiant): void {
        $tous = $this->findAll();
        foreach ($tous as $i => $e) {
            if ($e->getId() === $etudiant->getId()) {
                $tous[$i] = $etudiant;
                break;
            }
        }
        $this->persister($tous);
        error_log("Mis à jour : ID=" . $etudiant->getId());
    }

    // DELETE
    public function delete(int $id): void {
        $tous = $this->findAll();
        $nouveaux = array_values(
            array_filter($tous, fn($e) => $e->getId() !== $id)
        );
        $this->persister($nouveaux);
        error_log("Supprimé : ID=$id");
    }

    // Générer un nouvel ID unique
    public function nextId(): int {
        $tous = $this->findAll();
        if (empty($tous)) return 1;
        $ids = array_map(fn($e) => $e->getId(), $tous);
        return max($ids) + 1;
    }

    // Méthode privée : sauvegarder dans le fichier
    private function persister(array $etudiants): void {
        $data = array_map(fn($e) => $e->toArray(), $etudiants);
        file_put_contents($this->fichier,
            json_encode($data, JSON_PRETTY_PRINT | JSON_UNESCAPED_UNICODE));
    }

    // SEARCH
    public function search(string $q, string $filiere = ""): array {
        $tous = $this->findAll();
        return array_values(array_filter($tous, function($e) use ($q, $filiere) {
            $matchNom     = empty($q) ||
                mb_stripos($e->getNom(),    $q) !== false ||
                mb_stripos($e->getPrenom(), $q) !== false;
            $matchFiliere = empty($filiere) || $e->getFiliere() === $filiere;
            return $matchNom && $matchFiliere;
        }));
    }
}
```

---

### Étape 3 — Utilisation dans index.php

Avec le Repository, les fichiers de vue deviennent très simples :

```php
<?php
require_once "Etudiant.php";
require_once "EtudiantRepository.php";

$fichier   = __DIR__ . "/etudiants.json";
$repo      = new EtudiantRepository($fichier);
$etudiants = $repo->findAll();
?>
<table class="table table-bordered">
  <tbody>
    <?php foreach ($etudiants as $e): ?>
    <tr class="<?= $e->getNote() < 10 ? 'table-danger' : '' ?>">
      <td><?= $e->getId() ?></td>
      <td><?= htmlspecialchars($e->getNom()) ?></td>
      <td><?= $e->getNote() ?>/20 — <?= $e->getMention() ?></td>
      <td>
        <a href="modifier.php?id=<?= $e->getId() ?>" class="btn btn-warning btn-sm">Modifier</a>
        <a href="supprimer.php?id=<?= $e->getId() ?>" class="btn btn-danger btn-sm">Supprimer</a>
      </td>
    </tr>
    <?php endforeach; ?>
  </tbody>
</table>
```

---

### Étape 4 — ajouter.php avec POO

```php
<?php
require_once "Etudiant.php";
require_once "EtudiantRepository.php";

$fichier = __DIR__ . "/etudiants.json";
$repo    = new EtudiantRepository($fichier);
$erreurs = [];

if ($_SERVER["REQUEST_METHOD"] === "POST") {
    try {
        $etudiant = new Etudiant(
            $repo->nextId(),
            trim($_POST["nom"]     ?? ""),
            trim($_POST["prenom"]  ?? ""),
            (float)($_POST["note"] ?? 0),
            trim($_POST["filiere"] ?? "")
        );
        $repo->save($etudiant);
        header("Location: index.php");
        exit;
    } catch (InvalidArgumentException $ex) {
        $erreurs[] = $ex->getMessage(); // "Note hors limites : 25"
    }
}
// ... affichage du formulaire identique à l'Ex1
```

> 💡 **Avantage POO :** la validation est dans le modèle. Si la note est invalide, le constructeur lève une exception — pas besoin de répéter la validation dans chaque fichier.

---

### Tableau comparatif Arrays vs POO

| Critère               | Arrays (Ex1)               | POO (Ex2)                        |
|-----------------------|----------------------------|----------------------------------|
| Accès à une propriété | `$e["nom"]`                | `$e->getNom()`                   |
| Validation            | Dans chaque fichier .php   | Dans le setter / constructeur    |
| Réutilisabilité       | Fonctions isolées          | Méthodes de classe               |
| Lecture JSON          | `json_decode → array`      | `Etudiant::fromArray()`          |
| Écriture JSON         | `json_encode($array)`      | `$e->toArray()` puis `json_encode` |
| Complexité            | Simple, directe            | Plus structurée, maintenable     |

---

## Exercice 3 — Bibliothèque de livres

> **Durée estimée : 2h30 · Stockage : XML (SimpleXML + DOMDocument)**

### Contexte

Vous gérez le catalogue d'une bibliothèque scolaire. Les données sont stockées dans un fichier **livres.xml**. Implémentez un CRUD complet en utilisant SimpleXML pour la lecture et DOMDocument pour l'écriture.

### Structure d'un enregistrement

```xml
<!-- livres.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<livres>
  <livre id="1">
    <titre>Le Petit Prince</titre>
    <auteur>Antoine de Saint-Exupéry</auteur>
    <annee>1943</annee>
    <genre>Roman</genre>
    <disponible>true</disponible>
  </livre>
</livres>
```

### Partie A — Approche procédurale (Arrays)

> 📌 Référence : reprendre la structure de l'Exercice 1 (fonctions + arrays). Stockage : XML.

**Question 1 — Lire et afficher** _(4 pts)_
- Lire `livres.xml` avec `simplexml_load_file()`
- Afficher la liste dans un tableau Bootstrap (titre, auteur, année, genre)
- Afficher un badge vert "Disponible" ou rouge "Emprunté" selon la valeur de `<disponible>`
- Trier par année de publication avec `usort()` et l'opérateur `<=>`

**Question 2 — Ajouter un livre** _(4 pts)_
- Créer un formulaire POST avec les champs : titre, auteur, année, genre, disponible (checkbox)
- Lire le XML existant avec `DOMDocument`, ajouter un nouveau nœud `<livre>` avec les sous-éléments
- Générer l'ID en trouvant le max des attributs `id` existants
- Sauvegarder avec `$dom->save("livres.xml")` et rediriger vers `index.php`

**Question 3 — Modifier un livre** _(4 pts)_
- Récupérer l'ID via `$_GET["id"]` et trouver le nœud correspondant en XML
- Pré-remplir un formulaire HTML avec les valeurs actuelles du livre
- Après POST, modifier les valeurs des nœuds XML avec `DOMDocument`
- Utiliser `error_log()` pour noter la modification

**Question 4 — Supprimer un livre** _(3 pts)_
- Récupérer l'ID via `$_GET["id"]`
- Charger le XML, trouver le nœud avec cet ID et le supprimer avec `removeChild()`
- Réécrire le fichier XML et rediriger

**Question 5 — Rechercher** _(5 pts)_
- Formulaire GET avec un champ texte (titre ou auteur) et un filtre genre (select)
- Parcourir les nœuds XML et filtrer avec `mb_stripos()`
- Afficher le nombre de résultats trouvés
- Afficher un message "Aucun résultat" si le tableau est vide
- Utiliser `__DIR__ . "/livres.xml"` pour le chemin du fichier

### Partie B — Approche orientée objet (POO)

> 📌 Référence : reprendre la structure de l'Exercice 2 (classe modèle + Repository). Stockage : XML.

**Question 1 — Classe Livre** _(4 pts)_
- Créer `Livre.php` avec les propriétés privées : id, titre, auteur, annee, genre, disponible
- Ajouter un constructeur, les getters et setters avec validation (`annee > 0`, `annee <= 2026`)
- Ajouter la méthode `toXml(DOMDocument $dom): DOMElement` qui génère le nœud XML
- Ajouter la méthode statique `fromXml(SimpleXMLElement $node): self`

**Question 2 — Classe LivreRepository** _(4 pts)_
- Créer `LivreRepository.php` avec le chemin du fichier dans le constructeur
- Implémenter : `findAll(): array`, `findById(int $id): ?Livre`
- Implémenter : `save(Livre $l): void`, `update(Livre $l): void`, `delete(int $id): void`
- Implémenter : `search(string $q, string $genre): array`

**Question 3 — Interface et refactoring** _(4 pts)_
- Créer une interface `RepositoryInterface` avec les méthodes findAll, findById, save, update, delete
- Faire implémenter cette interface par `LivreRepository`
- Modifier `index.php` pour utiliser le Repository (comparer la simplicité vs Partie A)
- Tester que l'interface force à implémenter toutes les méthodes

### Questions bonus
- ★ Pagination : afficher 5 livres par page avec `$_GET["page"]`
- ★ Export JSON : ajouter un bouton qui génère `livres.json` depuis le XML via un script PHP
- ★ Statistiques : afficher le nombre de livres disponibles vs empruntés avec `array_count_values()`

---

## Exercice 4 — Catalogue de produits

> **Durée estimée : 2h · Stockage : JSON**

### Contexte

Vous gérez le catalogue d'une petite boutique en ligne. Les données sont stockées dans **produits.json**. Chaque produit a un prix, une catégorie et un stock. L'application affiche des statistiques calculées à la volée.

### Structure d'un enregistrement

```json
// produits.json
[
  { "id": 1, "nom": "Souris USB",     "prix": 89.90,  "categorie": "Informatique", "stock": 15,  "actif": true },
  { "id": 2, "nom": "Clavier AZERTY", "prix": 149.00, "categorie": "Informatique", "stock": 0,   "actif": true },
  { "id": 3, "nom": "Cahier A4",      "prix": 12.50,  "categorie": "Papeterie",    "stock": 200, "actif": false }
]
```

### Partie A — Approche procédurale (Arrays)

**Question 1 — Afficher le catalogue** _(4 pts)_
- Lire `produits.json` et afficher dans un tableau Bootstrap avec colonnes : Nom, Prix, Catégorie, Stock, Statut
- Badge vert "En stock" (stock > 0) / rouge "Rupture" (stock == 0) / gris "Inactif" (actif = false) avec `match` (PHP 8)
- Afficher le prix formaté avec `number_format($prix, 2, ".", " ") . " MAD"`
- Bouton de filtre par catégorie via un formulaire GET

**Question 2 — Ajouter un produit** _(3 pts)_
- Formulaire POST : nom, prix (number, min=0), catégorie (select), stock (int), actif (checkbox)
- Valider que le prix est positif et que le stock est un entier >= 0
- Générer l'ID avec `max(array_column())` + 1
- Sauvegarder et rediriger

**Question 3 — Modifier et supprimer** _(3 pts)_
- Modifier : pré-remplir le formulaire, mettre à jour le bon index dans le tableau
- Supprimer : `array_filter()` + `fn()=>` + `array_values()` pour ré-indexer
- Utiliser `error_log()` pour noter chaque opération avec le nom du produit

**Question 4 — Statistiques** _(5 pts)_
- Afficher le nombre total de produits, le nombre actifs et en rupture de stock
- Prix moyen par catégorie : grouper avec `array_reduce()` ou `foreach` + tableau associatif
- Produit le plus cher et le moins cher avec `usort()` + spaceship `<=>`
- Valeur totale du stock : `sum(prix * stock)` pour chaque produit avec `array_reduce()`
- Afficher ces statistiques dans des cartes Bootstrap (cards avec `bg-info`, `bg-success`...)

### Partie B — Approche orientée objet (POO)

**Question 1 — Classes Produit et ProduitRepository** _(4 pts)_
- `Produit.php` : propriétés id, nom, prix, categorie, stock, actif — getters, setters, `toArray()`, `fromArray()`
- Setter `setPrix()` : lever `InvalidArgumentException` si prix < 0
- Méthode `estDisponible(): bool` (stock > 0 && actif)
- `ProduitRepository.php` : `findAll()`, `findById()`, `findByCategorie(string $cat): array`

**Question 2 — CRUD POO** _(3 pts)_
- Implémenter `save()`, `update()`, `delete()` dans `ProduitRepository`
- Méthode `search(string $q): array` filtre par nom avec `mb_stripos()`
- Utiliser `__DIR__ . "/produits.json"` pour le chemin du fichier

**Question 3 — Statistiques POO** _(3 pts)_
- Méthode `getStatistiques(): array` dans `ProduitRepository` retournant total, actifs, enRupture, prixMoyen
- Méthode `getPrixMoyenParCategorie(): array` — tableau associatif `[categorie => moyenne]`
- Afficher les statistiques dans `index.php` en appelant `$repo->getStatistiques()`

### Questions bonus
- ★ Tri multi-colonnes : permettre de trier par prix, nom ou stock via `$_GET["tri"]` et `$_GET["ordre"]`
- ★ Import JSON : formulaire d'upload d'un fichier JSON pour importer des produits en masse avec `move_uploaded_file()`

---

## Exercice 5 — Répertoire de contacts

> **Durée estimée : 2h · Stockage : XML**

### Contexte

Vous créez un répertoire de contacts personnels stocké dans **contacts.xml**. Chaque contact a un nom, un téléphone, un email et un groupe (Famille, Ami, Travail).

### Structure d'un enregistrement

```xml
<!-- contacts.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<repertoire>
  <contact id="1">
    <nom>Alami Mohamed</nom>
    <telephone>0661234567</telephone>
    <email>m.alami@email.com</email>
    <groupe>Travail</groupe>
  </contact>
</repertoire>
```

### Partie A — Approche procédurale (Arrays)

**Question 1 — Afficher les contacts** _(3 pts)_
- Lire `contacts.xml` avec `simplexml_load_file()`
- Afficher par groupe (Famille, Ami, Travail) : grouper avec `foreach` dans un tableau `$groupes[groupe][] = $contact`
- Afficher chaque groupe dans un accordéon Bootstrap séparé
- Afficher le nombre de contacts dans chaque groupe avec un badge Bootstrap

**Question 2 — Ajouter un contact** _(3 pts)_
- Formulaire POST avec validation email : `filter_var($email, FILTER_VALIDATE_EMAIL)`
- Validation téléphone : `preg_match("/^0[0-9]{9}$/", $tel)` pour format marocain
- Ajouter le nœud XML avec `DOMDocument` et sauvegarder

**Question 3 — Modifier et supprimer** _(2 pts)_
- Modifier : charger le XML, trouver le nœud par attribut id, modifier les valeurs
- Supprimer : `removeChild()` sur le nœud correspondant

**Question 4 — Recherche et export** _(4 pts)_
- Recherche par nom ou email avec `mb_stripos()`
- Filtre par groupe via un select (formulaire GET)
- Exporter les contacts en CSV : `header("Content-Type: text/csv")` + `fputcsv()`
- Afficher un message de confirmation après chaque opération avec `$_SESSION["flash"]`

### Partie B — Approche orientée objet (POO)

**Question 1 — Classe Contact** _(3 pts)_
- Propriétés privées : id, nom, telephone, email, groupe
- Setter `setEmail()` avec validation `filter_var` — lève `InvalidArgumentException` si invalide
- Setter `setTelephone()` avec validation `preg_match`
- Méthodes `toXml(DOMDocument): DOMElement` et `static fromXml(SimpleXMLElement): self`

**Question 2 — Classe ContactRepository** _(3 pts)_
- `findAll(): array`, `findById(int): ?Contact`, `findByGroupe(string): array`
- `save()`, `update()`, `delete()` avec `error_log()`
- `search(string $q): array` — filtre nom ou email
- `exportCsv(): string` — retourne le contenu CSV de tous les contacts

### Questions bonus
- ★ Validation côté PHP : vérifier que l'email n'existe pas déjà avant d'ajouter
- ★ Afficher les initiales du contact dans un avatar CSS (première lettre du nom dans un cercle coloré)

---

## Exercice 6 — Agenda de tâches (To-Do)

> **Durée estimée : 2h · Stockage : JSON**

### Contexte

Vous créez un gestionnaire de tâches (To-Do list) stocké dans **taches.json**. Chaque tâche a une priorité (Haute, Moyenne, Basse), une échéance et un statut (À faire, En cours, Terminée).

### Structure d'un enregistrement

```json
// taches.json
[
  { "id": 1, "titre": "Préparer le TP PHP", "priorite": "Haute",
    "echeance": "2026-12-15", "statut": "En cours", "cree_le": "2026-12-01" },
  { "id": 2, "titre": "Lire le cours POO",  "priorite": "Moyenne",
    "echeance": "2026-12-10", "statut": "À faire",  "cree_le": "2026-12-01" }
]
```

### Partie A — Approche procédurale (Arrays)

**Question 1 — Afficher les tâches** _(4 pts)_
- Lire `taches.json` et afficher dans 3 colonnes Bootstrap (Kanban simplifié) selon le statut
- Trier les tâches de chaque colonne par priorité : Haute > Moyenne > Basse avec `usort()`
- Badge coloré selon la priorité : rouge=Haute, orange=Moyenne, bleu=Basse avec `match` (PHP 8)
- Afficher un indicateur si la tâche est en retard : comparer `date("Y-m-d")` avec `echeance` via `checkdate()`

**Question 2 — Ajouter une tâche** _(3 pts)_
- Formulaire POST : titre, priorité (select), échéance (date input)
- Enregistrer automatiquement `cree_le` avec `date("Y-m-d")`, `statut = "À faire"`, `id = max+1`
- Valider que l'échéance est dans le futur : `strtotime($echeance) > time()`

**Question 3 — Changer le statut (Update rapide)** _(3 pts)_
- Bouton GET : `changer_statut.php?id=X&statut=Terminée`
- Lire le tableau, trouver l'index par ID, modifier le statut, sauvegarder
- Rediriger vers `index.php` avec un message de succès en session

**Question 4 — Supprimer et statistiques** _(3 pts)_
- Supprimer avec `array_filter()` + `fn()=>`
- Afficher : nombre de tâches par statut, tâches en retard, tâche la plus urgente
- Utiliser `array_count_values(array_column($taches, "statut"))` pour compter par statut

### Partie B — Approche orientée objet (POO)

**Question 1 — Classe Tache** _(3 pts)_
- Propriétés : id, titre, priorite, echeance (string Y-m-d), statut, creeLe
- Setter `setPriorite()` : valider que la valeur est dans `["Haute", "Moyenne", "Basse"]`
- Méthode `estEnRetard(): bool` — compare la date d'échéance avec la date du jour
- Méthode `getPrioriteNumerique(): int` (Haute=3, Moyenne=2, Basse=1) pour faciliter le tri

**Question 2 — Classe TacheRepository** _(4 pts)_
- `findAll()`, `findByStatut(string): array`, `findById(int): ?Tache`
- `save()`, `update()` avec changement de statut, `delete()`
- `getStatistiques(): array` — retourne `[total, parStatut, enRetard, prochaineEcheance]`
- `trierParPriorite(array $taches): array` — utilise `usort()` + `getPrioriteNumerique()`

### Questions bonus
- ★ Afficher un compte à rebours : "Dans X jours" ou "En retard de X jours" avec `DateTime::diff()`
- ★ Archiver les tâches terminées dans `taches_archivees.json` avec `file_put_contents()` en mode append

---

## Exercice 7 — Gestion de notes de cours

> **Durée estimée : 2h30 · Stockage : XML**

### Contexte

Vous créez une application pour organiser des notes de cours par matière, stockées dans **notes.xml**. Chaque note a un titre, un contenu texte, une matière et des mots-clés (tags).

### Structure d'un enregistrement

```xml
<!-- notes.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<notes>
  <note id="1">
    <titre>Introduction à PHP</titre>
    <matiere>PHP</matiere>
    <contenu>PHP est un langage de script côté serveur...</contenu>
    <tags>php,web,scripting</tags>
    <date_creation>2026-12-01</date_creation>
  </note>
</notes>
```

### Partie A — Approche procédurale (Arrays)

**Question 1 — Afficher les notes** _(3 pts)_
- Lire `notes.xml` avec SimpleXML et afficher dans des cartes Bootstrap
- Afficher les tags comme badges Bootstrap (exploser `$tags` avec `explode(",", ...)`)
- Regrouper par matière dans des onglets Bootstrap (tabs) générés dynamiquement

**Question 2 — Ajouter et modifier** _(4 pts)_
- Formulaire POST : titre (text), matière (select), contenu (textarea), tags (text, séparés par virgule)
- Nettoyer les tags : `array_map("trim", explode(",", $tags))` puis `implode(",", $tags_propres)`
- Ajouter avec `DOMDocument` et `CDATASection` pour le contenu (préserve les caractères spéciaux)
- Modifier : trouver par ID et mettre à jour les nœuds

**Question 3 — Recherche full-text** _(4 pts)_
- Rechercher dans le titre, le contenu ET les tags simultanément
- Afficher les occurrences de recherche en gras dans le résultat (`str_replace`)
- Filtre combiné : matière + mot-clé (formulaire GET)
- Trier les résultats par pertinence : nombre d'occurrences dans le titre vs le contenu

**Question 4 — Export** _(2 pts)_
- Exporter toutes les notes en JSON : lire le XML, convertir en array, `json_encode()`
- Télécharger le fichier JSON : `header("Content-Disposition: attachment; filename=notes.json")`

### Partie B — Approche orientée objet (POO)

**Question 1 — Classe Note** _(3 pts)_
- Propriétés : id, titre, matiere, contenu, tags (array), dateCreation
- `setTags(string $tags): void` — parse la chaîne CSV et nettoie avec `array_map`
- `getTags(): array` et `getTagsString(): string` (pour le formulaire)
- Méthodes `toXml(DOMDocument): DOMElement` et `static fromXml(SimpleXMLElement): self`

**Question 2 — Classe NoteRepository** _(4 pts)_
- `findAll()`, `findById()`, `findByMatiere(string): array`
- `search(string $q): array` — cherche dans titre, contenu et tags
- `save()`, `update()`, `delete()` avec `error_log()`
- `exportJson(): string` — convertit tout en JSON et retourne la chaîne

### Questions bonus
- ★ Pagination par matière : 5 notes par page, navigation avec `$_GET["page"]` et `$_GET["matiere"]`
- ★ Nuage de mots : compter la fréquence des tags avec `array_count_values()` et afficher en tailles différentes via style CSS

---

## Aide-mémoire — Fonctions PHP essentielles du TP

| Opération          | Fonction PHP                        | Exemple                                               |
|--------------------|-------------------------------------|-------------------------------------------------------|
| Lire JSON          | `file_get_contents()` + `json_decode()` | `json_decode($json, true)`                        |
| Écrire JSON        | `json_encode()` + `file_put_contents()` | `json_encode($data, JSON_PRETTY_PRINT)`           |
| Lire XML           | `simplexml_load_file()`             | `$xml = simplexml_load_file("f.xml")`                 |
| Écrire XML         | `DOMDocument` + `save()`            | `$dom->save("fichier.xml")`                           |
| Filtrer tableau    | `array_filter()` + `fn()=>`         | `array_filter($t, fn($e) => $e["id"] !== $id)`        |
| Trier              | `usort()` + opérateur `<=>`         | `usort($t, fn($a,$b) => $b["note"] <=> $a["note"])`   |
| Max ID             | `max()` + `array_column()`          | `max(array_column($data, "id"))`                      |
| Recherche texte    | `mb_stripos()`                      | `mb_stripos($e["nom"], $q) !== false`                 |
| Redirection        | `header()` + `exit()`               | `header("Location: index.php"); exit;`                |
| Chemin absolu      | `__DIR__`                           | `__DIR__ . "/etudiants.json"`                         |
| Débogage           | `error_log()`                       | `error_log("Action effectuée : ID=$id")`              |
| PHP 8 match        | `match(true) { ... }`               | `match(true) { $n>=16 => "TB", default => "I" }`      |
| XSS protection     | `htmlspecialchars()`                | `htmlspecialchars($_POST["nom"] ?? "")`               |
