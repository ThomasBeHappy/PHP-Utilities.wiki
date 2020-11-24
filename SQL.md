## Explaining the SQL Class
This page will be explaining what every function does and how it works with some examples.

### Select Function
This is what the Attempt function looks like:
```php
public static function select($query, ...$values) {
        $conn = Database::connect();

        if($stmt = $conn->prepare($query)) {

            if($values != null) { // Do we have any parameters?

                $types = ""; // This is our types array, this will be more explained later.

                foreach ($values as $value) { // go through our given parameters, this is an array that contains all our parameters, so $id, $name are all in this.
                    if (is_float($value)) { // Is it a number?
                        $types .= "i"; // Yes? Add a i to the types string (i means that its a number variable, this is important for the database to know)
                    }else {
                        $types .= "s"; // No? add a s to the types string (s means that it is a text variable)
                    }
                }
                $ref = new ReflectionClass("msqli_stmt");
                $method = $ref->getMethod("bind_param");
                $params = array_merge($types, $values);
                $method->invokeArgs($stmt, $params); // This is a pretty complicated function and we highly suggest going to the PHP documentation for this one, 
                // but a simple explanation is that we give it the parameters and what the types are of those parameters. https://www.php.net/manual/en/mysqli-stmt.bind-param.php
            }
            $stmt->execute(); // Execute our SQL code with the parameters in the ? places now.

            if($result = $stmt->get_result()->fetch_all(PDO::FETCH_ASSOC)) { // Do we have a result, if so then put that in the $result variable.
                return $result; // Return the result back to the place this was called from
            }
            return false; // We had no results! Give it a false back
        }
        return false; // Something went wrong!
    }
```
This function will make a connection with our database and run the SQL code we give it, if we give it parameters it will include those in the SQL statement. This function returns the result in an array.

Let's dissect the code to explain what it does.

Defining the function:

```php 
public static function select($query, ...$values) {
```
This function (and all other functions) have `public` and `static` in front of it. `public` means it it accessible from any file (if the class has been required or included). `static` means that the function can be called without the class needing to be initialized. The `...$values` parameter is a mixed value, this combines any parameters you give it after the query into an array. This means you can give it your `$username`, `$password`, `$email`, etc and it will combine them into an array for you.

***

```php
$conn = Database::connect(); // Make a connection with the Database
```

Over here we make a connection with our database and store said result inside our `$conn` variable.

***

```php
if($stmt = $conn->prepare($query)) { // Check if the querry is correct and there are no mistakes in it
```

Over here we check if the query we give is a correct query. If it isn't the prepare function gives back false. But if it is correct it will store the query inside of the `$stmt` variable along with the stmt class.

***

```php
if($values != null) {
```

Here we check if we got any mixed variables that have been passed to the function.

***

```php
$types = "";
```

We make a types variable, why we make this will be explained a little further down.

***

```php
foreach ($values as $value) {
```

Here we start looping through all of the variables that the ...$values currently contains.

***

```php
if (is_float($value)) {
```

Here we check if the variable given is a number, if so lets continue.

***

```php
$types .= "i";
```

if it is a number we add an `i` to our types variable. `i` here stands for `Integer`, meaning it is a number. Why we need this is explained a little more down.

***

```php
$types .= "s";
```

If it is not a number we add an `s` to our types variable. `s` here stands for `String`, meaning it is a string. Why we need this is explained a little more down.