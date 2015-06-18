We tried to create annotations that are as close as possible to the Laravel Schema Builder and Eloquent syntax.

### Class Annotations

Annotation | Description
--- | ---
`@Entity` | `morphClass` `touches` `with`
`@ValueObject` | alias of `@Embeddable`
`@Embeddable` |
`@Versionable` |
`@Table` | `name`
`@SoftDeletes` |
`@Timestamps` |

### Property Annotations

Annotation | Description
--- | ---
`@Column` | See [Columns](https://github.com/markusjwetzel/laravel-datamapper/wiki/Columns) for more information.
`@Embedded` |
`@Relation` | See [Relationships](https://github.com/markusjwetzel/laravel-datamapper/wiki/Relationships) for more information.
`@Versioned` |
`@Id` |