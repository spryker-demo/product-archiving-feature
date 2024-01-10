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

### Build Propel classes

```
console propel:install
```

### Generate Backoffice translations

```
console translator:generate-cache
```

