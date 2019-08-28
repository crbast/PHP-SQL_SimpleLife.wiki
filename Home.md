# 📔 Documentation

## Use composer 🎶

### Installation

```bash
> composer install crbast/slsql
```

### Configuration

By default the configuration file is located in: `/vendor/crbast/slsql/src/Config.php`

It is possible to override this file by creating a configuration file in this way (no matter the path of the file):
***
**_Config.php_**
```php
<?php namespace slsql;

class Config
{
    const dbType = 'mysql',
    dbName = 'slsql_test',
    host = '127.0.0.1:3306',
    user = 'root',
    password = '123';
}
```
And include it in your `autoload`

### Have fun
Create your own models! **->** [Documentation - Model](https://github.com/CrBast/PHP-SQL_SimpleLife/wiki/Model)