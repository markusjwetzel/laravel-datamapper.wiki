We tried to create annotations that are as close as possible to the Laravel Schema Builder and Eloquent syntax.

### Class Annotations

Annotation | Description
--- | ---
`@Entity` |
`@Embeddable` |
`@Versionable` |
`@Table` | `name`
`@SoftDeletes` |
`@Timestamps` |
`@Hidden` | `attributes`
`@Visible` | `attributes`
`@Fillable` | `attributes`
`@Guarded` | `attributes`
`@Touches` | `relations`
`@With` | `relations` ???
`@MorphClass` | `name` ???

### Property Annotations

Annotation | Description
--- | ---
`@Id` |
`@GeneratedValue` | `strategy`
`@Embedded` |
`@Versioned` |

#### Attributes

Annotation | Description
--- | ---
`@BigIncrements` |
`@BigInteger` |
`@Binary` |
`@Boolean` |
`@Char` | Optional option `length`.
`@Date` |
`@DateTime` |
`@Decimal` | Options `scale` and `precision`.
`@Float` |
`@Increments` |
`@Integer` |
`@LongText` |
`@MediumText` |
`@SmallInteger` |
`@String` | Optional option `length`.
`@Text` |
`@Time` |

#### Relations

Annotation | Description
--- | ---
`@BelongsTo` | Create column `{relatedname}_id`.
`@BelongsToMany` | Create pivot table with columns `{relatedname}_id` and `{thisname}_id`.
`@HasMany` |
`@HasManyThrough` |
`@HasOne` |
`@MorphMany` |
`@MorphOne` |
`@MorphTo` | Create columns `{morphname}_id` and `{morphname}_type`.
`@MorphToMany` | Create pivot table with columns `{morphname}_id`, `{morphname}_type` and `{thisname}_id`.