In several programming languages, such as Java, C#, and others, an Enum is a very useful data structure for situations where a simple hash is called for. Unfortunately, PHP has no Enums natively. In light of that, Enumerable is a simple trait that provides a few convenient methods to a class of constants.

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

  // We use integers with plenty of room in between so we have room to expand later, if needed.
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

## How is This Useful?

Enums are basically a hash of keys and values. The major difference between an associate array and an enumerable hash is that the enum is globally available and is unchanging. Because of this, IDEs can offer code completion when working with Enumerable classes.

Enums are incredibly useful in applications when a range of possible values are needed to delineate, but there isn't a big need for these values to be dynamic. In the example above, there are 4 role levels defined. Some applications require dynamic roles and permissions. However, most application do not. Most applications only require a handful of different levels and 4 integers can serve perfectly well to designate a hierarchy. We also included enough room between integers to add more roles if it turns out we need them in the future.

A more universal example may be for status. Say we have an application that takes orders. Each order can have one of a handful of statuses that have no need to be dynamic. The following example class can give an idea of the statuses and includes a short explanation of each.

```php
class OrderStatus
  use Enumerable;
  
  const Placed = 1;    // A customer has placed an order.
  const Confirmed = 2; // The warehouse has confirmed the order is received and fillable.
  const Warehouse = 3; // The warehouse is gathering the requested items for the order.
  const Packaged = 4;  // The order has been packaged up and is waiting for the courier.
  const Enroute = 5;   // The order has been shipped.
  const Delivered = 6; // The courier has confirmed the order's delivery.
  const Cancelled = 7; // The order has been cancelled for some reason.
}
```

In this class, there may never be more statuses required to define an order's place in the process. With only 7 different possible values, there is no need to make these dynamic via db table. By making them static values, the definition of these values can be seen from anywhere in the application.

### Can't You Just Use a String On The Order Object?

Yes, you can save a string on the order object in the DB, but there are couple problems with that; code smell and change.

####Change and Code Smell

What happens if the title of the status needs to change? Say the company manager decides we need to change the term 'enroute' to 'shipping'. In order to do that, we would need to run a DB query to update all instances of 'Enroute' to 'Shipping'. Instead, if we used an Enumerable class, we could abstract away the status title with an integer in the db. In the UI, we could use something like the following:

```php
// Assuming Laravel Blade syntax
@foreach($orders as $order)
    <tr>
        <td>{{ $order->id }}</td>
        <td>{{ OrderStatuses::keyByValue($order->status) }}</td>
        //... Other HTML
    </tr>
@endforeach
```

By using an Enumerable class, we change the one constant name from 'Enroute' to 'Shipping' and all uses in UI globally are instantly up-to-date.

Strongly typing the range of values also helps any conditionals or switch statements made throughout your code.

```php
if($order->status == 'Enroute')

// vs.

if($order->status == OrderStatuses::Enroute)
```

Though both pieces of code would need to be refactored with the new value, the Enumerable would throw a compiler error if the conditional is missed in the refactor while the standard string would not. The compiler is your friend when code changes. Strings often times do not offer the same safety. This also demonstrates how comparing scalar values directly inline often leads to obfuscated or smelly code.

## Do Constants For Enumerable Have to Be Integers?

No, they do not. Integers are simply one of the easiest data types to store in a database or flat file and are easily comparable. However, if it perfectly fine to use strings, floats, or any other type of scalar value. You will want any constant values in an Enumerable class to be unique, but any scalar value type will work.