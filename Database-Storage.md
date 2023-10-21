## Requirements
In order to use one of the provided database storage drivers, ensure these requirements are met.

* Have the [PDO extension](https://www.php.net/manual/en/book.pdo.php) installed.
* Have the required [PDO driver](https://www.php.net/manual/en/pdo.drivers.php) for your database type installed and enabled.   
    * For MySQL: [Driver](https://www.php.net/manual/en/ref.pdo-mysql.php)
    * For PostgreSQL: [Driver](https://www.php.net/manual/en/ref.pdo-pgsql.php)
    * For SQLite: [Driver](https://www.php.net/manual/en/ref.pdo-sqlite.php)
    * For SQL Server: [Driver](https://www.php.net/manual/en/ref.pdo-sqlsrv.php) or [ODBC driver](https://www.php.net/manual/en/ref.pdo-odbc.php)

## Table Schemas
The standard database schemas for each driver, which consist of tables for storing challenge data and timeouts, can be found at the links below. You are free to add extra columns to these tables if needed. However, it's important to leave all the columns in the default schemas as they are when using the provided database drivers. 

The tables may also be renamed. When doing so, make sure to update the table names in the configuration accordingly ([`validation.attempts.storage.options.table`](Configuration#validationattemptsstorageoptionstable) and [`session.options.table`](Configuration#sessionoptionstable)).

**Schemas:**

- [MySQL schema](https://github.com/fabianwennink/IconCaptcha-PHP/blob/d46a4b2e793612412944f3d264fde45d5f2a3fbc/sql/mysql.sql)

- [PostgreSQL schema](https://github.com/fabianwennink/IconCaptcha-PHP/blob/d46a4b2e793612412944f3d264fde45d5f2a3fbc/sql/postgres.sql)

- [SQLite schema](https://github.com/fabianwennink/IconCaptcha-PHP/blob/d46a4b2e793612412944f3d264fde45d5f2a3fbc/sql/sqlite.sql)

- [Postgres schema](https://github.com/fabianwennink/IconCaptcha-PHP/blob/d46a4b2e793612412944f3d264fde45d5f2a3fbc/sql/sqlserver.sql)

## Configuration
In order to use a database to store captcha data, you must specify the connection details to your database in the [`storage.connection`](Configuration#storageconnection) configuration option. Ensure that you also specify the driver matching your database in the [`storage.driver`](Configuration#storagedriver) option. 

### MySQL / PostgreSQL / SQL Server
Configuration for MySQL, PostgreSQL, and SQL Server follows the same approach. The connection details must be specified in the `connection` array. The default drivers only accept the `host`, `port`, `database`, `username` and `password` details to build a connection string. If your connection is more complex, you also have the option to specify the connection string manually using the `url` option. When using a custom connection string, the other connection details will be disregarded.

```php
'storage' => [
    // ...
    'connection' => [
        // 'url' => '<connection string>', 
        'host' => '127.0.0.1',
        'port' => 3306,
        'database' => 'db',
        'username' => 'root',
        'password' => '',
    ],
    // ...
],
```

### MySQL
The MySQL driver uses the default connection options mentioned above. Alternatively, you may use a connection string:

```php
'connection' => [
    'url' => 'mysql:host=127.0.0.1;port=3306;dbname=db',
],
```

### PostgreSQL
The PostgreSQL driver uses the default connection options mentioned above. Alternatively, you may use a connection string:

```php
'connection' => [
    'url' => 'pgsql:host=127.0.0.1;port=3306;dbname=db',
],
```

### SQL Server / OBDC
The SQL Server driver uses the default connection options mentioned above. Alternatively, you may use a connection string:

```php
'connection' => [
    'url' => 'sqlsrv:Server=127.0.0.1,1433;Database=db',
],
```

If your application uses the `odbc` driver instead of the `sqlsrv` driver, you can configure this by either setting `storage.connection.odbc` to the driver name or specifying the alternative connection string:

```php
'connection' => [
    // ...
    'odbc' => '{SQL Server}',
],

// or

'connection' => [
    'url' => 'odbc:Driver={SQL Server};Server=127.0.0.1,1433;Database=db',
],
```

### SQLite
If you wish to use SQLite, you must simply specify the path to your database file. This path must be an absolute path. Alternatively, you may also store data in memory with SQLite. This is not advised, but can be configured using `:memory:` instead.

```php
'connection' => [
    'database' => 'path\to\your\database.sqlite',
],
```

### Existing PDO connection
Instead of having to define connection details and establish a new database connection with PDO, you also have the option to provide an already open PDO connection. Just make sure that the object you provide in the option is, in fact, a valid PDO object.

```php
'storage' => [
    // ...
    'connection' => $database // Must be a PDO object.
]
```

## Custom database storage driver
If you wish to create your own PDO storage driver, ensure that your custom class extend the `PDOConnector` class and implements all required functions. The constructor of the will receive all details specified in the [`storage.connection`](Configuration#storageconnection) option.

To enable your custom storage driver, update the [`storage.driver`](Configuration#storagedriver) configuration option to use your class.

```php
'storage' => [
    'driver' => \Path\To\YourDatabaseConnector::class,
    // ...
],
```

The code snippet below shows an example driver implementing the `PDOConnector` base class.

```php
use IconCaptcha\Storage\Database\PDOConnector;

class YourDatabaseConnector extends PDOConnector
{
    protected function createDsnString(array $config): string
    {
        // $host = $config['host']; // The $config parameter contains the connection details specified in the configuration.

        $dsn = "<connection string>"; // Specify your connection string.

        // ...

        return $dsn;
    }
}

```

Alternatively, if you are not using PDO, you can implement the `StorageInterface` as shown below. It's important to remember that when you do not use the `PDOConnector`, you will need to create your own drivers for storing session data (refer to [`session.driver`](Configuration#sessiondriver)) and timeouts (refer to [`validation.attempts.storage.driver`](Configuration#validationattemptsstoragedriver)) as well. The default drivers for these features are not compatible with a plain `StorageInterface` instance by default.

```php
use IconCaptcha\Storage\StorageInterface;

class YourDatabaseConnector implements StorageInterface
{
    public function connect()
    {
        // Connect with your database storage device.
        return $storageDevice;
    }
}
```