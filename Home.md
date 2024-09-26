# Phinx Setup and Configuration for PHP with MySQL (Using UNIX Socket)

This guide covers the steps required to set up Phinx, a PHP database migration tool, with MySQL in a Linux environment using UNIX socket, including configuration and creating table relationships.

## Prerequisites
- **PHP 8.x**: Installed via XAMPP or manually.
- **Composer**: Installed for managing PHP dependencies.
- **MySQL**: Running through XAMPP.
- **Phinx**: Installed for database migrations.
- **UNIX Socket**: To connect PHP to MySQL.

## Step 1: Install XAMPP
1. Download the XAMPP installer:
    ```bash
    wget https://www.apachefriends.org/xampp-linux-x64-8.0.30-0-installer.run
    ```
2. Make the installer executable:
    ```bash
    chmod +x xampp-linux-x64-8.0.30-0-installer.run
    ```
3. Run the installer:
    ```bash
    sudo ./xampp-linux-x64-8.0.30-0-installer.run
    ```
4. Start XAMPP:
    ```bash
    sudo /opt/lampp/lampp start
    ```
5. go to applet/download then download xampp panel menu

  navigate to manage then add.  
 
 The launcher will be pinned to taskbar

## Step 2: Install PHP and Composer
1. Check PHP version:
    ```bash
    php -v
    ```
2. If PHP is not installed, install it:
    ```bash
    sudo apt install php8.1-cli
    ```
3. Install Composer:
    ```bash
    sudo apt install composer
    ```
4. Verify Composer installation:
    ```bash
    composer -v
    ```

## Step 3: Install Phinx
1. In your project directory, install Phinx using Composer:
    ```bash
    composer require robmorgan/phinx
    ```
2. Initialize Phinx:
    ```bash
    ./vendor/bin/phinx init --format=json
    ```
3. This creates a `phinx.php` configuration file in your project directory.

## Step 4: Configure Phinx for MySQL (UNIX Socket)
1. Open the `phinx.php` file and configure it for MySQL using UNIX socket:
    ```json
    {
        "paths": {
            "migrations": "%%PHINX_CONFIG_DIR%%/db/migrations",
            "seeds": "%%PHINX_CONFIG_DIR%%/db/seeds"
        },
        "environments": {
            "default_migration_table": "phinxlog",
            "default_environment": "development",
            "development": {
                "adapter": "mysql",
                "host": "localhost",
                "unix_socket": "/opt/lampp/var/mysql/mysql.sock",
                "name": "your_database_name",
                "user": "root",
                "pass": "",
                "port": "3306",
                "charset": "utf8"
            }
        },
        "version_order": "creation"
    }
    ```
2. Save the configuration file.
## Check MySQL Socket Path

To ensure you're using the correct MySQL socket path, follow these steps:

1. Open the MySQL terminal:
    ```bash
    /opt/lampp/bin/mysql -u root -p
    ```
2. Enter your MySQL root password when prompted.

3. Once you're in the MySQL monitor, check the socket path using the following query:
    ```sql
    SHOW VARIABLES LIKE 'socket';
    ```

4. The output will look something like this:
    ```
    +---------------+---------------------------------+
    | Variable_name | Value                           |
    +---------------+---------------------------------+
    | socket        | /opt/lampp/var/mysql/mysql.sock |
    +---------------+---------------------------------+
    1 row in set (0.002 sec)
    ```

5. Note the socket path `/opt/lampp/var/mysql/mysql.sock` and use this in your `phinx.php` configuration.


## Step 5: Create Migrations
1. Create a migration for the `assets` table:
    ```bash
    vendor/bin/phinx create CreateAssetsTable
    ```
2. Create a migration for the `maintenance_records` table:
    ```bash
    vendor/bin/phinx create CreateMaintenanceRecordsTable
    ```

## Step 6: Define Table Relationships in Migration
Open the generated migration files and define the schema. Example for creating an `assets` table and a `maintenance_records` table with a foreign key relationship:

### `CreateAssetsTable` Migration
```php
<?php
declare(strict_types=1);

use Phinx\Migration\AbstractMigration;

final class CreateAssetsTable extends AbstractMigration
{
    public function change(): void
    {
        $table = $this->table('assets', ['id' => false, 'primary_key' => ['id']]);
        $table->addColumn('id', 'integer', ['identity' => true]) ;
        $table->addColumn('item_code', 'string', ['limit' => 50])
              ->addColumn('name', 'string', ['limit' => 100])
              ->addColumn('cost', 'decimal', ['precision' => 10, 'scale' => 2])
              ->addColumn('image', 'string', ['limit' => 255, 'null' => true])
              ->addColumn('depreciation', 'decimal', ['precision' => 10, 'scale' => 2, 'null' => true])
              ->addTimestamps()
              ->create();

       $table = $this->table('maintenance_records');
       $table->addColumn('asset_id', 'integer')
            ->addColumn('maintenance_date', 'date')
            ->addColumn('defect', 'string', ['limit' => 255, 'null' => true])
            ->addForeignKey('asset_id', 'assets', 'id', ['delete'=> 'CASCADE', 'update'=> 'NO_ACTION'])
            ->create();
    }
}
```
## Step 7: Run Migrations
To apply the migrations and create the tables in your MySQL database:

```
vendor/bin/phinx migrate
```
## How to ReverseMigrations
Migrations can be reversed by being run down. This is the reverse of migrating up.
 The table previously created will be dropped, columns added will be removed, 
and the database will be returned to its initial pre-migration state.
```
./vendor/bin/phinx rollback
```
## How to Check Migration Status
As your application size increases, it is expected that your database migrations will increase. 
Due to this, at some point, you may wish to check the status of your migrations, to know which have been run, and which have not.

```
./vendor/bin/phinx status
```
## How to Drop a Table
You can easily use the drop method, followed by the save method to persist the change, on the Table object.

```
this->table('posts')->drop()->save();
```
## How to Rename a Table

```
table = $this->table('posts');

table->rename('articles')
    ->update();
```

# 2. Using Environment Variables
To use environment variables, you can create a ```.env ``` file in your project root and use a library like vlucas/phpdotenv to load these variables into your PHP application.

## Step 1: Install PHP Dotenv
You can install the phpdotenv package via Composer:

```
composer require vlucas/phpdotenv

```

## Step 2: Create a .env File
Create a .env file in your project root:

```
DB_HOST=
DB_NAME=
DB_USER=
DB_PASS=
DB_CHARSET=utf8
DB_UNIX_SOCKET=/opt/lampp/var/mysql/mysql.sock

```
## Step 3: Update db.php to Use Environment Variables
Modify your db.php to load and use the environment variables:

```
<?php
// Load the .env file
require_once __DIR__ . '/vendor/autoload.php';
$dotenv = Dotenv\Dotenv::createImmutable(__DIR__);
$dotenv->load();

// Set up the database connection from environment variables
$host = $_ENV['DB_HOST'];
$db = $_ENV['DB_NAME'];
$user = $_ENV['DB_USER'];
$pass = $_ENV['DB_PASS'];
$charset = $_ENV['DB_CHARSET'];

// Use unix_socket if specified
$dsn = isset($_ENV['DB_UNIX_SOCKET']) ? 
    "mysql:unix_socket={$_ENV['DB_UNIX_SOCKET']};dbname=$db;charset=$charset" :
    "mysql:host=$host;dbname=$db;charset=$charset";

$options = [
    PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
    PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
    PDO::ATTR_EMULATE_PREPARES => false,
];

try {
    $pdo = new PDO($dsn, $user, $pass, $options);
} catch (\PDOException $e) {
    throw new \PDOException($e->getMessage(), (int)$e->getCode());
}
?>

```
