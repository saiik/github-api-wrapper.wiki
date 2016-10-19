## Create a repository 
```php
/**
 * @param array $data
 * @return boolean
 */
$github->createRepository(['name' => 'myNewRepo']);
```

## Get a specific repository
```php
/**
 * @param string $repoOwner
 * @param string $repoName
 * @return \saiik\Github\Repository
 */
$github->getRepo('saiik', 'dodu');
```