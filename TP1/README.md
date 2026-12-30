# TP M107 Partie 2 Chapitre 1

Abdellatif BAKAR · décembre 2026

## Présentation

Dans ce TP, tu crées 5 petits sites en PHP. Chaque site gère une liste : ajouter, afficher, modifier, supprimer.

| Exercice     | Projet                                  | Ce que tu pratiques                                                            | Durée  |
| ------------ | --------------------------------------- | ------------------------------------------------------------------------------ | ------ |
| 1 (tutoriel) | `souk` : les produits d’une boutique    | variables, tableaux, `if`, `foreach`, GET, POST, redirections, session, cookie | 4 h    |
| 2            | `kitab` : les livres d’une bibliothèque | `match`                                                                        | 1 h 30 |
| 3            | `notes` : les notes du groupe           | `switch`                                                                       | 1 h 30 |
| 4            | `salon` : les rendez-vous d’un salon    | `for`, `while`, `do-while`, `foreach`, `break`, `continue`                     | 2 h 30 |
| 5            | `annuaire` : les stagiaires du groupe   | redirections, session, cookies                                                 | 2 h 30 |

### Ce qu’il te faut

- **XAMPP**. Démarre **Apache** dans le panneau XAMPP.
- **VS Code** pour écrire le code.
- Un navigateur. Tes pages s’ouvrent avec `http://localhost/nom-du-projet/`.

### Où vont les données ?

On n’a pas encore de base de données. Les données vont dans la **session**. La session est une mémoire sur le serveur. Elle dure tant que le navigateur reste ouvert.

Chaque liste est un tableau dans `$_SESSION`. Chaque case du tableau est une ligne de ta liste.

### Les fichiers de chaque projet

| Fichier         | Son rôle                                    |
| --------------- | ------------------------------------------- |
| `entete.php`    | le haut de chaque page, avec Bootstrap      |
| `pied.php`      | le bas de chaque page                       |
| `index.php`     | la liste                                    |
| `ajouter.php`   | le formulaire pour ajouter                  |
| `modifier.php`  | le formulaire pour modifier                 |
| `supprimer.php` | supprime une ligne, puis revient à la liste |

### Les règles du TP

- Écris le code toi-même. Ne copie-colle pas.
- Teste après chaque étape.
- Lis les erreurs de PHP. Elles donnent le fichier et la ligne.
- Reproduis l’affichage montré à la fin de chaque exercice : mêmes colonnes, mêmes couleurs.

## Exercice 1 (tutoriel) : le Souk Rahma

**Exercice** : Crée le site d’une boutique. Il ajoute, affiche, modifie et supprime des produits.

**Tu as** : un produit a un nom, un prix en DH et une quantité.

**Résultat** : la liste des produits en couleurs. Regarde l’affichage à reproduire à la fin de l’exercice.

### Partie 1 : Crée le projet

1. Ouvre le panneau **XAMPP Control Panel**. Clique **Start** sur la ligne **Apache**.
2. Ouvre le dossier `C:\xampp\htdocs`. Crée un dossier `souk` dedans.
3. Ouvre le dossier `souk` dans VS Code : **File > Open Folder**.

Crée `entete.php`. C’est le haut de toutes les pages :

```php
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="utf-8">
    <title>Souk Rahma</title>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css">
</head>
<body class="container py-4">
    <h1 class="mb-4">Souk Rahma</h1>
```

Crée `pied.php`. C’est le bas de toutes les pages :

```php
</body>
</html>
```

La ligne `<link ...>` charge **Bootstrap** (un style tout prêt pour les pages). Les mots comme `btn btn-primary` ou `table-danger` viennent de Bootstrap.

### Partie 2 : Affiche la liste

Crée `index.php` :

```php
<?php
session_start();

// La liste des produits est gardée dans la session.
if (!isset($_SESSION["produits"])) {
    $_SESSION["produits"] = [];
}
$produits = $_SESSION["produits"];

// Le prénom du vendeur est gardé dans un cookie.
$vendeur = $_COOKIE["vendeur"] ?? "";

// Le message envoyé après une action.
$message = $_GET["message"] ?? "";

// La valeur de tout le stock.
$total = 0;
foreach ($produits as $produit) {
    $total = $total + $produit["prix"] * $produit["quantite"];
}

require "entete.php";
?>

<?php if ($vendeur === ""): ?>
    <form action="vendeur.php" method="post" class="mb-3">
        <input name="vendeur" placeholder="Ton prénom">
        <button class="btn btn-secondary btn-sm">Retenir</button>
    </form>
<?php else: ?>
    <p>Bonjour <?= htmlspecialchars($vendeur) ?> ! <a href="vendeur.php?oublier=1">Ce n'est pas moi</a></p>
<?php endif; ?>

<?php if ($message === "ajoute"): ?>
    <div class="alert alert-success">Produit ajouté.</div>
<?php elseif ($message === "modifie"): ?>
    <div class="alert alert-info">Produit modifié.</div>
<?php elseif ($message === "supprime"): ?>
    <div class="alert alert-danger">Produit supprimé.</div>
<?php endif; ?>

<a href="ajouter.php" class="btn btn-primary mb-3">Ajouter un produit</a>

<table class="table table-bordered">
    <thead class="table-dark">
        <tr>
            <th>N°</th>
            <th>Nom</th>
            <th>Prix</th>
            <th>Quantité</th>
            <th>État</th>
            <th>Actions</th>
        </tr>
    </thead>
    <tbody>
        <?php foreach ($produits as $id => $produit): ?>
            <?php if ($produit["quantite"] === 0): ?>
                <tr class="table-danger">
            <?php elseif ($produit["quantite"] < 5): ?>
                <tr class="table-warning">
            <?php else: ?>
                <tr>
            <?php endif; ?>
                <td><?= $id ?></td>
                <td><?= htmlspecialchars($produit["nom"]) ?></td>
                <td><?= $produit["prix"] ?> DH</td>
                <td><?= $produit["quantite"] ?></td>
                <td>
                    <?php if ($produit["quantite"] === 0): ?>
                        <span class="badge bg-danger">Épuisé</span>
                    <?php elseif ($produit["quantite"] < 5): ?>
                        <span class="badge bg-warning text-dark">Bientôt fini</span>
                    <?php else: ?>
                        <span class="badge bg-success">En stock</span>
                    <?php endif; ?>
                </td>
                <td>
                    <a href="modifier.php?id=<?= $id ?>" class="btn btn-sm btn-outline-primary">Modifier</a>
                    <a href="supprimer.php?id=<?= $id ?>" class="btn btn-sm btn-outline-danger">Supprimer</a>
                </td>
            </tr>
        <?php endforeach; ?>
    </tbody>
</table>

<p>Nombre de produits : <?= count($produits) ?></p>
<p>Valeur du stock : <strong><?= $total ?> DH</strong></p>

<?php require "pied.php"; ?>
```

Ce que tu dois comprendre :

- `session_start()` ouvre la session. Il vient en premier, dans chaque page.
- `$_SESSION["produits"]` est un tableau. Chaque case est un produit.
- Un produit est un tableau avec des clés : `"nom"`, `"prix"`, `"quantite"`.
- `??` donne une valeur si la case n’existe pas : `$_GET["message"] ?? ""`.
- `if (...):` et `endif;` : c’est la forme du `if` pour mélanger PHP et HTML.
- `foreach ($produits as $id => $produit)` lit chaque produit avec son numéro.
- `htmlspecialchars` affiche un texte sans le lire comme du HTML.

**Vérifie** : ouvre `http://localhost/souk/`. Tu vois le titre, le bouton bleu et un tableau vide.

### Partie 3 : Ajoute un produit (POST)

Crée `ajouter.php` :

```php
<?php
session_start();

// Les cases du formulaire sont vides au début.
$nom = "";
$prix = "";
$quantite = "";
$erreur = "";

// Le formulaire a été envoyé ?
if ($_SERVER["REQUEST_METHOD"] === "POST") {
    $nom = trim($_POST["nom"]);
    $prix = $_POST["prix"];
    $quantite = $_POST["quantite"];

    if ($nom === "") {
        $erreur = "Écris le nom du produit.";
    } elseif (!is_numeric($prix) || $prix <= 0) {
        $erreur = "Le prix doit être un nombre plus grand que 0.";
    } elseif (!is_numeric($quantite) || $quantite < 0) {
        $erreur = "La quantité doit être 0 ou plus.";
    } else {
        // Tout est bon : on ajoute le produit à la fin du tableau.
        $_SESSION["produits"][] = [
            "nom"      => $nom,
            "prix"     => (float) $prix,
            "quantite" => (int) $quantite,
        ];
        header("Location: index.php?message=ajoute");
        exit();
    }
}

require "entete.php";
?>

<h2>Ajouter un produit</h2>

<?php if ($erreur !== ""): ?>
    <div class="alert alert-danger"><?= $erreur ?></div>
<?php endif; ?>

<form method="post" class="col-md-4">
    <input name="nom" value="<?= htmlspecialchars($nom) ?>" placeholder="Nom" class="form-control mb-2">
    <input name="prix" value="<?= $prix ?>" placeholder="Prix en DH" class="form-control mb-2">
    <input name="quantite" value="<?= $quantite ?>" placeholder="Quantité" class="form-control mb-3">
    <button class="btn btn-primary">Ajouter</button>
    <a href="index.php" class="btn btn-link">Retour</a>
</form>

<?php require "pied.php"; ?>
```

Ce que tu dois comprendre :

- `method="post"` envoie les champs dans `$_POST`. Le `name` de chaque champ est sa clé.
- La page sert deux fois : d’abord pour afficher le formulaire, ensuite pour le traiter.
- `if / elseif / else` teste les erreurs une par une.
- `$_SESSION["produits"][] = [...]` ajoute une case à la fin du tableau.
- `(int)` et `(float)` changent le texte du formulaire en nombre.
- `header("Location: ...")` envoie vers une autre page. `exit()` arrête le script juste après.

**Vérifie** :

1. Clique **Ajouter** sans rien écrire. Tu lis « Écris le nom du produit. »
2. Ajoute `Thé vert`, `25`, `12`. Tu reviens à la liste avec le message vert.
3. Ajoute `Huile d'argan`, `80`, `0`. La ligne est rouge.
4. Ajoute `Safran`, `45.5`, `3`. La ligne est jaune.

Le premier produit porte le numéro `0`. Un tableau commence toujours à 0.

**Panne 1 : la session oubliée.**

1. Mets `//` devant `session_start();` dans `ajouter.php`.
2. Ajoute un produit.
3. Regarde la liste : le produit n’est pas là.
4. Enlève le `//`. Sans `session_start()`, la page n’écrit pas dans la session.

**Panne 2 : `=` au lieu de `===`.**

1. Dans `index.php`, écris `if ($produit["quantite"] = 0):` (un seul `=`).
2. Recharge la liste. Toutes les quantités affichent 0 et les lignes sont jaunes.
3. Remets `===`. Un seul `=` donne une valeur. `===` compare.

### Partie 4 : Modifie un produit (GET + POST)

Crée `modifier.php` :

```php
<?php
session_start();

// Le numéro du produit arrive dans l'URL : modifier.php?id=2
$id = $_GET["id"] ?? -1;

// Le produit n'existe pas ? Retour à la liste.
if (!isset($_SESSION["produits"][$id])) {
    header("Location: index.php");
    exit();
}

// Au début, le formulaire montre les valeurs actuelles.
$nom = $_SESSION["produits"][$id]["nom"];
$prix = $_SESSION["produits"][$id]["prix"];
$quantite = $_SESSION["produits"][$id]["quantite"];
$erreur = "";

if ($_SERVER["REQUEST_METHOD"] === "POST") {
    $nom = trim($_POST["nom"]);
    $prix = $_POST["prix"];
    $quantite = $_POST["quantite"];

    if ($nom === "") {
        $erreur = "Écris le nom du produit.";
    } elseif (!is_numeric($prix) || $prix <= 0) {
        $erreur = "Le prix doit être un nombre plus grand que 0.";
    } elseif (!is_numeric($quantite) || $quantite < 0) {
        $erreur = "La quantité doit être 0 ou plus.";
    } else {
        // On remplace l'ancien produit par le nouveau.
        $_SESSION["produits"][$id] = [
            "nom"      => $nom,
            "prix"     => (float) $prix,
            "quantite" => (int) $quantite,
        ];
        header("Location: index.php?message=modifie");
        exit();
    }
}

require "entete.php";
?>

<h2>Modifier le produit n° <?= $id ?></h2>

<?php if ($erreur !== ""): ?>
    <div class="alert alert-danger"><?= $erreur ?></div>
<?php endif; ?>

<form method="post" class="col-md-4">
    <input name="nom" value="<?= htmlspecialchars($nom) ?>" class="form-control mb-2">
    <input name="prix" value="<?= $prix ?>" class="form-control mb-2">
    <input name="quantite" value="<?= $quantite ?>" class="form-control mb-3">
    <button class="btn btn-primary">Enregistrer</button>
    <a href="index.php" class="btn btn-link">Retour</a>
</form>

<?php require "pied.php"; ?>
```

Ce que tu dois comprendre :

- Le lien **Modifier** met le numéro dans l’URL : `modifier.php?id=2`. On le lit avec `$_GET["id"]`.
- Le formulaire envoie en POST, mais l’URL garde `?id=2`. La page a donc les deux.
- `isset` vérifie que le produit existe avant de l’utiliser.

**Vérifie** :

1. Clique **Modifier** sur le safran. Change la quantité en `10`. La ligne devient blanche.
2. Ouvre `http://localhost/souk/modifier.php?id=99`. Tu reviens à la liste.

### Partie 5 : Supprime un produit (GET)

Crée `supprimer.php` :

```php
<?php
session_start();

// Le numéro du produit arrive dans l'URL : supprimer.php?id=2
$id = $_GET["id"] ?? -1;

if (isset($_SESSION["produits"][$id])) {
    unset($_SESSION["produits"][$id]);
}

header("Location: index.php?message=supprime");
exit();
```

Cette page n’affiche rien. Elle supprime, puis renvoie vers la liste. `unset` enlève une case du tableau.

**Vérifie** : supprime l’huile. Elle disparaît et tu lis le message rouge. Les autres numéros ne changent pas.

### Partie 6 : Retiens le prénom (cookie)

Un **cookie** est une petite donnée gardée par le navigateur. La session est sur le serveur. Le cookie est chez le visiteur.

Crée `vendeur.php` :

```php
<?php
// Retenir le prénom : un cookie gardé 30 jours.
if ($_SERVER["REQUEST_METHOD"] === "POST") {
    setcookie("vendeur", trim($_POST["vendeur"]), time() + 30 * 24 * 3600);
}

// Oublier le prénom : un cookie avec une date passée.
if (isset($_GET["oublier"])) {
    setcookie("vendeur", "", time() - 3600);
}

header("Location: index.php");
exit();
```

Ce que tu dois comprendre :

- `time()` donne l’heure actuelle en secondes. `30 * 24 * 3600` font 30 jours.
- Pour effacer un cookie, on lui donne une date passée.
- Le cookie arrive dans `$_COOKIE` à la page suivante. C’est pour ça qu’on redirige.

**Vérifie** :

1. Écris `Youssef` et clique **Retenir**. Tu lis « Bonjour Youssef ! ».
2. Ferme complètement le navigateur, puis rouvre la page.
3. Les produits ont disparu : la session est finie.
4. « Bonjour Youssef ! » est toujours là : le cookie est resté.

### Bonus : Ajoute l’inscription et la connexion

**Exercice** : Seul un vendeur connecté peut ajouter, modifier ou supprimer.

Les comptes vont aussi dans la session, dans `$_SESSION["comptes"]`. Le login est la clé. Le mot de passe est la valeur.

Un mot de passe ne se garde jamais en clair. `password_hash` le change en code secret. `password_verify` compare un mot de passe avec ce code.

Crée `inscription.php` :

```php
<?php
session_start();

// Les comptes sont gardés dans la session : login => mot de passe codé.
if (!isset($_SESSION["comptes"])) {
    $_SESSION["comptes"] = [];
}

$login = "";
$erreur = "";

if ($_SERVER["REQUEST_METHOD"] === "POST") {
    $login = trim($_POST["login"]);
    $mdp = $_POST["mdp"];
    $mdp2 = $_POST["mdp2"];

    if (strlen($login) < 3) {
        $erreur = "Le login doit avoir 3 lettres ou plus.";
    } elseif (isset($_SESSION["comptes"][$login])) {
        $erreur = "Ce login existe déjà.";
    } elseif (strlen($mdp) < 6) {
        $erreur = "Le mot de passe doit avoir 6 caractères ou plus.";
    } elseif ($mdp !== $mdp2) {
        $erreur = "Les deux mots de passe sont différents.";
    } else {
        // On garde le mot de passe codé, jamais en clair.
        $_SESSION["comptes"][$login] = password_hash($mdp, PASSWORD_DEFAULT);
        header("Location: connexion.php?message=inscrit");
        exit();
    }
}

require "entete.php";
?>

<h2>Inscription</h2>

<?php if ($erreur !== ""): ?>
    <div class="alert alert-danger"><?= $erreur ?></div>
<?php endif; ?>

<form method="post" class="col-md-4">
    <input name="login" value="<?= htmlspecialchars($login) ?>" placeholder="Login" class="form-control mb-2">
    <input name="mdp" type="password" placeholder="Mot de passe" class="form-control mb-2">
    <input name="mdp2" type="password" placeholder="Répète le mot de passe" class="form-control mb-3">
    <button class="btn btn-success">Créer mon compte</button>
    <a href="connexion.php" class="btn btn-link">J'ai déjà un compte</a>
</form>

<?php require "pied.php"; ?>
```

Crée `connexion.php` :

```php
<?php
session_start();

$comptes = $_SESSION["comptes"] ?? [];
$message = $_GET["message"] ?? "";
$erreur = "";

if ($_SERVER["REQUEST_METHOD"] === "POST") {
    $login = trim($_POST["login"]);
    $mdp = $_POST["mdp"];

    if (isset($comptes[$login]) && password_verify($mdp, $comptes[$login])) {
        // Connecté : on retient le login dans la session.
        $_SESSION["utilisateur"] = $login;
        header("Location: index.php");
        exit();
    } else {
        $erreur = "Login ou mot de passe incorrect.";
    }
}

require "entete.php";
?>

<h2>Connexion</h2>

<?php if ($message === "inscrit"): ?>
    <div class="alert alert-success">Compte créé. Connecte-toi.</div>
<?php endif; ?>

<?php if ($erreur !== ""): ?>
    <div class="alert alert-danger"><?= $erreur ?></div>
<?php endif; ?>

<form method="post" class="col-md-4">
    <input name="login" placeholder="Login" class="form-control mb-2">
    <input name="mdp" type="password" placeholder="Mot de passe" class="form-control mb-3">
    <button class="btn btn-primary">Se connecter</button>
    <a href="inscription.php" class="btn btn-link">Créer un compte</a>
</form>

<?php require "pied.php"; ?>
```

Crée `deconnexion.php` :

```php
<?php
session_start();

// On oublie seulement l'utilisateur. Les produits restent.
unset($_SESSION["utilisateur"]);

header("Location: connexion.php");
exit();
```

Puis fais ces 2 changements :

1. Dans `ajouter.php`, `modifier.php` et `supprimer.php`, ajoute ce bloc juste sous `session_start();` :

```php
// Bonus : seul un vendeur connecté peut entrer ici.
if (!isset($_SESSION["utilisateur"])) {
    header("Location: connexion.php");
    exit();
}
```

2. Dans `entete.php`, ajoute ce bloc sous la ligne `<h1>` :

```php
    <?php if (isset($_SESSION["utilisateur"])): ?>
        <p class="text-end">Connecté : <?= htmlspecialchars($_SESSION["utilisateur"]) ?> ·
            <a href="deconnexion.php">Déconnexion</a></p>
    <?php else: ?>
        <p class="text-end"><a href="connexion.php">Connexion</a> · <a href="inscription.php">Inscription</a></p>
    <?php endif; ?>
```

**Vérifie** :

1. Sans être connecté, clique **Ajouter un produit**. Tu arrives sur la connexion.
2. Crée le compte `salma` avec le mot de passe `secret12`.
3. Connecte-toi avec un faux mot de passe. Tu lis « Login ou mot de passe incorrect. »
4. Connecte-toi avec `secret12`. Tu peux ajouter un produit.

### Affichage à reproduire

Ligne rouge (`table-danger`) : quantité 0. Ligne jaune (`table-warning`) : moins de 5. Ligne blanche : 5 ou plus.

![Souk Rahma : liste des produits](img/souk.png)

## Exercice 2 : la bibliothèque Kitab (match)

Tu refais un CRUD pour des livres. Ici, tu choisis avec `match`. `match` compare une valeur et donne un résultat.

Un livre a un titre, un auteur, un genre et un nombre de pages. Les livres vont dans `$_SESSION["livres"]`.

### Question 1 : Crée le projet

**Exercice** : Prépare le projet `kitab` comme le souk.

**Tu as** : le titre de la page « Bibliothèque Kitab ».

**Étapes** :

1. Crée le dossier `C:\xampp\htdocs\kitab`.
2. Écris `entete.php` et `pied.php`.
3. Écris `index.php` avec un tableau vide : Titre, Auteur, Genre, Pages, Actions.

**Résultat** : `http://localhost/kitab/` affiche le titre et le tableau vide.

### Question 2 : Ajoute un livre

**Exercice** : Le formulaire ajoute un livre. Le genre est choisi dans une liste.

**Tu as** : `$genres = ["roman", "science", "histoire", "enfant"];`

**Étapes** :

1. Écris `ajouter.php`. Remplis le `<select name="genre">` avec `foreach ($genres as $g)`.
2. Contrôle le genre avec ce `match` :

```php
$genre_ok = match ($genre) {
    "roman", "science", "histoire", "enfant" => true,
    default => false,
};
```

3. Si `$genre_ok` vaut `false`, écris l’erreur « Choisis un genre. »
4. Sans erreur, ajoute le livre et redirige vers `index.php?message=ajoute`.

**Résultat** : sans genre, tu lis « Choisis un genre. » Avec un genre, le livre apparaît dans la liste.

### Question 3 : Colore le genre

**Exercice** : Chaque genre a un badge de couleur.

**Tu as** : roman → `primary`, science → `success`, histoire → `warning`, enfant → `info`.

**Étapes** :

1. Dans le `foreach` de `index.php`, écris `$couleur = match ($livre["genre"]) { ... };`.
2. Affiche le genre dans `<span class="badge bg-<?= $couleur ?>">`.

**Résultat** : un roman a un badge bleu. Un livre d’histoire a un badge jaune.

### Question 4 : Donne la taille du livre

**Exercice** : Écris « court », « moyen » ou « long » à côté des pages.

**Tu as** : moins de 100 pages → court. Moins de 300 → moyen. Sinon → long.

**Étapes** :

1. Écris `$taille = match (true) { ... };`. Chaque ligne est une condition.
2. Mets `$livre["pages"] < 100 => "court",` en premier.
3. Mets `default => "long",` en dernier.
4. Affiche `250 (moyen)` dans la colonne Pages.

**Résultat** : `Le Pain nu`, 250 pages, affiche `250 (moyen)`.

### Question 5 : Affiche le message

**Exercice** : Après chaque action, affiche le bon message avec la bonne couleur.

**Tu as** : ajoute → « Livre ajouté. » en vert (`success`). modifie → « Livre modifié. » en bleu clair (`info`). supprime → « Livre supprimé. » en rouge (`danger`).

**Étapes** :

1. Lis `$message = $_GET["message"] ?? "";`.
2. Écris un `match` pour `$texte` et un `match` pour `$couleur_message`.
3. Affiche l’alerte seulement si `$texte` n’est pas vide.

**Résultat** : après un ajout, une alerte verte « Livre ajouté. »

**Panne** : enlève la ligne `default` du `match ($message)`. Ouvre `index.php`, sans `?message`. PHP s’arrête : `UnhandledMatchError`. Un `match` doit toujours trouver un cas. Remets `default`.

### Question 6 : Modifie et supprime

**Exercice** : Termine le CRUD.

**Tu as** : `modifier.php` et `supprimer.php` du souk.

**Étapes** :

1. Écris `modifier.php`. Lis le numéro avec `$_GET["id"]`.
2. Le genre actuel doit être choisi dans la liste. Écris dans l’option : `<?= $g === $genre ? "selected" : "" ?>`.
3. Écris `supprimer.php`.

**Résultat** : tu changes le genre d’un livre. La couleur du badge change.

`? :` est un `if` très court : `condition ? valeur si vrai : valeur si faux`.

### Affichage à reproduire

En-tête noir (`table-dark`). Lignes une sur deux grisées (`table-striped`). Un badge de couleur par genre.

![Bibliothèque Kitab : liste des livres](img/kitab.png)

## Exercice 3 : les notes du groupe (switch)

Tu refais un CRUD pour les notes des stagiaires. Ici, tu choisis avec `switch`. Chaque `case` se termine par `break`.

Un stagiaire a un nom, un groupe et une note sur 20. Les stagiaires vont dans `$_SESSION["stagiaires"]`.

### Question 1 : Crée le projet et ajoute un stagiaire

**Exercice** : Prépare le projet `notes` et le formulaire d’ajout.

**Tu as** : `$groupes = ["DEV101", "DEV102", "ID101", "ID102"];`

**Étapes** :

1. Crée le projet `notes` avec `entete.php`, `pied.php` et `index.php`.
2. Écris `ajouter.php` avec le nom, la liste des groupes et la note.
3. Refuse une note plus petite que 0 ou plus grande que 20.
4. Sans erreur, ajoute le stagiaire et redirige vers `index.php?message=ajoute`.

**Résultat** : la note `25` donne « La note doit être entre 0 et 20. » La note `13.5` est acceptée.

### Question 2 : Donne la mention et la couleur

**Exercice** : Chaque ligne affiche une mention et prend une couleur.

**Tu as** :

| Note        | Mention     | Couleur de la ligne       |
| ----------- | ----------- | ------------------------- |
| 16 et plus  | Très bien   | `table-success` (vert)    |
| 12 et plus  | Bien        | `table-info` (bleu clair) |
| 10 et plus  | Passable    | `table-warning` (jaune)   |
| moins de 10 | Insuffisant | `table-danger` (rouge)    |

**Étapes** :

1. Dans le `foreach`, écris `switch (true)`.
2. Écris `case $s["note"] >= 16:` en premier. Donne `$mention` et `$couleur`.
3. Termine chaque `case` par `break;`.
4. Mets `<tr class="<?= $couleur ?>">`.

**Résultat** : 17 donne « Très bien » sur une ligne verte. 7 donne « Insuffisant » sur une ligne rouge.

**Panne** : enlève tous les `break` de ce `switch`. Toutes les lignes deviennent rouges et « Insuffisant ». Sans `break`, PHP continue dans les `case` suivants jusqu’à `default`. Remets les `break`.

### Question 3 : Trouve la filière

**Exercice** : Affiche la filière de chaque stagiaire.

**Tu as** : `DEV101` et `DEV102` → Développement. `ID101` et `ID102` → Infrastructure.

**Étapes** :

1. Écris `switch ($s["groupe"])`.
2. Écris `case "DEV101":` puis `case "DEV102":` l’un sous l’autre.
3. Donne `$filiere = "Développement";` puis `break;`.
4. Fais pareil pour `ID101` et `ID102`.

**Résultat** : la colonne Filière est remplie. Deux `case` collés donnent le même résultat.

### Question 4 : Affiche le message avec switch

**Exercice** : Après chaque action, affiche le bon message.

**Tu as** : ajoute → « Stagiaire ajouté. », modifie → « Note modifiée. », supprime → « Stagiaire supprimé. »

**Étapes** :

1. Écris `switch ($message)` avec 3 `case` et un `default`.
2. Dans `default`, mets `$texte = "";`.
3. Affiche l’alerte bleu clair (`alert-info`) si `$texte` n’est pas vide.

**Résultat** : après un ajout, tu lis « Stagiaire ajouté. »

### Question 5 : Calcule la moyenne du groupe

**Exercice** : Affiche la moyenne sous le tableau.

**Tu as** : `$somme = 0;`

**Étapes** :

1. Ajoute chaque note à `$somme` avec un `foreach`.
2. Divise par `count($stagiaires)`.
3. Arrondis avec `round(..., 2)`.
4. Affiche la moyenne seulement s’il y a des stagiaires.

**Résultat** : avec 17, 13.5, 10 et 7, tu lis « Moyenne du groupe : 11.88 / 20 ».

**Panne** : enlève le `if` autour de la moyenne. Supprime tous les stagiaires. PHP affiche `Division by zero`. On ne divise jamais par 0. Remets le `if`.

### Question 6 : Modifie la note et supprime

**Exercice** : Termine le CRUD.

**Tu as** : `modifier.php` change seulement la note.

**Étapes** :

1. Écris `modifier.php`. Affiche « Note de » et le nom du stagiaire.
2. Garde la nouvelle note dans `$_SESSION["stagiaires"][$id]["note"]`.
3. Écris `supprimer.php`.

**Résultat** : tu changes 7 en 14. La ligne passe du rouge au bleu clair.

### Affichage à reproduire

En-tête noir (`table-dark`). Une couleur de ligne par mention. La moyenne sous le tableau.

![Notes du groupe : liste des stagiaires](img/notes.png)

## Exercice 4 : les rendez-vous du Salon Nadia (boucles)

Le salon prend des rendez-vous. Ici, tu pratiques toutes les boucles : `for`, `while`, `do-while`, `foreach`, avec `break` et `continue`.

Un rendez-vous a un nom, un jour et une heure. Le salon ouvre de 9 h à 17 h, du lundi au samedi. Il ferme à 13 h pour la pause. Les rendez-vous vont dans `$_SESSION["rdv"]`.

### Question 1 : Remplis la liste des heures (for)

**Exercice** : Le formulaire propose les heures de 9 h à 17 h, sans 13 h.

**Tu as** : `$jours = ["Lundi", "Mardi", "Mercredi", "Jeudi", "Vendredi", "Samedi"];`

**Étapes** :

1. Crée le projet `salon`. Écris `ajouter.php` avec le nom et la liste des jours.
2. Pour les heures, écris `for ($h = 9; $h <= 17; $h++)`.
3. Si `$h === 13`, écris `continue;`. La boucle passe à l’heure suivante.
4. Affiche `<option value="<?= $h ?>"><?= $h ?> h</option>`.

**Résultat** : la liste montre 9 h, 10 h, 11 h, 12 h, 14 h, 15 h, 16 h, 17 h.

### Question 2 : Refuse un créneau pris (foreach + break)

**Exercice** : Deux clients ne peuvent pas avoir le même jour et la même heure.

**Tu as** : `$pris = false;`

**Étapes** :

1. Parcours `$_SESSION["rdv"]` avec `foreach`.
2. Si le jour et l’heure sont les mêmes, mets `$pris = true;`.
3. Écris `break;` : inutile de chercher plus loin.
4. Si `$pris` est vrai, écris l’erreur « Ce créneau est déjà pris. »

**Résultat** : un 2e rendez-vous le lundi à 9 h est refusé.

### Question 3 : Donne un code de réservation (do-while)

**Exercice** : Chaque rendez-vous reçoit un code à 4 chiffres, jamais utilisé.

**Tu as** : `rand(1000, 9999)` tire un nombre au hasard.

**Étapes** :

1. Écris `do { ... } while ($existe);`.
2. Dans la boucle, tire un code. Mets `$existe = false;`.
3. Avec un `foreach`, mets `$existe = true;` si un rendez-vous a déjà ce code.
4. Garde le code et redirige vers `index.php?code=...`.

**Résultat** : tu lis « Rendez-vous réservé. Code : 4821 ». `do-while` tire au moins une fois, puis recommence si besoin.

### Question 4 : Dessine le planning (while + foreach)

**Exercice** : Affiche un tableau : une ligne par heure, une colonne par jour.

**Tu as** : une case libre est verte (`table-success`). Une case prise est rouge (`table-danger`) avec le nom du client.

**Étapes** :

1. Fais les lignes avec `$heure = 9; while ($heure <= 17) { ... $heure++; }`.
2. Pour 13 h, écris `$heure++;` puis `continue;`.
3. Dans chaque ligne, fais les cases avec `foreach ($jours as $jour)`.
4. Dans chaque case, cherche le client avec un `foreach` et `break`. Affiche « Libre » ou son nom.

**Résultat** : 8 lignes et 6 jours. Les cases prises sont rouges.

**Panne** : à l’étape 2, enlève `$heure++;` avant `continue;`. Recharge la page. Elle tourne sans fin, puis PHP s’arrête après 30 secondes (`Maximum execution time`). `$heure` reste à 13 pour toujours. Remets `$heure++;`.

### Question 5 : Affiche la liste des rendez-vous

**Exercice** : Sous le planning, affiche tous les rendez-vous.

**Tu as** : les colonnes Code, Client, Jour, Heure, Actions.

**Étapes** :

1. Parcours `$rdv` avec `foreach ($rdv as $id => $r)`.
2. Ajoute un bouton **Déplacer** vers `modifier.php?id=...`.
3. Ajoute un bouton **Annuler** vers `supprimer.php?id=...`.

**Résultat** : chaque rendez-vous a son code et ses deux boutons.

### Question 6 : Déplace et annule

**Exercice** : Change le jour ou l’heure d’un rendez-vous. Annule un rendez-vous.

**Tu as** : la boucle de la question 2.

**Étapes** :

1. Écris `modifier.php`. Affiche les jours et les heures. Le choix actuel est `selected`.
2. Contrôle le créneau avec `foreach ($_SESSION["rdv"] as $autre_id => $r)`.
3. Ignore le rendez-vous lui-même : `$autre_id != $id`.
4. Écris `supprimer.php`.

**Résultat** : tu déplaces Khadija au mardi 10 h. Sa case rouge change de place.

### Affichage à reproduire

Planning avec en-tête noir (`table-dark`) et texte centré (`text-center`). Cases libres vertes, cases prises rouges. Liste avec en-tête gris (`table-secondary`) et lignes serrées (`table-sm`).

![Salon Nadia : planning et liste](img/salon.png)

## Exercice 5 : l’annuaire du groupe (redirections, session, cookies)

L’annuaire garde les stagiaires du groupe. Ici, tu pratiques les redirections, les messages dans la session et deux cookies.

Un stagiaire a un nom, un email et un groupe. Les stagiaires vont dans `$_SESSION["stagiaires"]`.

### Question 1 : Ajoute un stagiaire

**Exercice** : Crée le projet `annuaire` et le formulaire d’ajout.

**Tu as** : `filter_var($email, FILTER_VALIDATE_EMAIL)` donne `false` si l’email est faux.

**Étapes** :

1. Crée le projet `annuaire` avec `entete.php`, `pied.php` et `index.php`.
2. Écris `ajouter.php` avec le nom, l’email et la liste des groupes.
3. Refuse un email faux : « L’email n’est pas valide. »
4. Sans erreur, ajoute le stagiaire et redirige vers `index.php`.

**Résultat** : `aya@ofppt.ma` est accepté. `aya` est refusé.

### Question 2 : Affiche un message une seule fois (session)

**Exercice** : Après un ajout, la liste affiche « Aya Benali a été ajouté. » une seule fois.

**Tu as** : le message va dans `$_SESSION["flash"]` avant la redirection.

**Étapes** :

1. Dans `ajouter.php`, écris `$_SESSION["flash"] = "$nom a été ajouté.";` avant `header`.
2. Dans `index.php`, lis `$flash = $_SESSION["flash"] ?? "";`.
3. Juste après, efface-le : `unset($_SESSION["flash"]);`.
4. Affiche l’alerte bleu clair (`alert-info`) si `$flash` n’est pas vide.

**Résultat** : le message s’affiche. Appuie sur F5 : il a disparu.

Cette fois, l’URL ne porte pas le message. La session le garde d’une page à l’autre.

### Question 3 : Ouvre une fiche ou reviens à la liste (redirection)

**Exercice** : `fiche.php?id=0` montre un stagiaire. Un numéro faux renvoie à la liste.

**Tu as** : le lien **Fiche** de chaque ligne.

**Étapes** :

1. Lis le numéro avec `$_GET["id"] ?? -1`.
2. Si le stagiaire n’existe pas, mets `$_SESSION["flash"] = "Ce stagiaire n'existe pas.";`.
3. Puis redirige vers `index.php` avec `header` et `exit()`.
4. Sinon, affiche une carte Bootstrap avec le groupe, le nom et l’email.

**Résultat** : `fiche.php?id=99` te renvoie à la liste avec « Ce stagiaire n’existe pas. »

### Question 4 : Retiens la dernière fiche vue (cookie)

**Exercice** : La liste rappelle le dernier stagiaire consulté.

**Tu as** : un cookie `dernier` gardé 7 jours.

**Étapes** :

1. Dans `fiche.php`, écris `setcookie("dernier", $id, time() + 7 * 24 * 3600);`.
2. Dans `index.php`, lis `$dernier = $_COOKIE["dernier"] ?? "";`.
3. Si ce stagiaire existe, affiche « Dernière fiche vue : » et son nom en lien.

**Résultat** : après la fiche de Mehdi, la liste affiche « Dernière fiche vue : Mehdi Lahlou ».

### Question 5 : Choisis l’affichage (cookie + ternaire)

**Exercice** : Deux boutons choisissent l’affichage : Tableau ou Cartes. Le choix reste 1 an.

**Tu as** : la page `vue.php?choix=cartes`. Elle n’affiche rien.

**Étapes** :

1. Écris `vue.php` : si `choix` vaut `tableau` ou `cartes`, crée le cookie `vue`. Puis redirige vers `index.php`.
2. Dans `index.php`, lis `$vue = $_COOKIE["vue"] ?? "tableau";`.
3. Colore le bouton choisi : `<?= $vue === "cartes" ? "btn-dark" : "btn-outline-dark" ?>`.
4. Avec `if / elseif / else`, affiche « Aucun stagiaire », les cartes ou le tableau.

**Résultat** : clique **Cartes**. Ferme le navigateur et reviens : les cartes sont toujours là. Les stagiaires, eux, ont disparu.

### Question 6 : Modifie et supprime

**Exercice** : Termine le CRUD. Chaque action finit par une redirection et un message.

**Tu as** : les messages « ... a été modifié. » et « ... a été supprimé. »

**Étapes** :

1. Écris `modifier.php`. Si le numéro est faux, redirige avec le message « Ce stagiaire n’existe pas. »
2. Écris `supprimer.php`. Garde le nom avant `unset`, pour le message.
3. Les deux pages finissent par `header("Location: index.php");` et `exit();`.

**Résultat** : après une suppression, tu lis « Aya Benali a été supprimé. »

**Panne** : dans `supprimer.php`, enlève `exit();` et ajoute `echo "fin";` sous `header`. Rien ne change à l’écran : la redirection part quand même. Mais le code après `header` a tourné. `exit()` l’arrête. Remets `exit();` et enlève le `echo`.

### Affichage à reproduire

Vue Tableau : en-tête bleu clair (`table-primary`), lignes qui changent de couleur sous la souris (`table-hover`). Vue Cartes : 3 cartes par ligne (`col-md-4`), en-tête bleu (`bg-primary text-white`).

Vue Tableau :

![Annuaire : vue Tableau](img/annuaire-tableau.png)

Vue Cartes :

![Annuaire : vue Cartes](img/annuaire-cartes.png)

## Matrice de couverture (enseignant)

Chaque exercice est une variante de CRUD type EFM : un tableau HTML avec les données et les boutons, à reproduire à l’identique.

| Notion                                  | Ex1          | Ex2    | Ex3    | Ex4        | Ex5                |
| --------------------------------------- | ------------ | ------ | ------ | ---------- | ------------------ |
| Variables, `??`, cast `(int)` `(float)` | P2-P4        | Q2     | Q1     | Q1         | Q1                 |
| Tableau simple (`$genres`, `$jours`)    |              | Q2     | Q1     | Q1         | Q1                 |
| Tableau associatif dans `$_SESSION`     | P2-P5        | toutes | toutes | toutes     | toutes             |
| `if` / `elseif` / `else`                | P3, P4       | Q2     | Q1, Q5 | Q2         | Q1, Q5             |
| `if:` … `endif;` dans le HTML           | P2           | Q5     | Q4     |            | Q5                 |
| Ternaire `? :`                          |              | Q6     |        | Q6         | Q5                 |
| `match`                                 |              | Q2-Q5  |        |            |                    |
| `switch`, `break`, `case` groupés       |              |        | Q2-Q4  |            |                    |
| `foreach`                               | P2           | Q2, Q3 | Q2, Q5 | Q2, Q4, Q5 | Q5                 |
| `for` + `continue`                      |              |        |        | Q1         |                    |
| `while` + `continue`                    |              |        |        | Q4         |                    |
| `do-while`                              |              |        |        | Q3         |                    |
| `break` dans une boucle                 |              |        |        | Q2, Q4     |                    |
| GET (`?id=`, `?message=`)               | P4, P5       | Q5, Q6 | Q4, Q6 | Q6         | Q3                 |
| POST (formulaires)                      | P3, P4       | Q2     | Q1     | Q1         | Q1                 |
| `header("Location")` + `exit()`         | P3-P6        | Q2     | Q1     | Q3         | Q3, Q6             |
| Session                                 | P2-P5, bonus | toutes | toutes | toutes     | Q2 (message flash) |
| Cookie (`setcookie`, `$_COOKIE`)        | P6           |        |        |            | Q4, Q5             |
| Inscription et connexion                | bonus        |        |        |            |                    |

**Pannes provoquées** :

- session oubliée, `=` au lieu de `===` (Ex1) ;
- `match` sans `default` (Ex2) ;
- `switch` sans `break`, division par 0 (Ex3) ;
- boucle sans fin (Ex4) ;
- `exit()` oublié (Ex5).

**Hors TP, comme demandé** : fonctions écrites par le stagiaire, variables d’environnement, 12-factor.
