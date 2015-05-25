```Notice: This article is only relevant if you want to extend this package.```

This package uses Doctrine DBAL (instead of the Laravel Schema Builder) for creating, updating and dropping database tables.

### Why Doctrine DBAL over Laravel Schema Builder?

The Laravel Schema Builder only offers the `change()` function to update only a specific column, but without updating indexes. Doctrine DBAL offers the `diffTable()` function to compare an old database schema with a new one. This makes it very easy to update an existing database table. We can update all columns (and its indexes) of a table with one function.
Furthermore the Laravel Schema Builder wraps Doctrine DBAL for the `change()` function, so Doctrine DBAL is already used by Laravel and we only have to extend the Laravel implementation of Doctrine DBAL.

### Unsupported column types

We try to support all column types defined by the Laravel Schema Builder. Unfortunately there are a few columns that are not supported by Doctrine DBAL. By now you cannot use the following column types with annotations:

- `tinyInteger`
- `mediumInteger`
- `enum`
- `double`
- `json`
- `jsonb`

As we have already pointed out Laravel also uses Doctrine DBAL, so these column types are not supported by the `change()` function, too. In Addition the `change()` function does not support the `timestamp` and `char` column types.

### Adding custom column types

If you have to use one of the unsupported column types, please have a look at the following resources to implement a custom column type in Doctrine DBAL:

- http://doctrine-orm.readthedocs.org/en/latest/cookbook/mysql-enums.html (implementing ENUM column type)
- http://doctrine-orm.readthedocs.org/en/latest/cookbook/custom-mapping-types.html

### More information

You can get more information about the supported column types by Doctrine DBAL in the Doctrine DBAL docs:

- http://doctrine-dbal.readthedocs.org/en/latest/reference/types.html