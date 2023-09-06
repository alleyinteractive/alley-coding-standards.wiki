Here are some "gotchas"/changes that are worth mentioning when upgrading to Alley Coding Standards 2.0 (which subsequently upgrades projects to WPCS/VIPCS 3.0).

To start, upgrade the dependency:

```json
  "require-dev": {
    "alleyinteractive/alley-coding-standards": "^2.0"
  }
```

Run `composer update` and then PHP Code Beautifier (`phpcbf`/`vendor/bin/phpcbf`) to fix a good chunk of the issues on your project.

## Sniff Renaming

Various sniffs were renamed and/or moved. See [the guide here](https://github.com/WordPress/WordPress-Coding-Standards/wiki/Upgrade-Guide-to-WordPressCS-3.0.0-for-ruleset-maintainers#sniffs).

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