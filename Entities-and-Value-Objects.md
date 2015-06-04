There are two ways to create entities and value objects with Laravel Datamapper:

### Using abstract classes `Entity` and `ValueObject`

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

### The classic Domain Driven Design way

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