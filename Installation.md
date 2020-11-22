## Installing the Framework

### Downloading:
First, you would want to install our framework into your project.
Begin by heading to the [releases page](https://github.com/ThomasBeHappy/PHP-Utilities/releases). Here you can download the latest version. It is recommended to always use the latest stable version.

After downloading the framework you have to insert it into your project by unzipping the framework and putting the folders in your project.
Make sure to put the `autoloader.php` file in your own PHP folder. This file makes sure that the framework is always loaded on every page.
(It is highly recommended that you put all your backend PHP files in 1 folder named "PHP", because this helps with organizing. If you use multiple folders you will have to copy `autoloader.php` into these folders and edit as needed.)

### Configuration
After downloading the framework we get on to configuring the framework to your needs. 

Open up the configuration file in the config folder. This file contains all the configurations for the framework. This should be pretty straight forward. In case you have trouble understanding, here are some explanations on what each setting does.

This is what the configurations file looks like.
```php
    public static string $Database_host = "example.com";
    public static string $Database_username = "username";
    public static string $Database_password = "12345";
    public static string $Database_port = "21";
    public static string $Database_database = "database";

    public static string $UserTable = "users";

    public static string $Mail_host = "smtp1.example.com;smtp2.example.com"; 
    public static bool $Mail_SMTPAuth = true; 
    public static string $Mail_Username = "user@example.com";
    public static string $Mail_Password = "secret"; 
    public static string $Mail_SMTPSecure = PHPMailer::ENCRYPTION_STARTTLS; 
    public static int $Mail_Port = 587;
```

**The explanation:**

Database Configurations:
- Database_host: This leads to the host of your database, most of the time this would be localhost if you have got the database on the same server.
- Database_username: The username of your database connection.
- Database_password: The password of your database connection.
- Database_port: The port your SQL server runs on, leave this at 21 if you don't know.
- Database_database: The database to connect to. (We will provide multiple database functionality later on)
- UserTable: The table that your users are stored in, we recommend keeping this as default, but you can change this as you wish.

The next part might be very difficult for some to understand. If you have no understanding about mail servers, we recommend you look up how it works before working with this.

Mail Configurations:
- Mail_host: The host of your mail server.
- Mail_SMTPAuth: Use SMTP Authorization?
- Mail_Username: Username of your email account.
- Mail_Password: Your email password.
- Mail_SMTPSecure: The encryption type to use.
- Mail_Port: The port to connect to.

Now you are ready to use the framework! Enjoy!