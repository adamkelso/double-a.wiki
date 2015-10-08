# Enumerable

In several programming languages, such as Java, C#, and others, an Enum is a very useful data structure for situation where a simple hash are called for. Unfortunately, PHP has no Enums natively. In light of that, Enumerable is a simple trait that provides a few convenient methods to a class of constants.

## API

| Method | Returns |
|--------|--------------|
| Class::all() | An array of all class constants with the name as the index and its value as the index value. |
| Class::keys() | An array of all class constants with only the constant names. |
| Class::values() | An array of all class constant values. |
| Class::valueByStringKey($string) | The value of the named constant. Useful for dynamically calling a constant. |
| Class::keyByValue($value) | The string name of the constant with the matching value given. |

## Example Usage

```php
class Roles {
  use Enumerable;

  const Developer = 100;
  const Admin = 75;
  const Mediator = 50;
  const Customer = 25;
}

// Creating a user
$user = new User();
$user->role = Roles::Mediator;
$user->save();

// When a user is pulled from the database
if($user->role >= Roles::Mediator)
{
  // Allowed thing
}

// When we need to show the role in a UI
echo Roles::keyByValue($user->role);
```

