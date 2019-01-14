MySqliWrapper has a specific class for storing each of your MySql connections. 

## Creating a new [MySqlConnection](https://github.com/nathan-fiscaletti/mysqli-wrapper/blob/master/src/MySqliWrapper/MySqlConnection.php)

To register a new MySqlConnection use the Database class. This class is used to store Connections as well as give some rudimentary access to generating [Models](https://github.com/nathan-fiscaletti/mysqli-wrapper/blob/master/src/MySqliWrapper/Model.php) and [QueryBuilders](https://github.com/nathan-fiscaletti/mysqli-wrapper/blob/master/src/MySqliWrapper/QueryBuilder.php).

```php
use MySqliWrapper\DataBase;

DataBase::register(
    // The name of the connection. This will be
    // used later within your Models and QueryBuilders 
    // to determine which Connection to use.
    'main', 

    // The MySqlConnection object itself.
    new MySqlConnection(
        'hostname',
        'username',
        'password',
        'database',
        3306
    )
);
```

## Retrieving the MySqlConnection

You can later retrieve this connection using the same class.

```php
$connection = DataBase::get('main');
```