Welcome to the github-api-wrapper wiki!

## Installation

Install with composer, run:

```php
composer require saiik/github-api-wrapper
```

Include autoload file into your project:

```php
require_once 'vendor/autoload.php';
```

Create a connection to github:

```php
$accessToken = 'YOUR_GITHUB_ACCESS_TOKEN';
$github = new \saiik\Github($accessToken);
```

### Disable warning message for remaining api calls

```php
$accessToken = 'YOUR_GITHUB_ACCESS_TOKEN';
$github = new \saiik\Github($accessToken, false);
```

# Documentation

## Repositories
[Repositories](https://github.com/saiik/github-api-wrapper/wiki/Repositories)
## Misc
[Misc](https://github.com/saiik/github-api-wrapper/wiki/Misc)
## Organizations
[Organizations](https://github.com/saiik/github-api-wrapper/wiki/Organizations)
## Teams
[Teams](https://github.com/saiik/github-api-wrapper/wiki/Teams)

## Information

I wont support the endpoints, where you can get all users for example.