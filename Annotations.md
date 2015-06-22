We tried to create annotations that are as close as possible to the Laravel Schema Builder and Eloquent syntax.

### Class Annotations

Annotation | Description | Requires
--- | --- | ---
`@Embeddable` | Used to define embedded classes (i. e. value objects)
`@Entity` | Used to define entities, optional parameters `morphClass`, `touches` and `with`
`@ValueObject` | Alias of `@Embeddable`
`@SoftDeletes` | | `@Entity`
`@Table` | Optional parameter `name` | `@Entity`
`@Timestamps` | | `@Entity`
`@Versionable` | | `@Entity`

### Property Annotations

Annotation | Description | Requires
--- | --- | ---
`@AutoIncrement`| | `@Column`
`@Column` | See [Columns](https://github.com/markusjwetzel/laravel-datamapper/wiki/Columns) for more information. |
`@Embedded` | Used to include an embedded class |
`@Id` | | `@Column`
`@Relation` | See [Relationships](https://github.com/markusjwetzel/laravel-datamapper/wiki/Relationships) for more information. |
`@Versioned` | | `@Column`