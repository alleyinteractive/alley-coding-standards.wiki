Here are some "gotchas"/changes that are worth mentioning when upgrading to Alley Coding Standards 2.0 (which subsequently upgrades projects to WPCS/VIPCS 3.0).

To start, upgrade the dependency:

```
composer require alleyinteractive/alley-coding-standards:^2.0 --dev
```

You can also modify `composer.json` to:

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


## `Generic.CodeAnalysis.UnusedFunctionParameter.Found`/`Generic.CodeAnalysis.UnusedFunctionParameter.FoundAfterLastUsed`

Functions with unused method parameters will now throw errors in PHPCS. These issues cannot be fixed by `phpcbf` and will requiring a code change. To ignore these errors, you can exclude the rule in your PHPCS Configuration:

```xml
<?xml version="1.0"?>
<ruleset name="National Review">
  <description>PHP_CodeSniffer standard for National Review.</description>

  <!-- Include Alley Rules -->
  <rule ref="Alley-Interactive">
    <exclude name="Generic.CodeAnalysis.UnusedFunctionParameter" />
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

## Mixing Classes and Functions in the Same File

The coding standards will now flag files that mix class and function definitions in the same file. As a general rule, this is a great practice and something we should follow. But alas: for old code bases, this tends to happen. You can ignore this rule globally or on a per-file basis, whatever is easier. Here is a global example:

```xml
<?xml version="1.0"?>
<ruleset name="National Review">
  <description>PHP_CodeSniffer standard for National Review.</description>

  <!-- Include Alley Rules -->
  <rule ref="Alley-Interactive">
    <exclude name="Universal.Files.SeparateFunctionsFromOO.Mixed" />
  </rule>
</ruleset>
```