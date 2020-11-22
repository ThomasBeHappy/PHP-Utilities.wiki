## Explaining the Middleware Class
This page will be explaining what the Middleware function does and how it works with some examples

### Auth Function
This is how the auth check function looks like.
 
```php
public static function auth() {
    if(!Auth::check()) {
        header("Location: ". $_SERVER["HTTP_REFERER"]);
    }
    return false;
}

***

```
This function checks if the user going to a page using this function is logged in. If the user isn't logged in the user gets redirected back to the page he was originally on. If the user is logged in however, the function returns false and the user can stay.

***

Let's dissect the code to explain what it does.

Defining the function:

```php
public static function auth() {
```
This function (and all other functions) have `public` and `static` in front of it. `public` means it is accessible from any file (if the class has been required or included). `static` means that the function can be called without the class needing to be initialized.

***

```php
if (!Auth::check()) {
```
This line will go to our Auth class and check if the user is logged in. This function is explained in the [Auth](https://github.com/ThomasBeHappy/PHP-Utilities/wiki/Auth#check-function) class page.

***

```php
header("Location: ". $_SERVER["HTTP_REFERER"]);
```
This line will refer the user back to the page he came from. $_SERVER["HTTP_REFERER"] here stores the last page the user was on.

***

```php
return false;
```
If the user is logged in, then we will just return false and let the user stay.

***

**Code example**

***

Here is an example of how this would be used

```php
<?php
Middleware::auth();
?>

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Admin Panel</title>
</head>
<body>
    <h1>On this page I am logged in!</h1>
</body>
</html>
```