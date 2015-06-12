This page documents the `@Relation` annotation. You can use all relationship types and all parameters of these types that are documented by the [Laravel documentation](http://laravel.com/docs/master/eloquent-relationships).

### 1. General Terms

Term | Description
--- | ---
local entity | The entity that is defined by this class.
local key | The column key that belongs to the local entity. This is sometimes described as `otherKey` in the Laravel documentation.
foreign entity | The related entity.
foreign key | The column key for the foreign entity.

_Note: The local and foreign column keys can reference a column in the local or foreign entity table or in case of many-to-many relations in a pivot table (more information see below)._

### 2. Types

In comparison to the Eloquent relationship methods every parameter of the `@Relation` annotation is named. This section shows you which parameter is mapped to which name. The third column No. in each table shows you the position of the parameter in the related Eloquent relationship method. All default values for keys or table names are the same as in Eloquent.

#### 2.1 One-To-One

##### 2.1.1 hasOne

No. | Name | Description
--- | --- | ---
1 | `foreignEntity` |
2 | `foreignKey` |
3 | `localKey` |

##### 2.1.2 belongsTo

No. | Name | Description
--- | --- | ---
1 | `foreignEntity` |
2 | `foreignKey` |
3 | `localKey` |
4 | `relation` |

#### 2.2 One-To-Many

##### 2.2.1 hasMany

No. | Name | Description
--- | --- | ---
1 | `foreignEntity` |
2 | `foreignKey` |
3 | `localKey` |

##### 2.2.2 hasManyThrough

No. | Name | Description
--- | --- | ---
1 | `foreignEntity` |
2 | `throughEntity` |
3 | `localKey` |
4 | `throughKey` |

##### 2.2.3 belongsTo

_see section One-To-One_

#### 2.3 Many-To-Many

##### 2.3.1 belongsToMany

No. | Name | Description
--- | --- | ---
1 | `foreignEntity` |
2 | `pivotTable` |
3 | `foreignKey` |
4 | `localKey` |
5 | `relation` |
 | `inverse` |

### 3 Polymorphic Types

#### 3.1 One-To-One

##### 3.1.1 morphOne

No. | Name | Description
--- | --- | ---
1 | `foreignEntity` |
2 | `morphName` |
3 | `morphType` |
4 | `morphId` |
5 | `localKey` |

##### 3.1.2 morphTo

No. | Name | Description
--- | --- | ---
1 | `morphName` |
2 | `morphType` |
3 | `morphId` |

#### 3.2 One-To-Many

##### 3.2.1 morphMany

No. | Name | Description
--- | --- | ---
1 | `foreignEntity` |
2 | `morphName` |
3 | `morphType` |
4 | `morphId` |
5 | `localKey` |

##### 3.2.2 morphTo

_see section One-To-One_

#### 3.3 Many-To-Many: morphToMany <-> n morphedByMany/morphToMany(inverse)

##### 3.3.1 morphToMany

No. | Name | Description
--- | --- | ---
1 | `foreignEntity` |
2 | `morphName` |
3 | `pivotTable` |
4 | `foreignKey` |
5 | `localKey` |
6 | `inverse` |

##### 3.3.2 morphedByMany

_morphedByMany is just an alias of morphToMany. It has the same parameters except inverse, which is set to true._