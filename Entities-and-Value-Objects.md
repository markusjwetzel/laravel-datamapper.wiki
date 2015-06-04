There are two ways to create entities and value objects with Laravel Datamapper:

### 1. Extending abstract classes

_This is recommended, because by extending the abstract classes we don't have to use PHP's ReflectionClass. PHP's ReflectionClass can slow down the performance drastically when using large datasets._

#### Example

```php
<?php namespace Acme;

use Wetzel\Datamapper\Annotations as ORM;
use Wetzel\Datamapper\Support\Entity as BaseEntity;

/**
 * @ORM\Entity
 */
class User extends BaseEntity {

    /**
     * @ORM\Id
     * @ORM\Attribute(type="integer")
     */
    protected $id;

    /**
     * @ORM\Attribute(type="string")
     */
    protected $name;

    /**
     * @ORM\Embedded(class="Examunity\Test\Email")
     */
    protected $email;

}
```

```php
<?php namespace Examunity\Test;

use Wetzel\Datamapper\Annotations as ORM;
use Wetzel\Datamapper\Support\ValueObject;

/**
 * @ORM\Embeddable
 */
class Email extends ValueObject {

    /**
     * Test var
     * 
     * @ORM\Attribute(type="string")
     */
    protected $email;

}
```

### 2. Using Plain Old PHP Objects

#### Example

```php
<?php namespace Acme;

use Wetzel\Datamapper\Annotations as ORM;

/**
 * @ORM\Entity
 */
class User {

    /**
     * @ORM\Id
     * @ORM\Attribute(type="integer")
     */
    private $id;

    /**
     * @ORM\Attribute(type="string")
     */
    private $name;

    /**
     * @ORM\Embedded(class="Examunity\Test\Email")
     */
    private $email;

}
```

```php
<?php namespace Examunity\Test;

use Wetzel\Datamapper\Annotations as ORM;

/**
 * @ORM\Embeddable
 */
class Email {

    /**
     * Test var
     * 
     * @ORM\Attribute(type="string")
     */
    private $email;

}
```