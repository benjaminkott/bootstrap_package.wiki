**Basic Usage:**

```typoscript
[SOME CONDITION]
page {
    10 {
        variables {
            breadcrumbExtendedValue = COA
            breadcrumbExtendedValue {
                10 = USER
                10 {
                    userFunc = Vendor\Package\UserFunc\TypoScriptUserFunc->breadrumbValue
                }
            }
        }
    }
}
[end]
```

```php
<?php declare(strict_types=1);

namespace Vendor\Package\UserFunc;

class TypoScriptUserFunc
{
    /**
     * @param string
     * @param array
     * @return string
     */
    public function breadrumbValue(string $content, array $conf): string
    {
        return 'ACTIVE VALUE';
    }
}
```

**Remove "Show" Page from Breadcrumb:**

```
Home \ Module \ Show \ ACTIVE VALUE
Home \ Module \ ACTIVE VALUE
```

```typoscript
[SOME CONDITION]
page {
    10 {
        dataProcessing {
            30 {
                special.range = 0|-2
            }
        }
    }
}
[end]
```