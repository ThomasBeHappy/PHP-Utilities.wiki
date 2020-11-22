# Explaining the Middleware Class
This page will be explaining what the Middleware function does and how it works with some examples

## Middleware
 
```php
class Middleware {
    public static function auth() {
        if(!Auth::check()) {
            header("Location: ". $_SERVER["HTTP_REFERER"]);
        }
        return false;
    }
}
```