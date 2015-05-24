The annotations of a class are compiled to a PHP array first. The equivalent JSON representation would look like the following:

```javascript
{
    'table': 'user',
    'timestamps': true|false,
    'softdeletes': true|false,
    'versionable': true|false,
    'columns': {
        'id': {
            'type': 'integer',
            'primary': true|false,
            'index': true|false,
            'unique': true|false,
            'options': {
                'nullable': true|false,
                'default': 'defaultString',
                'unsigned': true|false,
                'length': 100,
                'precision': 10,
                'scale': 5
            }
        },
        ...
    },
    'embeddeds': {
        'address': ['street', 'city'],
        'email': ['email'],
        ...
    },
    'attributes': ['first_name', 'last_name'],
    'relations': {
        'avatar': {
            'type': 'hasOne',
            'related': 'Namespace\Avatar',
            'options': {
                ...
            }
        },
        ...
    }
}
```