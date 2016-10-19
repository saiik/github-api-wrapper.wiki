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

## Get all my repositories
```php
/**
 * @return array<\saiik\Github\Repository>
 */
$github->getRepos();
```

## Get commmits for a repository
```php
/**
 * @param \saiik\Github\Repository $repo
 * @return array<\saiik\Github\Commit>
 */
```

## Get a single commit
```php
/**
 * @param \saiik\Github\Commit $commit
 * @return \stdClass
 */
$github->getCommit($commit);
```

## Get README.md (markdown text)
```php
/**
 * @param \saiik\Github\Repository $repo
 * @return string
 */
$github->getReadMe($repo);
```

## Get languages used in a repository
```php
/**
 * @param \saiik\Github\Repository $repo
 * @return array
 */
$github->getRepoLanguages($repo);
```

## Get contributors for a repository
```php
/**
 * @param \saiik\Github\Repository $repo
 * @return array
 */
$github->getRepoContributors($repo);
```

## Get all teams for a repository
```php
/**
 * @param \saiik\Github\Repository $repo
 * @return array
 */
$github->getRepoTeams($repo);
```