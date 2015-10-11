## Test Installation
## Windows 7 Environment
Windows 7
Apache  2.4.16
PHP 5.6.12


1. Install SQL server Express.
2. Make sure MS Visual to Studio 10 to Service Pack 1
3. Set path, for PHP session id info in config.php $config['cookie_path'] = 'c:\Apache24\sessions';
4. httpd.conf set  `LoadModule rewrite_module` and `modules/mod_rewrite.so`
5. httpd.conf set   `AllowOverride All` (So the .htaccess rules can be applied)

## Ubuntu 14.04

1. Install Nginx - ```sudo apt-get install nginx```
2. Install ODBC components ```sudo apt-get install nginx tdsodbc libmyodbc php5-odbc freetds-bin unixodbc odbcinst1debian2 odbcinst libodbc1 php5-sybase libsybdb5 freetds-common sqsh lesstif2 unixodbc-bin libodbcinstq4-1 unixodbc-dev freetds-dev libct4```
3. Install EASOL Dashboard source to /var/www/html
4. Follow Fabio's instructions:  http://ubuntuforums.org/showthread.php?t=1098688

freetds.conf:
```
[easol]
  host = servername.host.example.com
  tds version = 7.1
  port = 1433
```
odbc.ini:
```
[easol]
Description             = EASOL Development Server
Driver                  = freetds
Database                = easol_dev
Servername              = easol
```
odbcinst.ini:
```
[FreeTDS]
[freetds]
Description     = MS SQL database access with Free TDS
Driver          = /usr/lib/i386-linux-gnu/odbc/libtdsodbc.so
Setup           = /usr/lib/i386-linux-gnu/odbc/libtdsS.so
fileusage=1
dontdlclose=1
UsageCount=1
```

(check your server for the path to libtdsodbc.so and chmod +x the file)
(check your server for the path to libtdsS.so and chmod +x the file)

database.php:

```
<?php
defined('BASEPATH') OR exit('No direct script access allowed');

$active_group = 'mssql';
$query_builder = TRUE;

/* Connect MSSQL Server*/
$db['mssql']['dsn'] = '';
$db['mssql']['hostname'] = 'easol';
$db['mssql']['username'] = 'username@server';
$db['mssql']['password'] = 'password';
$db['mssql']['database'] = 'database';
$db['mssql']['dbdriver'] = 'odbc';
$db['mssql']['dbprefix'] = '';
$db['mssql']['pconnect'] = FALSE;
$db['mssql']['db_debug'] = TRUE;
$db['mssql']['cache_on'] = FALSE;
$db['mssql']['cachedir'] = '';
$db['mssql']['char_set'] = 'utf8';
$db['mssql']['dbcollat'] = 'utf8_general_ci';
$db['mssql']['swap_pre'] = '';
$db['mssql']['autoinit'] = TRUE;
$db['mssql']['stricton'] = FALSE;
$db['mssql']['port'] = 1433;
```