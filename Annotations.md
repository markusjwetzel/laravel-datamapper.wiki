We tried to create annotations that are as close as possible to the Laravel Schema Builder and Eloquent syntax.

### Class Annotations

Annotation | Description | Require
--- | --- | ---
`@Embeddable` | Used to define embedded classes (i. e. value objects)
`@Entity` | Used to define entities, optional parameters `morphClass`, `touches` and `with`
`@ValueObject` | Alias of `@Embeddable`
`@SoftDeletes` | | `@Entity`
`@Table` | Optional parameter `name` | `@Entity`
`@Timestamps` | | `@Entity`
`@Versionable` | | `@Entity`

### Property Annotations

All property annotations require the class annotation `@Entity`. The property annotations `@Column` and `@Versioned` can also be used with the class annotations `@Embeddable` and `@ValueObject`.

Annotation | Description | Require
--- | --- | ---
`@AutoIncrement`| | `@Column`
`@Column` | See [Columns](https://github.com/markusjwetzel/laravel-datamapper/wiki/Columns) for more information. | `@Entity`&nbsp;or<br>`@Embeddable`&nbsp;or<br>`@ValueObject`
`@Embedded` | Used to include an embedded class, required parameter `class` | `@Entity`
`@Id` | | `@Column`
`@Relation` | See [Relationships](https://github.com/markusjwetzel/laravel-datamapper/wiki/Relationships) for more information. | `@Entity`
`@Versioned` | | `@Column`

### Example

```php
<?php

use ProAI\Datamapper\Support\Entity;
use ProAI\Datamapper\Annotations as ORM;

/**
 * These are class annotations.
 *
 * @ORM\Entity
 * @ORM\Table(name="users")
 */
class User extends Entity
{
    /**
     * These are property annotations.
     *
     * @ORM\Id
     * @ORM\AutoIncrement
     * @ORM\Column(type="increments")
     */
    protected $id;
    
    /**
     * Some more property annotations.
     *
     * @ORM\Embedded(class="Acme\Models\Email")
     */
    protected $id;

    /**
     * Some more property annotations.
     *
     * @ORM\Relation(type="hasMany", foreignEntity="Acme\Models\Comment")
     */
    protected $comments;
}
```