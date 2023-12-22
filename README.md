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

### Replace extending class for `ProductDependencyProvider`

```
# src/Pyz/Zed/Product/ProductDependencyProvider.php

use SprykerDemo\Zed\Product\ProductDependencyProvider as SprykerDemoProductDependencyProvider;

class ProductDependencyProvider extends SprykerDemoProductDependencyProvider
{
    ...
}
```

### Replace extending class for `ProductManagementDependencyProvider`

```
# src/Pyz/Zed/ProductManagement/ProductManagementDependencyProvider.php

use SprykerDemo\Zed\ProductManagement\ProductManagementDependencyProvider as SprykerDemoProductManagementDependencyProvider;

class ProductManagementDependencyProvider extends SprykerDemoProductManagementDependencyProvider
{
    ...
}
```
### Add `soft_delete` Propel behavior to `spy_product.schema.xml`.

```
<?xml version="1.0"?>
<database xmlns="spryker:schema-01" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" name="zed" xsi:schemaLocation="spryker:schema-01 https://static.spryker.com/schema-01.xsd" namespace="Orm\Zed\Product\Persistence" package="src.Orm.Zed.Product.Persistence">

    <table name="spy_product">
        <behavior name="soft_delete">
            <parameter name="deleted_column" value="deleted_at" />
        </behavior>
    </table>

</database>
```

### Build Propel classes

```
console propel:install
```

### Generate Backoffice translations

```
console translator:generate-cache
```

