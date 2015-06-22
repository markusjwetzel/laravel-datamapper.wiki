This page documents the `@Relation` annotation. You can use all relationship types and all parameters of these types that are documented by the [Laravel documentation](http://laravel.com/docs/master/eloquent-relationships).

### 1. General Terms

Terms used for relation sides:

* `owning side`: The side of the relation that contains the relation information (e. g. in a 1-to-1 relation the owning side is the side that contains the foreign key).
* `inversed side`: The other side of the relation.

Terms used for entities and keys:

* `related` Something named 'related' belongs to the related entity.
* `local` Everything (entity, column key etc.) that refers to the entity, which is defined by this class, is named local (i. e. local entity or local key).
* `foreign` The term related is used for columns in a table that do not refer to the table's model.

Example: `localForeignKey` refers to a key that is not in the local table (thus it is foreign in another table), but refers to the local entity.

### 2. Types

In comparison to the Eloquent relationship methods every parameter of the `@Relation` annotation is named. This section shows you which parameter is mapped to which name. The third column No. in each table shows you the position of the parameter in the related Eloquent relationship method. All default values for keys or table names are the same as in Eloquent.

#### hasOne

*used for 1-to-1 relations (inversed side)*

No. | Name | Description
--- | --- | ---
1 | `relatedEntity` |
2 | `localForeignKey` |
3 | `localKey` |

#### hasMany

*used for 1-to-n relations (inversed side)*

No. | Name | Description
--- | --- | ---
1 | `relatedEntity` |
2 | `localForeignKey` |
3 | `localKey` |

#### hasManyThrough

*used for 1-to-n relations (inversed side)*

No. | Name | Description
--- | --- | ---
1 | `relatedEntity` |
2 | `throughEntity` |
3 | `localForeignKey` |
4 | `throughForeignKey` |

#### belongsTo

*used for 1-to-1 and 1-to-n relations (owning side)*

No. | Name | Description
--- | --- | ---
1 | `relatedEntity` |
2 | `relatedForeignKey` |
3 | `localKey` |
4 | `relation` |

This relation type auto-creates a column `{relatedName}_id` in the local table.

#### belongsToMany

*used for n-to-n relations (owning and inversed side)*

No. | Name | Description
--- | --- | ---
1 | `relatedEntity` |
2 | `pivotTable` |
3 | `relatedPivotKey` |
4 | `localPivotKey` |
5 | `relation` |
 | `inverse` |

This relation type auto-creates a pivot table with columns `{relatedName}_id` and `{localName}_id`.

### Polymorphic Types

#### morphOne

*used for 1-to-1 relations (inversed side)*

No. | Name | Description
--- | --- | ---
1 | `relatedEntity` |
2 | `morphName` |
3 | `morphType` |
4 | `morphId` |
5 | `localKey` |

#### morphMany

*used for 1-to-n relations (inversed side)*

No. | Name | Description
--- | --- | ---
1 | `relatedEntity` |
2 | `morphName` |
3 | `morphType` |
4 | `morphId` |
5 | `localKey` |

#### morphTo

*used for 1-to-1 and 1-to-n relations (owning side)*

No. | Name | Description
--- | --- | ---
1 | `morphName` |
2 | `morphType` |
3 | `morphId` |

This relation type auto-creates the columns `{morphName}_id` and `{morphName}_type` in the local table.

#### morphToMany

*used for n-to-n relations (owning side and inversed side)*

No. | Name | Description
--- | --- | ---
1 | `relatedEntity` |
2 | `morphName` |
3 | `pivotTable` |
4 | `relatedPivotKey` |
5 | `localPivotKey` |
6 | `inverse` |

This relation type auto-creates a pivot table with columns `{morphName}_id`, `{morphName}_type` and `{localName}_id`.

#### morphedByMany

*used for n-to-n relations (inversed side)*

morphedByMany is just an alias of morphToMany. It has the same parameters except inverse, which is set to true.