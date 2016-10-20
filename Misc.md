## Get API rate limit
```php
/**
 * @return array
 */
$github->getRateLimit();
```

## Get .gitignore templates
```php
/**
 * @return array
 */
$github->getGitIgnoreTemplates();
```

## Get an .gitignore template
```php
/**
 * @param string $templateName
 * @return \stdClass
 */
$github->getGitIgnoreTemplate('C');
```

## Parse a markdown file
```php
/**
 * @param string $markdownText
 * @return string
 */
$github->parseMarkdown($markdown);
```

## Get Github meta data
```php
/**
 * @return \stdClass
 */
$github->getMeta();
```

## Get Github emojis
```php
/**
 * @return \stdClass
 */
$github->getEmojis();
```
