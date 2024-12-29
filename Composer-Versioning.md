## Overview

> NOTE: This **requires** that the packages is installed via Composer, so cannot be used for packages installed locally via `app/code`.

Substratum ships with a rudimentary way to check for package updates via the `composer show` command. Because of this, it also allows to fetch data associated to a specific package if desired.

## Usage

### Check for updates

```php
use Aimes\Substratum\Model\ComposerVersion;

public function __construct(
    private readonly ComposerVersion $composerVersioning
) {
}

public function foo()
{
    $packageName = 'foo/bar';
    $updateAvailable = $this->composerVersioning->isUpdateAvailable($packageName);

    if ($updateAvailable) {
        // Notify user there's an update
    }
}
```

### Get information about a specific package

Information about a package can also be obtained via the `Aimes\Substratum\Model\ComposerVersion::getPackageInfo` function, which returns the Composer [JSON schema][json-schema] of the given package in array format. An additional array key `current_version` is also provided for ease of use.

```php
public function bar()
{
    $packageName = 'foo/bar';
    $packageInfo = $this->composerVersioning->getPackageInfo($packageName);
}
```

[json-schema]:https://getcomposer.org/doc/04-schema.md