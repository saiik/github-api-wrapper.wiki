## Get team
```php
/**
 * @param int $teamID
 * @return \stdClass
 */
$github->getTeam($teamID);
```

## Create a team
```php
/**
 * @param string $organization
 * @param array $data
 * @return boolean
 */
$github->createTeam($organization, $data);
```

## Edit a team
```php
/**
 * @param int $teamID
 * @param array $data
 * @return array
 */
$github->editTeam($teamID, $data);
```

## Delete a team
```php
/**
 * @param int $teamID
 * @return boolean
 */
$github->deleteTeam($teamID);
```

## List all team members
```php
/**
 * @param int $teamID
 * @return array<\stdClass>
 */
$github->getTeamMembers($teamID);
```

## Get all team repositories
```php
/**
 * @param int $teamID
 * @return array<\saiik\Github\Repository>
 */
$github->getTeamRepos($teamID);
```

## Delete a team repository
```php
/**
 * @param int $teamID
 * @param \saiik\Github\Repository $repo
 * @return boolean
 */
$github->deleteTeamRepo($teamID, $repo);
```