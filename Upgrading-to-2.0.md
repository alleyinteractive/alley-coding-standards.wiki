Here are some "gotchas"/changes that are worth mentioning when upgrading to Alley Coding Standards 2.0 (which subsequently upgrades projects to WPCS/VIPCS 3.0).

To start, upgrade the dependency:

```json
  "require-dev": {
    "alleyinteractive/alley-coding-standards": "^2.0"
  }
```

Run `composer update` and then PHP Code Beautifier (`phpcbf`/`vendor/bin/phpcbf`) to fix a good chunk of the issues on your project.

## Sniff Renaming

Various sniffs were renamed and/or moved. Please review the following guide and CHANGELOG for more information (some sniffs are outlined below):

- [WordPress Coding Standards Sniffs](https://github.com/WordPress/WordPress-Coding-Standards/wiki/Upgrade-Guide-to-WordPressCS-3.0.0-for-ruleset-maintainers#sniffs).
- [VIP Coding Standards Sniffs](https://github.com/Automattic/VIP-Coding-Standards/blob/HEAD/CHANGELOG.md#300---2023-09-05)

| Old Sniff Name | New Sniff Name |
| -------------- | -------------- |
| `WordPressVIPMinimum.Performance.WPQueryParams.PostNotIn` | `WordPressVIPMinimum.Performance.WPQueryParams.PostNotIn_post__not_in` |

The following bash script can search and replace the above sniffs in your code base to the new sniffs:

```bash
find . -path '*/vendor/*' -prune -o -type f -name "*.php" -exec sed -i 's/WordPressVIPMinimum\.Performance\.WPQueryParams\.PostNotIn/WordPressVIPMinimum.Performance.WPQueryParams.PostNotIn_post__not_in/g' {} +
```

## `Generic.CodeAnalysis.UnusedFunctionParameter.FoundAfterLastUsed`

Functions with unused method parameters will now throw errors in PHPCS. These issues cannot be fixed by `phpcbf` and will requiring a code change. To ignore these errors, you can exclude the rule in your PHPCS Configuration:

```xml
<?xml version="1.0"?>
<ruleset name="National Review">
  <description>PHP_CodeSniffer standard for National Review.</description>

  <!-- Include Alley Rules -->
  <rule ref="Alley-Interactive">
    <exclude name="Generic.CodeAnalysis.UnusedFunctionParameter.FoundAfterLastUsed" />
  </rule>
</ruleset>
```

## `PSR12.Files.FileHeader.IncorrectOrder`

Introduced with the new version, the order of your `use` statements must match [PSR 12 order](https://www.php-fig.org/psr/psr-12/):

```php
<?php
namespace Vendor\Package;

use Vendor\Package\{ClassA as A, ClassB, ClassC as C};
use Vendor\Package\SomeNamespace\ClassD as D;

use function Vendor\Package\{functionA, functionB, functionC};

use const Vendor\Package\{ConstantA, ConstantB, ConstantC};

class Foo extends Bar implements FooInterface {}
```

The important thing to note here the order being:

1. Classes
2. Functions
3. Constants