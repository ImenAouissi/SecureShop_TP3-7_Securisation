# TP3 à TP7 : Sécuriser SecureShop (TP intensif, 6 heures)

**Projet fil rouge SecureShop · Module Sécurité informatique et web**

| | |
|---|---|
| **Durée** | 6 heures (pauses comprises) |
| **Niveau** | Débutant : toutes les notions sont expliquées, tout le code à écrire est fourni |
| **Équipe** | Binôme (un seul clavier à la fois, on alterne à chaque partie) |
| **Prérequis** | TP1 terminé : VM Ubuntu 24.04, Docker, Git, SecureShop qui démarre sur `http://localhost:8080` |
| **Dépôt** | `https://github.com/ImenAouissi/secureshop-v0` |

---

## 0. Le principe de ce TP

Dans ce TP, vous allez **attaquer puis corriger** la même application, **cinq fois de suite**.
À chaque partie, on suit toujours les mêmes quatre étapes :

> 1. **Comprendre** : une explication courte, sans jargon.
> 2. **Attaquer** : on provoque la faille dans le laboratoire pour *voir* le problème.
> 3. **Corriger** : on modifie le code.
> 4. **Vérifier** : on rejoue l'attaque, elle doit échouer. Puis on sauvegarde avec Git.

### Le planning

| Partie | Thème | Durée |
|---|---|---|
| 0 | Préparer le poste et découvrir l'OWASP Top 10 | 20 min |
| 1 | Entrées utilisateur et XSS (affichage) | 55 min |
| 2 | Base de données : injection SQL et mots de passe | 80 min |
| 3 | Connexion, sessions et droits d'accès | 55 min |
| 4 | CSRF, clickjacking et en-têtes de sécurité | 55 min |
| 5 | Une petite API sécurisée | 60 min |
| 6 | Bilan, vérification finale et rapport | 35 min |

### Le fil conducteur : l'OWASP Top 10

Toutes les failles de ce TP sont rattachées à l'**OWASP Top 10**, la liste de référence des 10 grandes familles de risques des applications web (présentée en partie 0.6). À chaque partie, une ligne **OWASP** indique les catégories traitées.

### Ce qu'on ne fait pas dans ce TP

L'authentification à deux facteurs (2FA), JWT, OAuth2, le durcissement de l'image Docker et le pipeline CI/CD ne sont pas traités ici : on garde l'essentiel pour des débutants. Ils pourront faire l'objet de TP suivants. Côté OWASP, les catégories **A03** (composants et images vulnérables) et **A08** (intégrité des mises à jour et des pipelines) seront vues avec le cloud et le DevOps.

### Règle d'or

> Les attaques de ce TP se font **uniquement** sur votre SecureShop local, dans votre VM. Ne les essayez **jamais** sur un autre site ou un autre système : c'est interdit et puni par la loi.

---

## Partie 0 : Préparer le poste et découvrir l'OWASP Top 10 (20 min)

### 0.1 Démarrer SecureShop

Ouvrez un terminal dans la VM (`Ctrl + Alt + T`) :

```bash
cd ~/projets/secureshop
docker compose up -d --build
```

Attendez 30 secondes, puis ouvrez `http://localhost:8080` dans Firefox.

### 0.2 Créer une branche de travail

Une **branche** Git est une copie de travail : si vous vous trompez, la version d'origine reste intacte.

```bash
git switch -c securisation
```

### 0.3 Choisir un éditeur

Pour modifier un fichier, utilisez au choix :

- **Éditeur graphique** (plus simple) : `gnome-text-editor app/login.php &`
- **nano** dans le terminal : `nano app/login.php` (`Ctrl + O` puis `Entrée` pour enregistrer, `Ctrl + X` pour quitter).

> **Bon à savoir.** Le dossier `app/` est partagé avec le conteneur : **dès que vous enregistrez un fichier PHP, la modification est active**, il n'y a rien à redémarrer (sauf pour la configuration Nginx, partie 4 et 5).

### 0.4 Deux réflexes à garder pendant tout le TP

**Vérifier qu'un fichier PHP ne contient pas d'erreur de syntaxe :**

```bash
docker compose exec php php -l /var/www/html/login.php
```

Le résultat attendu est `No syntax errors detected`.

**Si une page devient blanche ou affiche une erreur**, regardez les journaux :

```bash
docker compose logs --tail 20 php
```

> **Option de secours.** Si vous êtes complètement bloqués, `git restore .` annule toutes les modifications non enregistrées avec `git commit` depuis le dernier commit.

### 0.5 Repères : les fichiers de l'application

| Fichier | Rôle |
|---|---|
| `app/inc/lib.php` | Connexion à la base et fonctions utilisées partout |
| `app/inc/header.php` | En-tête commun de toutes les pages |
| `app/index.php`, `search.php`, `product.php` | Catalogue, recherche, fiche produit et avis |
| `app/login.php`, `register.php`, `logout.php` | Connexion, inscription, déconnexion |
| `app/admin/*.php` | Espace d'administration |
| `nginx/default.conf` | Configuration du serveur web |

**Comptes de test :** `admin@secureshop.local` / `admin123` et `client@secureshop.local` / `client123`.

### 0.6 Découvrir l'OWASP Top 10 (5 min)

L'**OWASP** (*Open Worldwide Application Security Project*) est une organisation à but non lucratif qui publie des guides de sécurité gratuits. Son document le plus connu est l'**OWASP Top 10** : la liste des **10 familles de risques les plus répandues** dans les applications web, remise à jour tous les quelques années (version actuelle : **2025**). C'est la référence utilisée par les développeurs, les auditeurs et les entreprises du monde entier.

> **Pourquoi c'est utile ?** Plutôt que de retenir des dizaines de failles isolées, on les range dans 10 familles. Quand on audite un site, on parcourt cette liste comme une check-list.

| Code | Catégorie (nom officiel) | En français simple | Dans SecureShop | Partie |
|---|---|---|---|---|
| **A01** | Broken Access Control | Un utilisateur fait ce qu'il n'a pas le droit de faire (le CSRF s'y rattache) | `/admin/users.php` ouvert à un client, suppression par un simple lien, API sans contrôle | 3, 4, 5 |
| **A02** | Security Misconfiguration | Mauvais réglages | Compte `root`, erreurs affichées, en-têtes de sécurité absents | 1, 2, 4 |
| **A03** | Software Supply Chain Failures | Composants, dépendances ou images vulnérables | Images Docker non mises à jour | *Hors TP* (cloud et DevOps) |
| **A04** | Cryptographic Failures | Données sensibles mal protégées | Mots de passe en clair, trafic en HTTP | 2 |
| **A05** | Injection | Du code malveillant est exécuté à la place de simples données | Injection SQL, XSS | 1, 2 |
| **A06** | Insecure Design | La sécurité n'a pas été pensée dès la conception | Aucune limite de tentatives ni de débit | 3, 5 |
| **A07** | Authentication Failures | Connexion et sessions mal protégées | Brute force, cookie de session lisible | 3 |
| **A08** | Software or Data Integrity Failures | Mises à jour ou données non vérifiées | Pipeline et mises à jour | *Hors TP* (DevOps) |
| **A09** | Security Logging & Alerting Failures | Les attaques ne laissent aucune trace ni alerte | Aucune journalisation de sécurité | Effleuré (journaux d'erreurs, partie 1) |
| **A10** | Mishandling of Exceptional Conditions | Erreurs et cas anormaux mal gérés | Erreur SQL affichée en détail | 1 |

**À faire :** gardez ce tableau sous les yeux. À chaque partie, repérez le code OWASP correspondant, vous le noterez dans votre rapport final.

*Source : [OWASP Top 10:2025](https://top10.owasp.org/2025/).*

---

## Partie 1 : Entrées utilisateur et XSS (55 min)

### 1.1 Comprendre

> **OWASP : A05 Injection** (le XSS est une injection de code dans la page), **A10 Mishandling of Exceptional Conditions** et **A02 Security Misconfiguration** (messages d'erreur détaillés).

Un site web **affiche** souvent ce qu'un utilisateur a écrit : un terme de recherche, un avis, un e-mail. Si le site affiche ce texte **tel quel**, un visiteur peut y glisser du **code JavaScript** qui s'exécutera dans le navigateur des autres visiteurs. C'est une faille **XSS** (*Cross-Site Scripting*).

| Type | Fonctionnement | Exemple dans SecureShop |
|---|---|---|
| **XSS réfléchi** | Le code est dans l'adresse de la page, il s'exécute à l'ouverture du lien | La page de recherche |
| **XSS stocké** | Le code est enregistré dans la base, il s'exécute chez *tous* ceux qui voient la page | Les avis produits |

> **Règle à retenir : ne jamais faire confiance à ce qu'envoie l'utilisateur. On le vérifie à l'entrée, et on l'échappe à l'affichage.**
> *Échapper* veut dire transformer les caractères spéciaux (`<` devient `&lt;`) pour que le navigateur les affiche comme du texte au lieu de les exécuter.

### 1.2 Attaquer

**a) XSS réfléchi.** Dans la barre de recherche de SecureShop, tapez :

```
<script>alert("XSS")</script>
```

Une fenêtre « XSS » s'affiche : votre code JavaScript a été exécuté par le site.

**b) XSS stocké.** Connectez-vous comme **client**, ouvrez un produit, et publiez cet avis :

```
<script>alert("XSS stocké")</script>
```

Rechargez la page : la fenêtre s'affiche. Elle s'affichera aussi pour **chaque personne** qui ouvrira ce produit, et pour l'administrateur sur son tableau de bord.

**c) Messages d'erreur trop bavards.** Ouvrez cette adresse :

```
http://localhost:8080/product.php?id=abc
```

Le site affiche une erreur détaillée avec la requête SQL et des chemins de fichiers. Pour un attaquant, ce sont des informations précieuses.

### 1.3 Corriger

**Étape 1 : modifier `app/inc/lib.php`.**

Ajoutez **tout en haut** du fichier, juste après `<?php`, ces lignes qui cachent les erreurs aux visiteurs (elles restent dans les journaux) :

```php
// Les erreurs ne sont jamais affichées au visiteur
ini_set('display_errors', '0');
ini_set('log_errors', '1');
error_reporting(E_ALL);
```

Ajoutez cette fonction `e()` (e comme *échapper*) :

```php
function e($v) {
    return htmlspecialchars((string)$v, ENT_QUOTES, 'UTF-8');
}
```

Remplacez la fonction `card()` par cette version :

```php
function card($p) {
    $s = $p['stock'] > 0
        ? '<span class="badge ok">En stock</span>'
        : '<span class="badge no">Rupture</span>';
    return '<a class="card" href="/product.php?id=' . (int)$p['id'] . '">'
         . '<div class="tile">' . e($p['icon']) . '</div>'
         . '<div class="body"><span class="cat">' . e($p['category']) . '</span>'
         . '<h3>' . e($p['name']) . '</h3>'
         . '<div class="row"><strong>' . money($p['price']) . '</strong>' . $s . '</div>'
         . '</div></a>';
}
```

**Étape 2 : échapper tous les affichages d'un coup.**

Dans toutes les pages, les affichages ressemblent à `<?php echo $variable; ?>`. Au lieu de les modifier un par un, une commande remplace tous les `echo $xxx;` par `echo e($xxx);` :

```bash
cd ~/projets/secureshop/app
sed -i -E 's/echo (\$[^;]+);/echo e(\1);/g' *.php admin/*.php inc/*.php
cd ..
```

> **Attention : lancez cette commande une seule fois.** Une deuxième exécution échapperait deux fois et casserait les accents. Si cela arrive : `git restore app/`, puis reprenez l'étape 1.

**Étape 3 : vérifier le résultat.**

```bash
git diff --stat
grep -rn 'echo \$' app/
```

La première commande liste les fichiers modifiés, la seconde ne doit **rien** afficher.

### 1.4 Vérifier

1. Refaites la recherche `<script>alert("XSS")</script>` : le texte s'affiche tel quel, **sans fenêtre**.
2. Rechargez la page du produit contenant l'avis piégé : le script est maintenant **affiché comme du texte**, il ne s'exécute plus.
3. Rechargez `product.php?id=abc` : plus de détails techniques affichés (la page est vide ou en erreur simple).

### 1.5 Sauvegarder avec Git

```bash
git add -A
git commit -m "fix(XSS): échappement des sorties, erreurs masquées"
```

### 1.6 Pour comprendre

| Question | Réponse attendue |
|---|---|
| Pourquoi l'avis piégé est-il encore dans la base ? | On a corrigé l'**affichage**, pas les données déjà stockées. Elles sont inoffensives car échappées. |
| Pourquoi échapper à l'affichage plutôt qu'à l'enregistrement ? | Parce que la bonne protection dépend du contexte (page HTML, JSON, e-mail...). On échappe au dernier moment. |

---

## Partie 2 : Base de données, injection SQL et mots de passe (80 min)

### 2.1 Comprendre

> **OWASP : A05 Injection** (injection SQL), **A04 Cryptographic Failures** (mots de passe en clair), **A02 Security Misconfiguration** (compte `root`).

**L'injection SQL.** Le site construit ses requêtes en **collant** le texte de l'utilisateur dans une phrase SQL. Par exemple pour la connexion :

```php
"SELECT * FROM users WHERE email='$email' AND password='$pass'"
```

Si l'utilisateur écrit un morceau de SQL dans le champ e-mail, la base l'exécute **comme si c'était une partie de la requête**.

**La solution : les requêtes préparées.** On envoie à la base d'abord la requête avec des trous (`?`), puis les valeurs séparément. La base sait alors que les valeurs sont des **données**, jamais des commandes.

**Les mots de passe.** Aujourd'hui, ils sont stockés **en clair** : si quelqu'un lit la base, il possède tous les comptes. On les remplace par une **empreinte** (*hash*) : un résultat calculé à partir du mot de passe, impossible à « décoder ». PHP propose `password_hash()` (algorithme bcrypt) et `password_verify()`.

**Les droits en base.** L'application se connecte avec le compte `root` : elle peut tout faire, même supprimer la base. On crée un compte limité aux besoins réels (principe du **moindre privilège**).

### 2.2 Attaquer

**a) Se connecter sans connaître le mot de passe.** Sur la page de connexion, tapez :

- E-mail : `admin@secureshop.local'#`
- Mot de passe : `nimportequoi`

Vous êtes connecté en administrateur ! Le `'` ferme le texte de l'e-mail et `#` transforme tout le reste de la requête (la vérification du mot de passe) en commentaire. Déconnectez-vous ensuite.

**b) Détourner la recherche.** Dans la barre de recherche, tapez `zzz' OR 1=1 #`. Alors que `zzz` n'existe pas, **tous** les produits s'affichent : la condition `OR 1=1` est toujours vraie.

**c) Constater les mots de passe en clair :**

```bash
docker compose exec db mysql -uroot -proot secureshop -e "SELECT id, email, password, role FROM users;"
```

Un avertissement sur le mot de passe en ligne de commande peut apparaître : ignorez-le. Vous lisez tous les mots de passe.

### 2.3 Corriger : requêtes préparées

Dans chaque fichier ci-dessous, remplacez le bloc indiqué.

**`app/search.php`** : remplacez tout le bloc PHP du haut (de `<?php` jusqu'à `include 'inc/header.php';` inclus) par :

```php
<?php
require 'inc/lib.php';
$q = trim($_GET['q'] ?? '');
$like = '%' . $q . '%';
$stmt = $conn->prepare("SELECT * FROM products WHERE name LIKE ? OR category LIKE ?");
$stmt->bind_param("ss", $like, $like);
$stmt->execute();
$res = $stmt->get_result();
$title = 'Recherche';
include 'inc/header.php';
```

Le `?` est un « trou », `"ss"` indique que les deux valeurs sont des chaînes de texte (*strings*).

**`app/product.php`** : remplacez les 15 premières lignes (jusqu'à l'accolade `}` qui suit `$msg = 'Merci, votre avis est publié.';`) par :

```php
<?php
require 'inc/lib.php';
session_start();
$id = (int)($_GET['id'] ?? 1);          // (int) : on force un nombre entier
$stmt = $conn->prepare("SELECT * FROM products WHERE id = ?");
$stmt->bind_param("i", $id);            // "i" = integer (nombre entier)
$stmt->execute();
$p = $stmt->get_result()->fetch_assoc();
$msg = '';

if ($p && $_SERVER['REQUEST_METHOD'] === 'POST' && isset($_SESSION['email'])) {
    $who = $_SESSION['email'];
    $rating = max(1, min(5, (int)($_POST['rating'] ?? 5)));   // note entre 1 et 5
    $comment = mb_substr(trim($_POST['comment'] ?? ''), 0, 500); // 500 caractères maximum
    $stmt = $conn->prepare("INSERT INTO reviews (product_id, user_email, rating, comment) VALUES (?, ?, ?, ?)");
    $stmt->bind_param("isis", $id, $who, $rating, $comment);
    $stmt->execute();
    $msg = 'Merci, votre avis est publié.';
}
```

Le reste du fichier ne change pas : plus bas, la requête des avis contient `$id`, qui est désormais un entier garanti, donc elle est sûre.

**`app/register.php`** : remplacez tout ce qui précède la ligne `<div class="panel auth">` par :

```php
<?php
require 'inc/lib.php';
session_start();
$err = '';
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $email = trim($_POST['email'] ?? '');
    $pass  = $_POST['password'] ?? '';
    if (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
        $err = 'Adresse e-mail invalide.';
    } elseif (strlen($pass) < 8) {
        $err = 'Le mot de passe doit contenir au moins 8 caractères.';
    } else {
        $hash = password_hash($pass, PASSWORD_DEFAULT);   // empreinte bcrypt
        $stmt = $conn->prepare("INSERT INTO users (email, password, role) VALUES (?, ?, 'client')");
        $stmt->bind_param("ss", $email, $hash);
        $stmt->execute();
        header('Location: /login.php?registered=1');
        exit;
    }
}
$title = 'Créer un compte';
include 'inc/header.php';
?>
```

Puis, dans la partie HTML du même fichier, juste **sous** la ligne `<p class="muted">Rejoignez SecureShop en quelques secondes.</p>`, ajoutez :

```php
  <?php if ($err) { echo '<div class="alert err">' . e($err) . '</div>'; } ?>
```

**`app/login.php`** : dans le bloc PHP du haut, remplacez les lignes qui vont de `$email = ...` jusqu'à `$err = 'E-mail ou mot de passe incorrect.';` (et l'accolade qui suit) pour obtenir ceci :

```php
<?php
require 'inc/lib.php';
session_start();
$err = '';
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $email = trim($_POST['email'] ?? '');
    $pass  = $_POST['password'] ?? '';
    $stmt = $conn->prepare("SELECT * FROM users WHERE email = ?");
    $stmt->bind_param("s", $email);
    $stmt->execute();
    $u = $stmt->get_result()->fetch_assoc();
    if ($u && password_verify($pass, $u['password'])) {
        $_SESSION['email'] = $u['email'];
        $_SESSION['role']  = $u['role'];
        header('Location: /index.php');
        exit;
    }
    $err = 'E-mail ou mot de passe incorrect.';
}
$title = 'Connexion';
include 'inc/header.php';
?>
```

> **Les pages d'administration** (`admin/products.php`) seront réécrites en partie 4. On y corrigera tout d'un coup.

### 2.4 Corriger : hacher les mots de passe existants

Pour l'instant, la base contient encore des mots de passe en clair, donc **la connexion ne marche plus** (c'est normal : `password_verify` attend une empreinte). On les convertit avec un petit script **à usage unique**.

Créez le fichier `app/migrate_passwords.php` :

```php
<?php
require __DIR__ . '/inc/lib.php';
$res = $conn->query("SELECT id, password FROM users");
while ($u = $res->fetch_assoc()) {
    if (password_get_info($u['password'])['algo'] === null) {   // pas encore haché
        $hash = password_hash($u['password'], PASSWORD_DEFAULT);
        $s = $conn->prepare("UPDATE users SET password = ? WHERE id = ?");
        $s->bind_param("si", $hash, $u['id']);
        $s->execute();
        echo "Compte " . $u['id'] . " converti\n";
    }
}
```

Exécutez-le **une fois**, puis **supprimez-le** (un script de migration oublié sur un serveur est un danger) :

```bash
docker compose exec php php /var/www/html/migrate_passwords.php
rm app/migrate_passwords.php
```

Vérifiez : relancez la commande `SELECT` de l'étape 2.2.c. Les mots de passe commencent maintenant par `$2y$` et sont illisibles.

> **Si un jour vous faites `docker compose down -v`**, la base repart avec les mots de passe en clair de `db/init.sql` : il faudra relancer la migration (recréez le script).

### 2.5 Corriger : un compte de base à droits limités

Créez un compte qui peut lire et modifier les **données**, mais ne peut ni supprimer une table, ni changer la structure :

```bash
docker compose exec db mysql -uroot -proot -e "CREATE USER 'shop_app'@'%' IDENTIFIED BY 'Sh0pApp-2026'; GRANT SELECT, INSERT, UPDATE, DELETE ON secureshop.* TO 'shop_app'@'%'; FLUSH PRIVILEGES;"
```

Dans `app/inc/lib.php`, remplacez la ligne de connexion :

```php
$conn = new mysqli("db", "shop_app", "Sh0pApp-2026", "secureshop");
```

> **Note.** Le mot de passe est écrit dans le code : ce n'est pas une bonne pratique pour une vraie application. On apprendra à gérer les secrets proprement dans un TP ultérieur.

### 2.6 Vérifier

| Test | Résultat attendu |
|---|---|
| Connexion avec `admin@secureshop.local'#` | Échec : « E-mail ou mot de passe incorrect » |
| Recherche `zzz' OR 1=1 #` | Aucun résultat (le texte est cherché tel quel) |
| Connexion `admin@secureshop.local` / `admin123` | Réussie |
| Créer le compte `test@secureshop.local` (mot de passe `test12345`) | Réussi. Dans la base, son mot de passe est une empreinte `$2y$...` |
| Mot de passe de 4 caractères à l'inscription | Refusé |
| Tentative de suppression avec le compte limité | Refusée (voir ci-dessous) |

```bash
docker compose exec db mysql -ushop_app -pSh0pApp-2026 -e "DROP TABLE secureshop.users;"
```

Le message attendu contient `DROP command denied`.

### 2.7 Sauvegarder avec Git

```bash
git add -A
git commit -m "fix(SQL): requêtes préparées, mots de passe hachés, compte de base limité"
```

---

## Partie 3 : Connexion, sessions et droits d'accès (55 min)

### 3.1 Comprendre

> **OWASP : A07 Authentication Failures** (brute force, session), **A01 Broken Access Control** (pages d'administration), **A06 Insecure Design** (aucune limite de tentatives).

- **Session** : quand vous vous connectez, le serveur vous donne un **cookie** (un petit fichier stocké dans le navigateur) contenant un identifiant de session. À chaque page, le navigateur le renvoie, et le serveur vous reconnaît. **Voler ce cookie, c'est voler la connexion** (*session hijacking*).
- **Brute force** : un programme essaie des milliers de mots de passe à la suite. Défense : limiter les tentatives.
- **Contrôle d'accès** : être connecté ne veut pas dire avoir le droit de tout faire. Chaque page sensible doit vérifier le **rôle**. Masquer un lien dans le menu ne protège rien : il faut vérifier **côté serveur**.

| Défense | Rôle |
|---|---|
| Cookie `HttpOnly` | Le JavaScript ne peut plus lire le cookie : un XSS ne peut pas le voler |
| `session_regenerate_id` | Nouvel identifiant de session à la connexion (évite qu'on impose un identifiant à la victime) |
| Verrouillage de compte | Bloque le brute force |
| Vérification du rôle | Empêche un client d'accéder à l'administration |

### 3.2 Attaquer

**a) Cookie lisible par JavaScript.** Connectez-vous, appuyez sur `F12`, onglet **Console**, et tapez `document.cookie`. Vous voyez votre identifiant de session `PHPSESSID` : n'importe quel script injecté pourrait le lire.

**b) Brute force sans limite.** Ce script essaie 8 mots de passe à la suite sur le compte de test créé en partie 2 :

```bash
for i in 1 2 3 4 5 6 7 8; do
  curl -s -o /dev/null -w "essai $i : code %{http_code}\n" \
    -d "email=test@secureshop.local&password=faux$i" http://localhost:8080/login.php
done
```

Rien ne vous arrête. Imaginez 10 000 essais...

**c) Droits d'accès cassés.** Connectez-vous comme **client** (`client@secureshop.local` / `client123`). Le menu « Administration » est caché, mais ouvrez directement :

```
http://localhost:8080/admin/users.php
```

Un simple client voit la liste de tous les utilisateurs, avec leurs mots de passe. C'est une faille de **contrôle d'accès**.

### 3.3 Corriger

**Étape 1 : `app/inc/lib.php`.** Ajoutez **avant** la ligne de connexion `$conn = ...` :

```php
// Cookie de session protégé
ini_set('session.use_strict_mode', '1');
session_set_cookie_params([
    'lifetime' => 0,
    'path'     => '/',
    'httponly' => true,    // illisible par JavaScript
]);
```

> Le drapeau `Secure` (cookie envoyé uniquement en HTTPS) sera ajouté le jour où le site passera en HTTPS.

Ajoutez à la fin du fichier cette fonction qui bloque l'accès aux non-administrateurs :

```php
function require_admin() {
    if (session_status() === PHP_SESSION_NONE) { session_start(); }
    if (($_SESSION['role'] ?? '') !== 'admin') {
        http_response_code(403);
        exit('Accès refusé');
    }
}
```

**Étape 2 : verrouillage de compte.** Ajoutez deux colonnes à la table des utilisateurs (compteur d'échecs et date de fin de verrouillage), avec le compte `root` :

```bash
docker compose exec db mysql -uroot -proot secureshop -e "ALTER TABLE users ADD failed_attempts INT NOT NULL DEFAULT 0, ADD locked_until DATETIME NULL;"
```

**Étape 3 : `app/login.php`.** Remplacez tout le bloc PHP du haut (de `<?php` jusqu'au premier `?>`) par la version finale :

```php
<?php
require 'inc/lib.php';
session_start();
$err = '';
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $email = trim($_POST['email'] ?? '');
    $pass  = $_POST['password'] ?? '';

    $stmt = $conn->prepare("SELECT * FROM users WHERE email = ?");
    $stmt->bind_param("s", $email);
    $stmt->execute();
    $u = $stmt->get_result()->fetch_assoc();

    if ($u && $u['locked_until'] && strtotime($u['locked_until']) > time()) {
        // Compte verrouillé
        $err = 'Trop de tentatives : compte verrouillé pendant 5 minutes.';

    } elseif ($u && password_verify($pass, $u['password'])) {
        // Succès : on remet le compteur à zéro
        $stmt = $conn->prepare("UPDATE users SET failed_attempts = 0, locked_until = NULL WHERE id = ?");
        $stmt->bind_param("i", $u['id']);
        $stmt->execute();
        session_regenerate_id(true);          // nouvel identifiant de session
        $_SESSION['email'] = $u['email'];
        $_SESSION['role']  = $u['role'];
        header('Location: /index.php');
        exit;

    } else {
        // Échec : on compte, et on verrouille à 5 échecs
        if ($u) {
            $n = $u['failed_attempts'] + 1;
            $lock = $n >= 5 ? date('Y-m-d H:i:s', time() + 300) : null;
            $stmt = $conn->prepare("UPDATE users SET failed_attempts = ?, locked_until = ? WHERE id = ?");
            $stmt->bind_param("isi", $n, $lock, $u['id']);
            $stmt->execute();
        }
        $err = 'E-mail ou mot de passe incorrect.';
    }
}
$title = 'Connexion';
include 'inc/header.php';
?>
```

> Remarquez que le message d'erreur est **le même** que l'e-mail existe ou non : on ne révèle pas aux attaquants quels comptes existent.

**Étape 4 : protéger les pages d'administration.**

- `app/admin/index.php` : remplacez les **lignes 3 et 4** (`session_start();` et la ligne `if (... !== 'admin') ...`) par une seule ligne : `require_admin();`
- `app/admin/users.php` : remplacez les **lignes 3 et 4** (`session_start();` et la ligne `if (!isset($_SESSION['email'])) ...`) par : `require_admin();`
- `app/admin/users.php` : supprimez aussi la colonne des mots de passe. Enlevez `<th>Mot de passe</th>` dans l'en-tête du tableau, et la ligne `<td><code>...password...</code></td>` dans la boucle.
- `app/admin/products.php` sera traité en partie 4.

**Étape 5 : une déconnexion complète.** Remplacez le contenu de `app/logout.php` par :

```php
<?php
session_start();
$_SESSION = [];
session_destroy();
header('Location: /index.php');
exit;
```

### 3.4 Vérifier

| Test | Résultat attendu |
|---|---|
| Console `document.cookie` après une **nouvelle** connexion | `PHPSESSID` n'apparaît plus |
| Le script de brute force (remplacez `faux$i` si besoin) | Dès le 5e essai, le message « compte verrouillé » apparaît dans la page |
| Client connecté, ouvrir `/admin/users.php` | « Accès refusé » (403) |
| Administrateur, ouvrir `/admin/users.php` | La liste s'affiche, **sans** mots de passe |
| Connexion normale `admin` / `admin123` | Fonctionne |

Pour voir le verrouillage dans le script, affichez le texte de la page :

```bash
for i in 1 2 3 4 5 6 7; do
  curl -s -d "email=test@secureshop.local&password=faux$i" http://localhost:8080/login.php \
    | grep -o -E "incorrect|verrouillé"
done
```

Vous devez lire `incorrect` cinq fois, puis `verrouillé`.

> **Déverrouiller le compte de test** (sinon il reste bloqué 5 minutes) :
> `docker compose exec db mysql -uroot -proot secureshop -e "UPDATE users SET failed_attempts=0, locked_until=NULL;"`

### 3.5 Sauvegarder avec Git

```bash
git add -A
git commit -m "fix(auth): cookie HttpOnly, verrouillage de compte, contrôle des rôles"
```

---

## Partie 4 : CSRF, clickjacking et en-têtes de sécurité (55 min)

### 4.1 Comprendre

> **OWASP : A01 Broken Access Control** (le CSRF fait agir un utilisateur à son insu) et **A02 Security Misconfiguration** (en-têtes de sécurité absents, clickjacking).

**CSRF** (*Cross-Site Request Forgery*) : vous êtes connecté à SecureShop en tant qu'administrateur. Vous visitez une autre page (piégée) qui déclenche **à votre insu** une action sur SecureShop, avec **votre** connexion. Le navigateur envoie automatiquement votre cookie, donc SecureShop croit que c'est vous.

> *Défense principale :* un **jeton CSRF**, un code secret aléatoire placé dans nos formulaires. Une page piégée ne peut pas le deviner, donc ses requêtes sont refusées. Une action qui **modifie** des données ne doit jamais se faire par un simple lien (`GET`) : on utilise un formulaire (`POST`) avec jeton.

**Clickjacking** : une page piégée affiche **SecureShop dans un cadre invisible** (`iframe`) et vous fait cliquer sur un bouton sans que vous le sachiez.

**CSP** (*Content Security Policy*) : un en-tête HTTP qui dit au navigateur d'où le site a le droit de charger ou d'exécuter du contenu. C'est une deuxième barrière contre le XSS et le clickjacking.

### 4.2 Attaquer

**a) CSRF.** Connectez-vous comme **administrateur** dans Firefox, et laissez cet onglet ouvert. Créez le fichier `~/csrf-demo.html` :

```html
<h1>Vous avez gagné un cadeau !</h1>
<a href="http://localhost:8080/admin/products.php?delete=8">Cliquez ici pour le recevoir</a>
```

Ouvrez-le dans un nouvel onglet (`firefox ~/csrf-demo.html &`), puis cliquez sur le lien. Retournez voir le catalogue SecureShop : le produit n° 8 (**Microphone USB**) a **disparu**, supprimé sans que vous ayez rien confirmé.

Recréez-le avant de continuer, via **Administration > Produits** : nom `Microphone USB`, catégorie `Audio`, prix `64`, stock `8`.

**b) Clickjacking.** Créez `~/clickjacking-demo.html` :

```html
<h1>Page piégée</h1>
<iframe src="http://localhost:8080/login.php" width="600" height="450"></iframe>
```

Ouvrez-le : la page de connexion de SecureShop s'affiche **dans** la page piégée.

### 4.3 Corriger : le jeton CSRF

**Étape 1 : `app/inc/lib.php`.** Ajoutez ces trois fonctions à la fin :

```php
// Crée (ou récupère) le jeton secret de la session
function csrf_token() {
    if (session_status() === PHP_SESSION_NONE) { session_start(); }
    if (empty($_SESSION['csrf'])) { $_SESSION['csrf'] = bin2hex(random_bytes(32)); }
    return $_SESSION['csrf'];
}
// Champ caché à mettre dans les formulaires
function csrf_field() {
    return '<input type="hidden" name="csrf" value="' . csrf_token() . '">';
}
// À appeler avant tout traitement d'un formulaire
function csrf_check() {
    if (session_status() === PHP_SESSION_NONE) { session_start(); }
    $ok = isset($_POST['csrf'], $_SESSION['csrf'])
          && hash_equals($_SESSION['csrf'], $_POST['csrf']);
    if (!$ok) {
        http_response_code(403);
        exit('Requête refusée (jeton CSRF invalide).');
    }
}
```

Dans la même foulée, renforcez le cookie : dans `session_set_cookie_params`, ajoutez une ligne après `'httponly' => true,` :

```php
    'samesite' => 'Lax',   // le cookie n'est pas envoyé pour les requêtes POST venant d'un autre site
```

**Étape 2 : le formulaire d'avis (`app/product.php`).**

1. Juste après la ligne `if ($p && $_SERVER['REQUEST_METHOD'] === 'POST' && ...) {`, ajoutez : `csrf_check();`
2. Dans le formulaire HTML (la ligne `<form class="form" method="post" ...>`), ajoutez juste en dessous : `<?php echo csrf_field(); ?>`

**Étape 3 : l'administration des produits (`app/admin/products.php`).** Ce fichier cumule beaucoup de failles : on le réécrit. Remplacez tout le bloc PHP du haut (de `<?php` jusqu'au premier `?>`) par :

```php
<?php
require __DIR__ . '/../inc/lib.php';
require_admin();

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    csrf_check();

    if (isset($_POST['delete'])) {
        // Suppression : par formulaire POST, avec jeton, requête préparée
        $id = (int)$_POST['delete'];
        $stmt = $conn->prepare("DELETE FROM products WHERE id = ?");
        $stmt->bind_param("i", $id);
        $stmt->execute();
    } else {
        $id    = $_POST['id'] ?? '';
        $name  = trim($_POST['name'] ?? '');
        $desc  = trim($_POST['description'] ?? '');
        $price = (float)str_replace(',', '.', $_POST['price'] ?? '0');
        $stock = (int)($_POST['stock'] ?? 0);
        $cat   = trim($_POST['category'] ?? '');
        $icon  = trim($_POST['icon'] ?? '📦');

        // Validation des données
        if ($name === '' || $price < 0 || $stock < 0) {
            http_response_code(400);
            exit('Données invalides.');
        }
        if ($id === '') {
            $stmt = $conn->prepare("INSERT INTO products (name, description, price, stock, category, icon) VALUES (?, ?, ?, ?, ?, ?)");
            $stmt->bind_param("ssdiss", $name, $desc, $price, $stock, $cat, $icon);
        } else {
            $pid = (int)$id;
            $stmt = $conn->prepare("UPDATE products SET name=?, description=?, price=?, stock=?, category=?, icon=? WHERE id=?");
            $stmt->bind_param("ssdissi", $name, $desc, $price, $stock, $cat, $icon, $pid);
        }
        $stmt->execute();
    }
    header('Location: /admin/products.php?done=1');
    exit;
}

$edit = null;
if (isset($_GET['edit'])) {
    $eid = (int)$_GET['edit'];
    $stmt = $conn->prepare("SELECT * FROM products WHERE id = ?");
    $stmt->bind_param("i", $eid);
    $stmt->execute();
    $edit = $stmt->get_result()->fetch_assoc();
}
$list = $conn->query("SELECT * FROM products ORDER BY id");

$title = 'Administration · Produits';
include __DIR__ . '/../inc/header.php';
?>
```

Dans la partie HTML du même fichier :

1. Sous la ligne `<form class="form grid2" method="post" action="/admin/products.php">`, ajoutez : `<?php echo csrf_field(); ?>`
2. Remplacez la ligne du lien `<a class="del" href="...delete=...">Supprimer</a>` par ce petit formulaire :

```php
          <form method="post" action="/admin/products.php">
            <?php echo csrf_field(); ?>
            <input type="hidden" name="delete" value="<?php echo e($p['id']); ?>">
            <button type="submit">Supprimer</button>
          </form>
```

Pour que ce bouton ressemble à l'ancien lien, ajoutez ces lignes **à la fin** de `app/assets/style.css` :

```css
.actions form{display:inline}
.actions button{background:none;border:0;padding:0;font:inherit;font-weight:600;color:#dc2626;cursor:pointer}
```

### 4.4 Corriger : les en-têtes de sécurité (Nginx)

Ouvrez `nginx/default.conf` et ajoutez ces lignes **juste après** `index index.php;` :

```nginx
    # En-têtes de sécurité
    add_header Content-Security-Policy "default-src 'self'; frame-ancestors 'none'; form-action 'self'; base-uri 'self'" always;
    add_header X-Frame-Options "DENY" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
```

| En-tête | Effet |
|---|---|
| `Content-Security-Policy` | Seuls les contenus du site lui-même sont acceptés. `frame-ancestors 'none'` interdit d'afficher le site dans un cadre. |
| `X-Frame-Options: DENY` | Même protection anti-clickjacking pour les anciens navigateurs |
| `X-Content-Type-Options` | Empêche le navigateur de « deviner » un type de fichier |
| `Referrer-Policy` | Limite les informations envoyées au site suivant |

Vérifiez la configuration, puis redémarrez Nginx :

```bash
docker compose exec web nginx -t
docker compose restart web
curl -sI http://localhost:8080/ | grep -i -E "content-security|x-frame"
```

La dernière commande doit afficher les deux en-têtes.

### 4.5 Vérifier

| Test | Résultat attendu |
|---|---|
| Rouvrir `csrf-demo.html` (admin connecté) et cliquer le lien | **Rien n'est supprimé** : le lien `GET` n'a plus d'effet |
| Rouvrir `clickjacking-demo.html` | Le cadre reste **vide** : le navigateur refuse l'affichage |
| Supprimer un produit depuis l'administration | Fonctionne (le formulaire envoie le jeton) |
| Publier un avis sur un produit | Fonctionne |
| Modifier un produit avec un prix négatif | Refusé (« Données invalides ») |

> **Pour approfondir.** Avec les outils de développement (`F12`, onglet **Réseau**), regardez la requête de suppression : vous y verrez le champ `csrf` envoyé avec le formulaire.

### 4.6 Sauvegarder avec Git

```bash
git add -A
git commit -m "fix(CSRF,clickjacking): jeton CSRF, suppression en POST, en-têtes CSP"
```

---

## Partie 5 : Une petite API sécurisée (60 min)

### 5.1 Comprendre

> **OWASP : A01 Broken Access Control** (qui a le droit d'appeler quelle route ?) et **A06 Insecure Design** (limitation du débit).

Une **API** (*Application Programming Interface*) permet à d'autres programmes (une application mobile, un autre site) d'utiliser SecureShop **sans passer par les pages web**. Elle répond en **JSON**, un format texte facile à lire pour un programme :

```json
{"id": 1, "name": "Clavier mécanique", "price": "59.90"}
```

On appelle l'API avec des requêtes HTTP : `GET` pour lire, `DELETE` pour supprimer. Chaque réponse porte un **code** qui indique le résultat :

| Code | Signification | Quand ? |
|---|---|---|
| **200** | OK | La demande a réussi |
| **401** | Non authentifié | « Qui êtes-vous ? » : pas de connexion |
| **403** | Interdit | « Je sais qui vous êtes, mais vous n'avez pas le droit » |
| **404** | Introuvable | La ressource n'existe pas |
| **429** | Trop de requêtes | Limite de débit dépassée |

Deux notions à ne pas confondre : l'**authentification** (prouver qui on est) et l'**autorisation** (avoir le droit de faire l'action).

### 5.2 Créer l'API

Créez le dossier et le fichier :

```bash
mkdir -p app/api
nano app/api/products.php
```

Contenu du fichier :

```php
<?php
require __DIR__ . '/../inc/lib.php';
header('Content-Type: application/json; charset=utf-8');

// Envoie une réponse JSON avec un code, puis arrête le script
function out($code, $data) {
    http_response_code($code);
    echo json_encode($data, JSON_UNESCAPED_UNICODE);
    exit;
}

$method = $_SERVER['REQUEST_METHOD'];
$id = isset($_GET['id']) ? (int)$_GET['id'] : 0;

// ---------- LECTURE : publique ----------
if ($method === 'GET') {
    if ($id > 0) {
        $stmt = $conn->prepare("SELECT id, name, description, price, stock, category FROM products WHERE id = ?");
        $stmt->bind_param("i", $id);
        $stmt->execute();
        $p = $stmt->get_result()->fetch_assoc();
        if (!$p) { out(404, ['error' => 'Produit introuvable']); }
        out(200, $p);
    }
    // On ne renvoie que les champs utiles (pas d'informations en trop)
    $rows = $conn->query("SELECT id, name, price, stock, category FROM products ORDER BY id")
                 ->fetch_all(MYSQLI_ASSOC);
    out(200, $rows);
}

// ---------- ÉCRITURE : réservée aux administrateurs ----------
session_start();
if (!isset($_SESSION['email']))          { out(401, ['error' => 'Authentification requise']); }
if (($_SESSION['role'] ?? '') !== 'admin') { out(403, ['error' => 'Droits insuffisants']); }

if ($method === 'DELETE') {
    if ($id <= 0) { out(400, ['error' => 'Identifiant manquant']); }
    $stmt = $conn->prepare("DELETE FROM products WHERE id = ?");
    $stmt->bind_param("i", $id);
    $stmt->execute();
    out(200, ['deleted' => $id]);
}

out(405, ['error' => 'Méthode non autorisée']);
```

Testez la lecture, qui est publique :

```bash
curl -s http://localhost:8080/api/products.php
curl -s "http://localhost:8080/api/products.php?id=1"
```

### 5.3 Préparer deux produits de test

Dans **Administration > Produits**, créez deux produits nommés **TEST1** et **TEST2** (catégorie, prix et stock au choix). Récupérez leurs identifiants :

```bash
curl -s http://localhost:8080/api/products.php
```

Notez les `id` de TEST1 et TEST2 (par exemple 9 et 10). Dans la suite, remplacez `ID1` et `ID2` par ces valeurs.

### 5.4 Expérience : une API mal configurée

Pour comprendre le danger, **désactivez volontairement** les deux contrôles : dans `app/api/products.php`, ajoutez `//` devant les deux lignes `if (!isset($_SESSION['email']))...` et `if (($_SESSION['role'] ?? '')...`.

Puis, **sans vous connecter du tout**, supprimez TEST1 :

```bash
curl -s -X DELETE "http://localhost:8080/api/products.php?id=ID1"
```

La réponse est `{"deleted":...}` : n'importe qui sur Internet aurait pu vider le catalogue. Vérifiez dans le catalogue : TEST1 a disparu.

**Remettez maintenant les deux contrôles** (retirez les `//`).

### 5.5 Tester la version sécurisée

Récupérez un cookie de session pour chaque rôle (`-c` enregistre le cookie, `-b` le renvoie) :

```bash
curl -s -c admin.txt  -o /dev/null -d "email=admin@secureshop.local&password=admin123"   http://localhost:8080/login.php
curl -s -c client.txt -o /dev/null -d "email=client@secureshop.local&password=client123" http://localhost:8080/login.php
```

Puis tentez de supprimer TEST2 avec trois identités différentes :

```bash
# 1) Anonyme : attendu 401
curl -s -X DELETE "http://localhost:8080/api/products.php?id=ID2"

# 2) Client : attendu 403
curl -s -b client.txt -X DELETE "http://localhost:8080/api/products.php?id=ID2"

# 3) Administrateur : attendu 200
curl -s -b admin.txt -X DELETE "http://localhost:8080/api/products.php?id=ID2"
```

Rangez les fichiers de cookies : `rm admin.txt client.txt`.

> **Pourquoi pas de jeton CSRF sur l'API ?** Un site tiers ne peut pas envoyer de requête `DELETE` avec vos cookies : le navigateur l'en empêche (règles CORS), et le cookie est en `SameSite=Lax`. Plus tard, avec des jetons JWT, l'authentification ne dépendra plus des cookies.

### 5.6 Limiter le débit avec Nginx (*rate limiting*)

Même avec le verrouillage de compte, un attaquant peut inonder le site de requêtes. On limite le nombre de requêtes par adresse IP. Remplacez **tout le contenu** de `nginx/default.conf` par la version finale :

```nginx
# Zones de limitation : 10 requêtes/minute pour la connexion, 60/minute pour l'API
limit_req_zone $binary_remote_addr zone=login:10m rate=10r/m;
limit_req_zone $binary_remote_addr zone=api:10m   rate=60r/m;

server {
    listen 80;
    root /var/www/html;
    index index.php;
    limit_req_status 429;

    # En-têtes de sécurité
    add_header Content-Security-Policy "default-src 'self'; frame-ancestors 'none'; form-action 'self'; base-uri 'self'" always;
    add_header X-Frame-Options "DENY" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    location / {
        try_files $uri $uri/ =404;
    }

    # Page de connexion : limite stricte
    location = /login.php {
        limit_req zone=login burst=5 nodelay;
        include fastcgi_params;
        fastcgi_pass php:9000;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }

    # API : limite plus large
    location ~ ^/api/.*\.php$ {
        limit_req zone=api burst=20 nodelay;
        include fastcgi_params;
        fastcgi_pass php:9000;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }

    # Autres pages PHP
    location ~ \.php$ {
        include fastcgi_params;
        fastcgi_pass php:9000;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }
}
```

> Les lignes `limit_req` limitent le débit. `burst=5` autorise une petite rafale (5 requêtes d'avance) avant de refuser.

Appliquez la configuration :

```bash
docker compose exec web nginx -t
docker compose restart web
```

Testez en envoyant 12 tentatives de connexion très rapides :

```bash
for i in $(seq 1 12); do
  curl -s -o /dev/null -w "%{http_code} " -d "email=x&password=y" http://localhost:8080/login.php
done; echo
```

Vous devez voir quelques `200` suivis de `429` : au-delà de la limite, Nginx refuse. Attendez une minute avant de vous reconnecter normalement.

### 5.7 Vérifier

| Test | Résultat attendu |
|---|---|
| `GET /api/products.php` | 200 et la liste JSON, **sans** le champ `description` |
| `DELETE` anonyme | 401 |
| `DELETE` avec le compte client | 403 |
| `DELETE` avec le compte admin | 200, le produit disparaît |
| 12 connexions rapides | des 200 puis des 429 |
| Le site fonctionne toujours (catalogue, connexion, avis) | Oui |

### 5.8 Sauvegarder avec Git

```bash
git add -A
git commit -m "feat(API): API produits avec rôles + rate limiting Nginx"
git tag tp3-7-termine
```

---

## Partie 6 : Bilan et rapport (35 min)

### 6.1 Vérification finale (15 min)

Rejouez rapidement **toutes** les attaques du TP. Pour chacune, cochez quand elle échoue.

| ☐ | Attaque | OWASP | Partie | Doit échouer |
|---|---|---|---|---|
| ☐ | Recherche `<script>alert("XSS")</script>` | A05 | 1 | Pas de fenêtre d'alerte |
| ☐ | Avis contenant un script | A05 | 1 | Texte affiché, pas exécuté |
| ☐ | Page `product.php?id=abc` | A10, A02 | 1 | Aucun détail technique affiché |
| ☐ | Connexion avec `admin@secureshop.local'#` | A05 | 2 | Refusée |
| ☐ | Recherche `zzz' OR 1=1 #` | A05 | 2 | Aucun résultat |
| ☐ | Lecture des mots de passe dans la base | A04 | 2 | Seulement des empreintes `$2y$...` |
| ☐ | 6 essais de mot de passe sur un compte | A07 | 3 | Compte verrouillé |
| ☐ | Client qui ouvre `/admin/users.php` | A01 | 3 | Accès refusé |
| ☐ | Lien piégé `csrf-demo.html` | A01 | 4 | Rien n'est supprimé |
| ☐ | Page `clickjacking-demo.html` | A02 | 4 | Cadre vide |
| ☐ | `DELETE` anonyme sur l'API | A01 | 5 | 401 |
| ☐ | Rafale de connexions | A06 | 5 | 429 |

**Bilan OWASP :** dans la liste ci-dessus, combien de catégories différentes avez-vous traitées ? (Réponse attendue : 7 sur 10, A01, A02, A04, A05, A06, A07 et A10. Les catégories A03, A08 et A09 restent à traiter.)

### 6.2 Rapport (15 min)

Créez le fichier `docs/rapport-tp3-7.md` et complétez-le (une ligne par faille corrigée) :

```markdown
# Rapport de sécurisation : SecureShop (TP3 à TP7)

Équipe : ........................      Date : ...../...../.........

| N° | Faille | OWASP | Où ? | Preuve de l'attaque | Correctif appliqué | Preuve de correction |
|----|--------|-------|------|---------------------|--------------------|----------------------|
| 1 | XSS réfléchi | A05 | search.php | Alerte affichée | e() sur tous les affichages | Texte affiché tel quel |
| 2 | XSS stocké | A05 | product.php (avis) | ... | ... | ... |
| 3 | Erreurs détaillées | A10, A02 | product.php?id=abc | ... | display_errors désactivé | ... |
| 4 | Injection SQL | A05 | login.php | ... | Requêtes préparées | ... |
| 5 | Mots de passe en clair | A04 | table users | ... | password_hash | ... |
| 6 | Compte de base root | A02 | lib.php | ... | Compte shop_app limité | ... |
| 7 | Brute force | A07 | login.php | ... | Verrouillage + rate limiting | ... |
| 8 | Accès admin non contrôlé | A01 | admin/users.php | ... | require_admin() | ... |
| 9 | CSRF | A01 | admin/products.php | ... | Jeton CSRF + POST | ... |
| 10 | Clickjacking | A02 | Tout le site | ... | CSP + X-Frame-Options | ... |
| 11 | API sans contrôle | A01 | api/products.php | ... | Authentification + rôle | ... |

## Ce que j'ai retenu
(3 à 5 phrases : quelle faille vous a le plus surpris, et pourquoi ?)

## Ce qui reste à améliorer
(par exemple : HTTPS, gestion des secrets, 2FA, journalisation. Indiquez les catégories OWASP non traitées : A03, A08, A09.)
```

Enregistrez-le :

```bash
git add -A
git commit -m "docs: rapport TP3-7"
git log --oneline
```

### 6.3 Ce qu'il faut retenir (5 min)

1. **Ne jamais faire confiance aux données de l'utilisateur** : on les valide en entrée et on les échappe en sortie.
2. **Requêtes préparées** pour toute requête SQL qui contient une donnée extérieure.
3. **Mots de passe** : toujours une empreinte (`password_hash`), jamais le mot de passe en clair.
4. **Moindre privilège** : chaque compte (base de données, utilisateur, API) n'a que les droits nécessaires.
5. **Vérifier côté serveur** : un menu caché ne protège rien.
6. **Une action qui modifie des données** passe par un `POST` avec **jeton CSRF**.
7. **Plusieurs couches de défense** : échappement + CSP, verrouillage + rate limiting. Si une couche cède, la suivante protège.
8. **Prouver** : une correction n'existe que si l'attaque échoue ensuite.
9. **L'OWASP Top 10 est une check-list** : pour auditer un site, on la parcourt catégorie par catégorie. Une faille sans catégorie n'existe presque jamais.

---

## Annexe A : `app/inc/lib.php` final (pour vérifier votre travail)

```php
<?php
// Les erreurs ne sont jamais affichées au visiteur
ini_set('display_errors', '0');
ini_set('log_errors', '1');
error_reporting(E_ALL);

// Cookie de session protégé
ini_set('session.use_strict_mode', '1');
session_set_cookie_params([
    'lifetime' => 0,
    'path'     => '/',
    'httponly' => true,
    'samesite' => 'Lax',
]);

// Connexion à la base avec un compte à droits limités
$conn = new mysqli("db", "shop_app", "Sh0pApp-2026", "secureshop");
$conn->set_charset("utf8mb4");

function e($v) {
    return htmlspecialchars((string)$v, ENT_QUOTES, 'UTF-8');
}

function money($v) {
    return number_format($v, 2, ',', ' ') . ' €';
}

function card($p) {
    $s = $p['stock'] > 0
        ? '<span class="badge ok">En stock</span>'
        : '<span class="badge no">Rupture</span>';
    return '<a class="card" href="/product.php?id=' . (int)$p['id'] . '">'
         . '<div class="tile">' . e($p['icon']) . '</div>'
         . '<div class="body"><span class="cat">' . e($p['category']) . '</span>'
         . '<h3>' . e($p['name']) . '</h3>'
         . '<div class="row"><strong>' . money($p['price']) . '</strong>' . $s . '</div>'
         . '</div></a>';
}

function require_admin() {
    if (session_status() === PHP_SESSION_NONE) { session_start(); }
    if (($_SESSION['role'] ?? '') !== 'admin') {
        http_response_code(403);
        exit('Accès refusé');
    }
}

function csrf_token() {
    if (session_status() === PHP_SESSION_NONE) { session_start(); }
    if (empty($_SESSION['csrf'])) { $_SESSION['csrf'] = bin2hex(random_bytes(32)); }
    return $_SESSION['csrf'];
}

function csrf_field() {
    return '<input type="hidden" name="csrf" value="' . csrf_token() . '">';
}

function csrf_check() {
    if (session_status() === PHP_SESSION_NONE) { session_start(); }
    $ok = isset($_POST['csrf'], $_SESSION['csrf'])
          && hash_equals($_SESSION['csrf'], $_POST['csrf']);
    if (!$ok) {
        http_response_code(403);
        exit('Requête refusée (jeton CSRF invalide).');
    }
}
```

## Annexe B : Dépannage

| Problème | Cause probable | Solution |
|---|---|---|
| Page blanche | Erreur PHP (masquée) | `docker compose logs --tail 20 php` puis `php -l` sur le fichier modifié |
| Les accents sont cassés (`&amp;eacute;`) | La commande `sed` de la partie 1 a été lancée deux fois | `git restore app/` et recommencer la partie 1 |
| Impossible de se connecter après la partie 2 | Mots de passe pas encore hachés | Refaire l'étape 2.4 |
| « compte verrouillé » alors qu'on veut tester | Verrouillage de 5 minutes | Commande de déverrouillage de la partie 3.4 |
| `Access denied for user 'shop_app'` | Compte de base non créé ou mot de passe différent dans `lib.php` | Refaire l'étape 2.5 |
| `Unknown column 'failed_attempts'` | Colonnes de la partie 3 non ajoutées | Refaire l'étape 3.3 (2) |
| `nginx -t` signale une erreur | Faute de frappe dans `default.conf` | Relire les accolades et les `;` |
| Erreur 429 en navigation normale | Limite de débit atteinte | Attendre une minute |
| Les conteneurs ne démarrent plus | Ports ou base cassés | `docker compose down -v` puis `docker compose up -d --build` (la base repart d'origine : refaire les étapes 2.4, 2.5 et 3.3 (2)) |
