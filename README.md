# Spryker Demo Product Archiving Feature

## Installation

### Install feature

```
composer require spryker-demo/product-archiving-feature
```

### Add `SprykerDemo` namespace to configuration

```
$config[KernelConstants::CORE_NAMESPACES] = [
    'SprykerDemo',
     ...
];
```

### Inherit project `ProductManagementDependencyProvider` class from the corresponding Spryker Demo one

```
# src/Pyz/Zed/ProductManagement/ProductManagementDependencyProvider.php

use SprykerDemo\Zed\ProductManagement\ProductManagementDependencyProvider as SprykerDemoProductManagementDependencyProvider;

class ProductManagementDependencyProvider extends SprykerDemoProductManagementDependencyProvider
{
    ...
}
```

### Build Propel classes

```
console propel:install
```

### Generate Backoffice translations

```
console translator:generate-cache
```

