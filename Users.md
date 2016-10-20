## Get my profile
```php
/**
 * @return array
 */
$github->getUser();
```

## Get an specific user
```php
/**
 * @param string $username
 * @return array
 */
$github->getUser($username);
```

## Update my user profile
```php
/**
 * @param array $data
 * @return array
 */
$github->updateMe($data);
```

## List all my public emails
```php
/**
 * @return array<\stdClass>
 */
$github->listMyEmails();
```

## Add email address (one or more)
```php
/**
 * @param aray $data
 * @return boolean
 */
$github->addEmailAddress([
      'test@test.de',
      'test@bob.com'
]);
```

## Delete email address (one or more)
```php
/**
 * @param aray $data
 * @return boolean
 */
$github->deleteEmailAddress([
      'test@test.de',
      'test@bob.com'
]);
```

## List my followers
```php
/**
 * @return array<\stdClass>
 */
$github->listMyFollowers();
```

## List user which i follow
```php
/**
 * @return array<\stdClass>
 */
$github->listMeFollowing();
```