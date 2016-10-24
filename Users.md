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

## List user followers
```php
/**
 * @param string $user
 * @return array<\stdClass>
 */
$github->listUserFollowers($user);
```

## List user following
```php
/**
 * @param string $user
 * @return array<\stdClass>
 */
$github->listUserFollowing($user);
```

## list my public ssh keys
```php
$github->listMyPublicSSHKeys();
```

## List user public ssh keys
```php
$github->listUserPublicSSHKeys($user);
```

## Get one public ssh key
```php
$github->getOnePublicSSHKey($id);
```

## Create one ssh key
```php
$github->createSSHKey($title, $key);
```

## Delete one ssh key
```php
$github->deleteSSHKey($id);
```

## List my GPG Keys
```php
$github->listMyGPGKeys();
```

## Get one GPG key
```php
$github->getOneGPGKey();
```

## Create one GPG Key
```php
$github->createOneGPGKey($key);
```

## Delete on GPG Key
```php
$github->deleteOneGPGKey($id);
```

## Check if I'm following someone
```php
$github->meFollowing($someone);
```

## Check if a user follows someone
```php
$github->userFollowing($user, $someone);
```

## Follow a user
```php
$github->followUser($user);
```

## Unfollow a user
```php
$github->unfollowUser($user);
```