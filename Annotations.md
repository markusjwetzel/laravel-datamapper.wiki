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
`@Dates` | `attributes` not supported yet / derived from `@Attribute`?
`@Touches` | `relations`
`@Casts` | `attributes` not supported yet / derived from `@Attribute`?
`@With` | `relations` not supported yet
`@MorphClass` | `name` not supported yet

### Property Annotations

Annotation | Description
--- | ---
`@Attribute` |
`@Embedded` |
`@Relation` |
`@Versioned` |

#### Attributes

Annotation | Description
--- | ---
`bigIncrements` |
`bigInteger` | Optional option `unsigned` and `autoIncrement`.
`binary` |
`boolean` |
`char` | Optional option `length`.
`date` |
`dateTime` |
`decimal` | Options `scale` and `precision`.
`float` |
`increments` |
`integer` | Optional option `unsigned` and `autoIncrement`.
`longText` |
`mediumText` |
`smallInteger` | Optional option `unsigned` and `autoIncrement`.
`string` | Optional option `length`.
`text` |
`time` |

#### Relations

Annotation | Description
--- | ---
`belongsTo` | Parameters: `related`, `foreignKey = null`, `otherKey = null`, `relation = null`.<br>Auto-create column `{relatedname}_id`.
`belongsToMany` | Parameters: `related`, `table = null`, `foreignKey = null`, `otherKey = null`, `relation = null`, `dominant = false`.<br>Auto-create pivot table with columns `{relatedname}_id` and `{thisname}_id`.
`hasMany` | Parameters: `related`, `foreignKey = null`, `localKey = null`.
`hasManyThrough` | Parameters: `related`, `through`, `firstKey = null`, `secondKey = null`.
`hasOne` | Parameters: `related`, `foreignKey = null`, `localKey = null`.
`morphedByMany` | Parameters: `related`, `name`, `table = null`, `foreignKey = null`, `otherKey = null`<br>Auto-create pivot table with columns `{morphname}_id`, `{morphname}_type` and `{thisname}_id`.
`morphMany` | Parameters: `related`, `name`, `type = null`, `id = null`, `localKey = null`.
`morphOne` | Parameters: `related`, `name`, `type = null`, `id = null`, `localKey = null`
`morphTo` | Parameters: `name = null`, `type = null`, `id = null`.<br>Auto-create columns `{morphname}_id` and `{morphname}_type`.
`morphToMany` | Parameters: `related`, `name`, `table = null`, `foreignKey = null`, `otherKey = null`, `inverse = false`.<br>Auto-create pivot table with columns `{morphname}_id`, `{morphname}_type` and `{thisname}_id`.