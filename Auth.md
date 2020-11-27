## Explaining the Auth Class
This page will be explaining what every function does and how it works with some examples. 

### Attempt Function
This is what the Attempt function looks like:
```php
public static function attempt($username, $password, $remember = false) {
    $user = SQL::select("SELECT * FROM " . USER_TABLE . " WHERE username = ?", $username);
    if(!$user) {
        return false;
    }
    if(!password_verify($password, $user["password"])) { 
        return false; 
    }
    if($remember) {
        setcookie("loggedin", $user["id"], "86400 * 7"); 
    } 
    else {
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
$user = SQL::select("SELECT * FROM " . USER_TABLE . " WHERE username = ?", $username);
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
This is what the Check function looks like:
```php
public static function check() {
    if($_COOKIE["loggedin"] || $_SESSION["loggedin"]) {
        return true;
    }
    return false;
}
```
This function does a check if the user is logged in by checking if the cookies or the session variable is set. This will return true or false.

Now for the explanation:

```php 
public static function check() {
```
The name of the function is `check()`. This function does not have any parameters.
_Please note: `public` and `static` have been explained in the [attempt function](Auth#attempt-function)._

***

```php
if($_COOKIE["loggedin"] || $_SESSION["loggedin"]) {
    return true;
}
```
Inside of this _if-statement_ there is a check if `$_COOKIE["loggedin"]` or `$_SESSION["loggedin"]` is a defined variable. `$_COOKIE["loggedin"]` will be set if the user logged in with 'Remember me' ticked. `$_SESSION["loggedin"]` will be set if 'Remember me' has not been ticked (or has been excluded from the login form). If any of the conditions are true, we return `true`.

***

```php
return false;
```
If the last _if-statement_ was false, `return true;` will not be executed, but instead `return false;`. The reason it's ok that `return false;` is not in an _else-statement_ is because `return` will stop the function from executing anything that is below the return.

### User Function
This is what the User function looks like:
```php
public static function user() {
    if(!Auth::check()) {
        return false;
    }

    $user = SQL::select("SELECT * FROM " . USER_TABLE . " WHERE id = ?", (isset($_COOKIE["loggedin"]) ? $_COOKIE["loggedin"] : $_SESSION["loggedin"]));
        
    return $user; // In the end, return the user data
}
```
With this function you get all the data from the user that is currently logged in. 

Now for the explanation:

```php 
if(!Auth::check()) {
    return false;
}
```
Here we make use of the last function, the [Check Function](Auth#check-function). The _if-statement_ checks if `Auth::check()` (the Check function) returns `false`. If it does, we let the `User Function` return `false`, so it can't execute the rest of the function.

***

```php
$user = SQL::select("SELECT * FROM " . USER_TABLE . " WHERE id = ?", (isset($_COOKIE["loggedin"]) ? $_COOKIE["loggedin"] : $_SESSION["loggedin"]));
```
This line of code needs some extra explanation. You have seen the part `$user = SQL::select("SELECT * FROM " . USER_TABLE . " WHERE id = ?",` before, just a little bit different. However, this part: `(isset($_COOKIE["loggedin"]) ? $_COOKIE["loggedin"] : $_SESSION["loggedin"])` may not be familiar to you. 

That code is known as a _Shorthand if-else ternary operator_, meaning that it's a shorter version of an _if-else-statement_. It consists of 3 parts: `(part 1 ? part 2 : part 3)` 
Part 1 is the condition, so the condition of an _if-statement_, for example: `if(part 1) {`. If the output of that condition (part 1) is `true`, _part 2_ will be the result. If the condition outputs `false`, _part 3_ will be the result instead.

For a more detailed explanation on _Shorthand if-else ternary operators_, [Click Here](https://davidwalsh.name/php-shorthand-if-else-ternary-operators)

The value of `$user` will be the result of the [Select Function](SQL#select-function).

***

```php
return $user;
```

At the end of the function, we return `$user`. This means that the value of `$user` can be passed by running the function like: `$result = Auth::user()` from any file (where the class is loaded).

## Code Examples
This is how the [Attempt Function](Auth#attempt-function) can be used:
```php
<?php
if($_SERVER['REQUEST_METHOD'] == 'POST') {
    if(Auth::attempt()) {
        header("Location: home.php");
    }
}
?>
```

***

This is how the [Check Function](Auth#check-function) can be used _(also seen in the [User Function](Auth#user-function))_:
```php
<?php
if(!Auth::check()) {
    return false;
}
?>
```

***

This is how the [User Function](Auth#user-function) can be used:
```php
<?php
$user = Auth::user();
echo "Username:" . $user[1];
?>
```