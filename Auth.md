## Explaining the Auth Class
This page will be explaining what every function does and how it works with some examples. 

### Attempt Function
This is what the Attempt function looks like:
```php
public static function attempt($username, $password, $remember = false) {
        $user = SQL::select("SELECT * FROM " . Configuration::$UserTable . " WHERE username = ?", $username);
        if(!$user) {
            return false;
        }
        if(!password_verify($password, $user["password"])) { 
            return false; 
        }
        if($remember) {
            setcookie("loggedin", $user["id"], "86400 * 7"); 
        } else {
            $_SESSION["loggedin"] = $user["id"]; 
        }
        return true;
    }
```

Let's go through every line of code to explain what it does.

Defining the function:
```php 
public static function attempt($username, $password, $remember = false) {
```
This function (and all other functions) have `public` and `static` in front of it. `public` means it it accessible from any file (if the class has been required or included). `static` means that the function can be called without the class needing to be initialized. 

```php
$user = SQL::select("SELECT * FROM " . Configuration::$UserTable . " WHERE username = ?", $username);
```
This makes use of the SQL class. More information on that [here](SQL#select-function). `SQL::select` returns a value, which will be the value of a new variable `$user`.

### Check Function