## Get API rate limit
```php
$github->getRateLimit();
```

## Get .gitignore templates
```php
$github->getGitIgnoreTemplates();
```

## Get an .gitignore template
```php
/**
 * @param string $templateName
 * @return \stdObject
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
$github->getMeta();
```

## Get Github emojis
```php
$github->getEmojis();
```
