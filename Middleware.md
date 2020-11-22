## Explaining the Middleware Function
This page will be explaining what the Middleware function does and how it works with some examples

### Middleware Function
This is how the function looks like.
 
```php
public static function auth() {
    if(!Auth::check()) {
        header("Location: ". $_SERVER["HTTP_REFERER"]);
    }
    return false;
}
```
This function checks if the authentication returns false. If it does it sends the user back to the previous page.
If the `!Auth` returns true it gets send to the next page.
<br>
test
```php
if (!Auth::check()) {
```

If the if statement returns true the user is sent back to the previous page.