# Personal Web App

A web app built in Laravel 13, intended to be deployed on [InfinityFree](https://www.infinityfree.com/) free tier.

## Development

As this repository do not use the dockerized Laravel set up, it requires you to install the appropriate dependencies, starting with [PHP](https://www.php.net/downloads.php?version=8.5), [Composer](https://getcomposer.org/download/), the [Laravel installer](https://packagist.org/packages/laravel/installer) and [Node.js](https://nodejs.org/en/download) or you can use (NVM)[https://www.nvmnode.com/guide/download.html] to easily manage different versions. You can also see [Laravel's own documentation](https://laravel.com/php/docs#installing-php) for your platform.

Docker is used purely for development environment, mimicking InfinityFree stack which uses (as of 28/12/2026): **MariaDB 11.8** and the latest **phpMyAdmin**, version **5.2**.

Create your laravel project using this command:

```bash
laravel new [project-name] --no-boost
```

Select all the default options for the lightest option, since we are deploying to a free hosting. ```--no-boost``` tag is used to ignore AI development tools.

After creating the project, move into the project directory, and modify the ```.env``` file to use your database credentials in your InfinityFree account. Make sure the ```DB_CONNECTION``` is ```mysql```. Then, copy the ```docker-compose.yml``` file onto the root of your project.

To begin development, run:

```bash
docker compose up -d
composer run dev
```

To stop development, interrupt the composer php process (Ctrl/Cmd+C), then tear down the docker process using:

```bash
docker compose down
```

## Deployment

**Under Development**