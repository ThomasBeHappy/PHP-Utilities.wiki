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
This function attempts to log in. It requires 3 parameters, but one is optional (explained below). The function will return `true` or `false`, depending on if the attempt to log in succeeds. 

Let's dissect the code to explain what it does.

Defining the function:
```php 
public static function attempt($username, $password, $remember = false) {
```
This function (and all other functions) have `public` and `static` in front of it. `public` means it it accessible from any file (if the class has been required or included). `static` means that the function can be called without the class needing to be initialized. The last parameter `$remember = false` defaults to the value `false`, so adding a 'remember me' check in your form is not required if you don't want to use that.

***

```php
$user = SQL::select("SELECT * FROM " . Configuration::$UserTable . " WHERE username = ?", $username);
```
This makes use of the SQL class. More information on that [here](SQL#select-function). `SQL::select` returns a value, which will be the value of a new variable `$user`.

***

```php
if(!$user) {
    return false;
}
```
Here we check if `$user` has a value of false or if it doesn't have any value. If the latter is true, we return false.

***

```php
if(!password_verify($password, $user["password"])) { 
    return false; 
}
```
In this part we verify the password the user submitted with the selected users hashed password. If the passwords don't match, it will output false, thus returning false.

***

```php
if($remember) {
    setcookie("loggedin", $user["id"], "86400 * 7"); 
} else {
    $_SESSION["loggedin"] = $user["id"]; 
}
```
Here we check if the 'remember me' box has been selected. If it has, we set a cookie with the name `loggedin`. We give it the value of the users id. The third parameter, `"86400 * 7"`, is for when the cookie expires in seconds. 86400 seconds is equal to one day. Multiply that by 7 and the cookie expires for one week.

***

```php
return true;
```
At the end of the function we return true to signify that the function has gone well.

### Check Function