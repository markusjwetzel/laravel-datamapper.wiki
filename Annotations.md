We tried to create annotations that are as close as possible to the Laravel Schema Builder and Eloquent syntax.

### Class Annotations

Annotation | Description
--- | ---
`@Embeddable` | Used to define embedded classes (i. e. value objects)
`@Entity` | Used to define entities, optional parameters `morphClass`, `touches` and `with`
`@ValueObject` | Alias of `@Embeddable`
`@SoftDeletes` | Requires `@Entity` annotation
`@Table` | Requires `@Entity` annotation, optional parameter `name`
`@Timestamps` | Requires `@Entity` annotation
`@Versionable` | Requires `@Entity` annotation

### Property Annotations

Annotation | Description
--- | ---
`@AutoIncrement`| Requires `@Column` annotation
`@Column` | See [Columns](https://github.com/markusjwetzel/laravel-datamapper/wiki/Columns) for more information.
`@Embedded` | Used to include an embedded class
`@Id` | Requires `@Column` annotation
`@Relation` | See [Relationships](https://github.com/markusjwetzel/laravel-datamapper/wiki/Relationships) for more information.
`@Versioned` | Requires `@Column` annotation