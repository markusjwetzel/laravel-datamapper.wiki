```Notice: This article is only relevant if you want to extend this package.```

The annotations of a class are compiled to a PHP array first. The equivalent JSON representation would look like the following:

```javascript
{
    table: 'user',
    timestamps: true|false,
    softdeletes: true|false,
    versionable: true|false,
    columns: {
        id: {
            type: 'integer',
            primary: true|false,
            index: true|false,
            unique: true|false,
            options: {
                nullable: true|false,
                default: 'defaultString',
                unsigned: true|false,
                length: 100,
                precision: 10,
                scale: 5
            }
        },
        ...
    },
    embeddeds: {
        address: {
            embeddedClass: 'Acme\Models\Address'
            attributes: ['street', 'city']
        }
        email: {
            embeddedClass: 'Acme\Models\Email'
            attributes: ['email']
        }
        ...
    },
    attributes: ['first_name', 'last_name'],
    relations: {
        avatar: {
            type: 'hasOne',
            relatedClass: 'Acme\Models\Avatar',
            options: {
                ...
            }
        },
        ...
    }
}
```