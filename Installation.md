# Installing the Framework

## Downloading:
First of you would want to install our framework into your project.
Begin by heading to the [releases section](https://github.com/ThomasBeHappy/PHP-Utilities/releases) over here you can download the latest version. It is recommended to always use the latest stable.

After downloading the framework you would want to insert this into your project, unzip the framework and put the folders in your project.
You will also want to put the autoloader.php file in your own PHP folder, this file makes sure that the framework is always loaded into your files.
(It is highly recommended that you put all your backend PHP files in 1 folder named "PHP", this helps with organizing. if you do use multiple folders you will want to copy the autoloader.php into these folders and edit as needed.)

## Configuration
After downloading the framework we get on to configuration the framework to our needs. 

Open up the configuration file in the config folder, this file contains all the configurations for the framework. This should be pretty straight forward. But if not here are some explanations on what each setting does.

`
// DATABASE
    public static string $Database_host = "example.com";
    public static string $Database_username = "username";
    public static string $Database_password = "12345";
    public static string $Database_port = "21";
    public static string $Database_database = "database";

    // TABLES
    public static string $UserTable = "users";

    // MAIL SERVICE
    public static string $Mail_host = "smtp1.example.com;smtp2.example.com"; // Specify main and backup SMTP servers
    public static bool $Mail_SMTPAuth = true; // Enable SMTP authentication
    public static string $Mail_Username = "user@example.com"; // SMTP username
    public static string $Mail_Password = "secret"; // SMTP password
    public static string $Mail_SMTPSecure = PHPMailer::ENCRYPTION_STARTTLS; // Enable TLS encryption `PHPMailer::ENCRYPTION_SMTPS` encouraged
    public static int $Mail_Port = 587; // TCP port to connect to, use 465 for `PHPMailer::ENCRYPTION_SMTPS` above
`

Now you are ready to use the framework! Enjoy!