We tried to create annotations that are as close as possible to the Laravel Schema Builder and Eloquent syntax.

### Class Annotations

Annotation | Description
--- | ---
`@Entity` |
`@ValueObject` | alias of `@Embeddable`
`@Embeddable` |
`@Versionable` |
`@Table` | `name`
`@SoftDeletes` |
`@Timestamps` |
`@Dates` | `attributes` not supported yet / derived from `@Attribute`?
`@Touches` | `relations`
`@Casts` | `attributes` not supported yet / derived from `@Attribute`?
`@With` | `relations` not supported yet
`@MorphClass` | `name` not supported yet

### Property Annotations

Annotation | Description
--- | ---
`@Attribute` | See [Relation Annotation](https://github.com/markusjwetzel/laravel-datamapper/wiki/Relation-Annotation) for more information.
`@Embedded` |
`@Relation` | See [Attribute Annotation](https://github.com/markusjwetzel/laravel-datamapper/wiki/Attribute-Annotation) for more information.
`@Versioned` |
`@Id` |