# Github API Wrapper - Organizations

## Get my organizations
```php
/**
 * @return array<\stdClass>
 */
$github->getMyOrganizations()
```

## Get all user organizations (public orgs)
```php
/**
 * @param string $username
 * @return array<\stdClass>
 */
$github->getUserOrganizations('username');
```

## Get an organization
```php
/**
 * @param string $organization
 * @return \stdClass
 */
$github->getOrganization($organization);
```

## Edit an organization
```php
/**
 * @param string $organization
 * @param array $data
 * @return boolean
 */
$github->editOrganization($organization, $data);
```

## List all organization members
```php
/**
 * @param string $organization
 * @return array<\stdClass>
 */
$github->getOrganizationMembers($organization);
```

## Delete member from organization
```php
/**
 * @param string $organization
 * @param string $member
 * @return boolean
 */
$github->deleteMember($organization, $member);
```

## list all teams from the organization
```php
/**
 * @param string $organization
 * @return array<\stdClass>
 */
$github->getOrganizationTeams($organization);
```

## Membership is in development