## Explaining the Middleware Function
This page will be explaining what the Middleware function does and how it works with some examples

### Middleware
This is how the function looks like.
 
```php
public static function auth() {
    if(!Auth::check()) {
        header("Location: ". $_SERVER["HTTP_REFERER"]);
    }
    return false;
}
```
First up we check if the authentication returns true.



```php
if (!Auth::check()) {
```

If the if statement returns true the user is sent back to the previous page.