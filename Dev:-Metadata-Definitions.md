```Notice: This article is only relevant if you want to extend this package.```

All annotations are parsed to a PHP array data construct first. We use PHP `ArrayObject`'s to create some rules for this construct and to give it a structure. Below you can see all `ArrayObject` definitions and its default values:

##### Entity

```php
    [
        'class' => null,
        'morphClass' => null,
        'table' => null, // Table ArrayObject
        
        'softDeletes' => false,
        'timestamps' => false,
        'versionable' => false,
        
        'touches' => [],
        'with' => [],

        'columns' => [], // array of Column ArrayObject's
        'attributes' => [], // array of Attribute ArrayObject's
        'embeddeds' => [], // array of EmbeddedClass ArrayObject's
        'relations' => [], // array of Relation ArrayObject's
    ]
```

##### Table

```php
    [
        'name' => null,
        'columns' => [],
    ]
```

##### Column

```php
    [
        'name' => null,
        'type' => null,
        'primary' => false,
        'index' => false,
        'unique' => false,
        'nullable' => false,
        'default' => null,
        'options' => [],
    ]
```

##### Attribute

```php
    [
        'name' => null,
    ]
```

##### EmbeddedClass

```php
    [
        'name' => null,
        'class' => null,
        'attributes' => [],
    ]
```

##### Relation

```php
    [
        'name' => null,
        'type' => null,
        'foreignEntity' => null,
        'pivotTable' => null, // Table ArrayObject
        'options' => [],
    ]
```