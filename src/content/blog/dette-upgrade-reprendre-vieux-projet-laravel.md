---
title: "Reprendre un vieux projet Laravel : la dette d'upgrade qui dormait"
description: "Rouvrir un side project Laravel après un an, et découvrir au premier composer install tout ce qui a pourri en silence. Les garde-fous pour qu'une petite app survive à l'inattention."
pubDate: 2026-11-30
tags: ["laravel", "tests"]
---

Il m'arrive de laisser un side project de côté « pour quelques semaines » et de le rouvrir un an plus tard. Le réflexe est toujours le même : `git pull`, `composer install`, et là, l'écran se remplit de rouge. Rien n'a bougé dans le code — c'est tout le reste qui a vieilli autour. Cette dette-là ne fait aucun bruit tant qu'on ne rouvre pas le repo, et c'est précisément ce qui la rend pénible. Voici ce que j'ai appris à mettre en place pour qu'une petite app Laravel survive à des mois d'oubli.

## Le premier `composer install` qui casse

Le scénario typique : le PHP de ma machine a été mis à jour entre-temps, le projet est resté figé plusieurs versions majeures en arrière, et `composer install` refuse net de résoudre quoi que ce soit.

```bash
$ composer install
Your requirements could not be resolved to an installable set of packages.

  Problem 1
    - Root composer.json requires php ~8.1.0 but your php version (8.4.3)
      does not satisfy that requirement.
    - laravel/framework is locked to v10.12.0 and an update of this
      package was not requested.
```

Rien de dramatique en soi, mais c'est le premier symptôme d'un décalage plus large : le `composer.lock` fige des versions qui, un an plus tard, ne correspondent plus ni au PHP installé, ni aux dépendances compatibles, ni aux upgrade guides que j'aurais dû suivre au fil de l'eau. Chaque majeure sautée est une migration que je devrai faire d'un coup, sans le contexte que j'avais à l'époque.

## Pourquoi la dette s'accumule en silence

Sur un projet pro, trois choses forcent la main : une pression métier, une CI qui tourne à chaque push, et une suite de tests qui râle dès qu'une dépendance casse. Un side project occasionnel n'a souvent aucun des trois. Personne n'attend la mise à jour, aucun pipeline ne signale qu'une version est en fin de vie, et faute de tests, rien ne tombe au rouge quand le comportement dérive. La dette d'upgrade grossit donc dans l'angle mort, jusqu'au jour où elle devient un chantier entier.

C'est le même angle mort que celui des [tests verts sur SQLite qui cassent en prod sous MySQL](/blog/tests-laravel-sqlite-verts-casser-mysql-prod/) : tant que personne ne relance la bonne vérification, une hypothèse fausse peut dormir des mois. La différence, c'est qu'ici ce n'est pas un bug dans le code — c'est l'écosystème qui a avancé pendant que le projet dormait.

## Les tests comme assurance avant de monter de version

La pire façon de remonter une version majeure, c'est de le faire à l'aveugle sur un projet sans tests. On change le framework, on relance l'app, on clique au hasard, et on espère. Avant toute montée de version, j'écris donc une poignée de tests de fumée ciblés : pas une couverture exhaustive, juste de quoi vérifier que l'app boote, que les routes critiques répondent et que les migrations passent.

```php
use App\Models\User;

it('répond 200 sur la page d\'accueil', function () {
    $this->get('/')->assertOk();
});

it('affiche le tableau de bord d\'un utilisateur connecté', function () {
    $user = User::factory()->create();

    $this->actingAs($user)
        ->get('/dashboard')
        ->assertOk();
});

it('exécute toutes les migrations sans erreur', function () {
    $this->artisan('migrate:fresh')->assertSuccessful();
});
```

Ces trois tests ne prouvent pas que l'app est correcte, mais ils prouvent qu'elle démarre, qu'un parcours clé tient debout et que le schéma se construit. C'est exactement le filet dont j'ai besoin pour oser un `composer update` majeur : s'ils restent verts après la montée de version, je sais que je n'ai pas tout cassé en silence. Si l'on veut vérifier que ces tests valent vraiment quelque chose, le [mutation testing avec Pest](/blog/mutation-testing-pest-laravel/) est un bon juge de paix — mais pour un garde-fou d'upgrade, le smoke test suffit à démarrer.

## Remonter par paliers, une majeure à la fois

La tentation est de taper `composer update` et de tout remonter d'un coup. Sur plusieurs majeures sautées, c'est le meilleur moyen de se retrouver avec vingt erreurs entremêlées sans savoir laquelle vient de quoi. Je remonte donc une version majeure à la fois, en suivant l'upgrade guide officiel correspondant, et je relance les tests entre chaque palier.

```bash
# Palier 1 : passer de Laravel 10 à 11, et rien d'autre
composer require laravel/framework:^11.0 --update-with-all-dependencies
php artisan test

# On corrige ce qui casse, on commite, puis seulement ensuite :
# Palier 2 : 11 vers 12
composer require laravel/framework:^12.0 --update-with-all-dependencies
php artisan test
```

Entre deux paliers, un outil comme Rector automatise les transformations mécaniques du code (signatures qui changent, appels dépréciés), et Laravel Shift fait le même travail de façon guidée si on préfère déléguer. L'important est le rythme : un palier, des tests, un commit. Quand un test tombe, on sait qu'il vient de la majeure qu'on vient d'appliquer, pas d'un empilement de six versions.

## Automatiser la veille pour ne plus en arriver là

Tout ce qui précède, c'est le curatif. Le vrai remède est de ne plus jamais laisser le projet dériver un an. Deux commandes suffisent à prendre la température à tout moment :

```bash
# Ce qui est en retard, dépendances directes uniquement
composer outdated --direct

# Les failles de sécurité connues dans les versions installées
composer audit
```

Le problème, c'est que sur un side project, personne ne pense à les lancer. Il faut donc que ce soit une machine qui le fasse. Un workflow GitHub Actions planifié une fois par semaine suffit à recevoir une alerte plutôt qu'à découvrir le retard un an plus tard.

```yaml
name: Veille des dépendances

on:
  schedule:
    - cron: "0 7 * * 1" # tous les lundis à 7h UTC
  workflow_dispatch: # déclenchement manuel possible

jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: shivammathur/setup-php@v2
        with:
          php-version: "8.4"
      - run: composer install --no-interaction --prefer-dist
      - name: Failles de sécurité connues
        run: composer audit
      - name: Dépendances en retard
        run: composer outdated --direct
```

Un workflow planifié qui échoue m'envoie une notification : c'est le signal que le projet a besoin de dix minutes d'attention, avant que les dix minutes ne deviennent un week-end. Pour aller plus loin, Renovate (ou Dependabot) ouvre directement des pull requests de montée de version, ce qui transforme la veille en action :

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["config:recommended"],
  "schedule": ["before 8am on monday"],
  "packageRules": [
    {
      "matchUpdateTypes": ["minor", "patch"],
      "automerge": true
    }
  ]
}
```

L'automerge des mises à jour mineures et correctives n'est raisonnable que si les tests tiennent la route — c'est tout l'intérêt d'avoir posé les smoke tests d'abord. Côté outillage CI, c'est la même logique que les garde-fous que j'utilise pour fiabiliser un démarrage de stack, du [healthcheck d'un conteneur PHP-FPM](/blog/healthcheck-docker-php-fpm/) au [`depends_on` avec `service_healthy`](/blog/depends-on-service-healthy-laravel-mysql/) : on délègue à la machine une vérification qu'un humain oublie forcément.

## Parfois, la bonne décision est de ne pas upgrader

Il y a un dernier cas, moins glorieux mais tout aussi valable : décider de ne pas monter de version. Toute mise à jour a un coût en temps, et ce temps est la vraie dépense d'un side project quasi inactif. Si l'app rend encore le service attendu, qu'elle n'est pas exposée à des données sensibles et qu'aucune faille critique ne la menace, figer les versions est un choix assumé — pas un échec.

Dans ce cas, je l'écris noir sur blanc dans le README : la version de PHP et de Laravel employée, sa date de fin de support, et la consigne de figer l'environnement (un conteneur avec le bon PHP suffit à ne pas dépendre de la machine hôte). Et si le projet ne me sert plus, l'éteindre proprement — archiver le repo, couper l'hébergement, noter pourquoi — vaut mieux que de le laisser pourrir à moitié. C'est le même esprit que [savoir quand ne pas ajouter une abstraction](/blog/quand-ne-pas-abstraire-laravel-repository-service/) : la bonne décision est parfois de ne rien faire, à condition de la prendre consciemment plutôt que par oubli.

## Ce qu'il faut retenir

La dette d'upgrade d'un side project ne se voit qu'au moment où on rouvre le repo — autant ne pas attendre ce moment pour s'en occuper.

- **Les tests d'abord, l'upgrade ensuite.** Une poignée de smoke tests (accueil, route critique, migrations) est l'assurance minimale avant tout `composer update` majeur.
- **Une majeure à la fois**, en suivant l'upgrade guide officiel, avec Rector ou Laravel Shift pour les transformations mécaniques, et un commit entre chaque palier.
- **Automatiser la veille** : `composer outdated --direct` et `composer audit`, un workflow GitHub Actions planifié, Renovate ou Dependabot pour transformer l'alerte en pull request.
- **Assumer de ne pas upgrader** quand c'est le bon choix : figer les versions, documenter l'EOL, ou éteindre proprement le projet.

Le meilleur garde-fou n'est pas une montée de version héroïque une fois par an : c'est un filet de tests léger et une veille automatisée qui font que la prochaine réouverture du repo ne commencera plus par un écran rouge.
