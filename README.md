# ToDo & Co

Amélioration d'une application existante : mise à niveau de Symfony (3.4 → 4.2), ajout de tests unitaires et fonctionnels, corrections de bugs et audit de performance.

Projet basé sur le dépôt original [saro0h/P8-ToDoAndCo](https://github.com/saro0h/P8-ToDoAndCo) (OpenClassrooms — Parcours Développeur d'application PHP/Symfony).

## Technologies

* PHP 7.1+ / Symfony 4.2
* MySQL
* PHPUnit (tests unitaires et fonctionnels)
* Composer

## Installation

1. Clonez le dépôt dans le dossier de votre choix :

```bash
git clone https://github.com/Marc-Alban/todo-and-co.git
cd todo-and-co
```

2. Copiez le fichier d'exemple `.env.example` en `.env`, puis renseignez vos variables locales : connexion à la base de données (`DATABASE_URL`) et éventuellement un `APP_SECRET` dédié. Pour surcharger sans toucher au `.env`, créez un `.env.local` (non versionné).

3. Installez les dépendances avec [Composer](https://getcomposer.org/download/) :

```bash
composer install
```

4. Créez la base de données si elle n'existe pas déjà :

```bash
php bin/console doctrine:database:create
```

5. Appliquez les migrations pour créer les tables :

```bash
php bin/console doctrine:migrations:migrate
```

6. (Optionnel) Chargez les fixtures pour obtenir un jeu de données de démonstration :

```bash
php bin/console doctrine:fixtures:load --env=dev --group=dev
```

7. Lancez l'application :

```bash
php bin/console server:run
```

Le site est accessible sur `http://localhost:8000/`.

## Tests

Les tests utilisent une base dédiée (`projet8test`). Configurez la connexion de test dans votre `.env.test` (copiez le `.env` et adaptez le `DATABASE_URL`).

```bash
php bin/phpunit
```

Avec le rapport de couverture :

```bash
php bin/phpunit --coverage-text
```

## Documentation

Le dossier `docs/` contient les guides (authentification, contribution), l'audit de performance et les schémas UML.
