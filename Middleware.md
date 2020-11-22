## Explaining the Middleware Function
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
This function checks if the authentication returns false. If it does it sends the user back to the previous page.
If the `!Auth` returns true it gets send to the next page.
<br><br>
First, let's Define the Function.

***

```php
public static function auth() {
```

***

Next lets check if the `!Auth` returns true.
```php
if (!Auth::check()) {
```

***

If the `!Auth` returns true sent the user to the next page.
```php
header("Location: ". $_SERVER["HTTP_REFERER"]);
```

***

If the if statement returns true the user is sent back to the previous page.