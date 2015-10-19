In some applications, there will be occasions where a list of objects need dynamically derived attributes or calculated values. There's an infinite number of ways to do this, but CalcuTrait is an attempt to use the modularity provided by inversion of control to make the process as simple and extensible as possible. CalcuTrait essentially creates an IOC container that is local to an individual class and injects arguments into methods on the class based on previously calculated or provided values. What this means is you can write code like this:

```php
class OurAwesomeClass {
    use CalcuTrait;
    
    protected $_settable = [
        'argument_one' => null,
        'argument_two' => null
    ];
    
    protected function adjusted_value($argument_one, $argument_two) {
        return $argument_one * $arugment_two;
    }
    
    protected function second_adjustment($argument_one, $adjusted_value) {
        return $argument_one / $adjusted_value;
    }
}

$obj = new OurAwesomeClass();
$obj->argument_one = 10;
$obj->argument_two = 20;

echo $obj->second_adjustment;  // echos out .05
// The value of adjusted_value() is also cached
```

## Benefits

Most developers with at least a little time under their belt know about derived attributes. They're easy to make and often built directly into larger systems like ORMs. There are a few downfalls though. Some of those being:
- Derived attributes are not usually cached. I can't say for sure no system does, but to my knowledge most popular ORM or similar packages don't. This means that if you keep requesting a derived attribute, in a report for example, the class keeps deriving the value(s) over and over again.
- No dependency injection. This usually means you must explicitly check whether or not a dependency value is set or assume it is and let the compiler squawk.
- Cascading can be a problem. You can always call another method from within a derived attribute, but chaining several of them together can cause major issues if not handled carefully because of the two previous bullets. This can mean one method may be checking that the dependencies for another are set, which is absurd.
- Lazy loading not guaranteed. In order for an object to be serialized or exported to an array, some systems automatically execute any derived attributes.
- Specialized syntax. Several languages, like C#, have explicit getters on a language level, but PHP does not (not yet anyway). Because of this, you often have to use a specialized naming convention or some sort of decorator in order have the attribute be callable.
  
CalcuTrait attempts to fix these problems in a simple and straightforward way.
- All "calculated" values are cached into a ```$_calculated``` array. Whenever a value is requested from the class, this array of cached values are always checked first.
- As seen above, any dependencies that are named in a method definition that match another value that can be found on the class is automatically injected into the method.
- Because of the dependency injection, it's incredibly easy to chain together a theoretically infinite number of protected or private methods, rolling back recursively derive each needed dependency.
- CalcuTrait only runs a method if it's derived value is requested externally or as a dependency of another method.
- All attributes are simply methods with arguments, if any, and a returned value.

## Scenario

The easiest way to understand the usefulness of CalcuTrait is to look at an example. Assume we are building an application that calculates the values of homes in a county. You might write something like the following:

```php
abstract class Property {
    use CalcuTrait;

    protected $_settable = [
        'year_built' => null,
        'square_footage' => null,
        'land_value' => null,
        'total_value' => null
    ];
    
    abstract protected function age($year_built)
    {
        return date('Y') - $year_built;
    }
    
    abstract protected function value_per_sqft($square_footage, $total_value)
    {
        return $total_value / $square_footage;
    }
}

class CountyA extends Property {
    // This constructor is just an example of another way to load values.
    public function __construct(array $settables)
    {
        foreach($settables as $key => $value)
        {
            $this->_settable[$key] = $value;
        }
    }
    
    protected function main_area_value_per_sqft($square_footage, $land_value, $total_value)
    {
        return ($total_value - $land_value) / $square_footage;
    }
    
    protected function adjusted_value($main_area_value_per_sqft, $age, $land_value)
    {
        // Adjust 5% down for each year home has been standing based on main area value.
        return $main_area_value_per_sqft * (1 - ($age * .05)) + $land_value;
    }
}

class CountyB extends Property {
    // In this class, we assume the object is loaded via an ORM. So, the values
    // are publicly available on the class. CalcuTrait works just fine with public values.

    public function adjusted_value($total_value, $land_value, $age)
    {
        // Adjust 2.5% down for each year home has been standing based on total value.
        return $total_value * (1 - ($age * .025));
    }
}
```

Somewhere else in the code we have a collection of properties from both counties. We decide we need to sort them by adjusted values from low to high. Doing that is extremely simple and can be done simply with:

```php
usort($list, function($a, $b) {
    return $a->adjusted_value > $b->adjusted_value;
});
```

In this example, the calculations are not run until the sort function is, and further more, they never need to be run again unless a new value is set on the object first. The lazy loading also keeps extra logic from running until it's necessary. It doesn't matter how many methods are cascaded at the object level, as long as all dependencies are met, the internal IOC container will recursively run each method.

## Requirements

In order to CalcuTrait to work, there are a few conventions that need to be followed:

### Magic Methods

- CalcuTrait runs almost exclusively through the magic methods ```__set()```, ```__get()```, and ```__isset()```. Because of this, CalcuTrait requires these method places be available.
- In order for methods to translate to derived properties, the method must not be named the same as an actual property on the class. For example, if a class has a method called ```year_max()```, the method will never be called by CalcuTrait if there is a property called ```$year_max```.
  
### Method Declaration

- Methods can have any privacy setting ```public```, ```protected```, or ```private```. It's up to you to decide if a method should only be derived or not.
- In order to inject method arguments, arguments must be named exactly the same as another value available on the class as either a class property, method, or key in a ```$_settable``` array.
- Any value returned from a method is cached for later use. All the examples shown use numbers, but any returned value is fine.

## Options

### Settable

The ```$_settable``` array is a convenience for occasions when you need to set values on an object that are not actual class properties. There are several reasons why you might want to do this. One could be conflicts created from an ORM and you simply need to set all values on the class and use it as a DTO (Data Transfer Object). Another might be an occasion where a dynamic set of values need to be set on every instance of a class, and these values can't be static as they may change every time the class is run. This array should have indexes that are the names of the values to set, with a value of ```null```.
 
```php
    protected $_settable = [
        'value_1_name' => null,
        'value_2_name' => null,
        // any other values
    ];
```

This allows attributes matching the keys of the array to be dynamically set on the object.

```php
    $obj->value_1_name = 'some value';
    $obj->value_2_name = [
        'some', 'other', 'value'
    ];
```

### Isset

The magic method ```__isset()``` is also provided to make it easy to know if a value is available on a class as either an attribute, a method, or an index of a ```$_settable``` array on the class with something other than ```null``` as its value. The method returns a simple boolean. You can also use ```isset()``` to determine if a method should change the way it derives an attribute. For example:

```php
class Example {
    use CalcuTrait;
    
    private $_settable = [
        'some_attribute' => null,
        'second_value' => null
    ];
    
    private function derived()
    {
        if(isset($this->some_attribute))
        {
            return $this->some_attribute * 5;
        }
        
        return 'some other value';
    }
}

// later in the code an instance of Example
if(isset($obj->second_value))
{
    // do something here
}
```

### AfterCalc

A convenience method can be placed on the class using CalcuTrait called ```AfterCalc()```. AfterCalc allows you to transform the value your methods return before they are cached. For example, if you're calculating currency like the examples above, you may want to round off floats to two decimal places.

```php
class AfterCalcExample {
    use CalcuTrait;
    
    private $_settable = [
        'first' => null,
        'second' => null,
        'third' => null
    ];
    
    private AfterCalc($value)
    {
        // rounds to nearest .01
        return round($value, 2);
    }
    
    private function primary($first, $second)
    {
        return $first / $second;
    }
}

$obj = new AfterCalcExample();
$obj->first = 7;
$obj->second = 32;

echo $obj->primary; // 0.22
```

```AfterCalc()``` is only run on methods dynamically called from CalcuTrait. Any methods you call directly either from inside or outside the class will not be transformed.

### leaveCacheOnSet

By default all cached values are emptied from an object whenever a ```$_settable``` array key is set. This is simply because the assumption is that whenever a value is reset, the calculated values will no longer be valid. However, if you would prefer the cached values to not be emptied, you can include an attribute on the class called ```leaveCacheOnSet``` and set it to ```true```.

```php
class LeaveCacheExample {
    use CalcuTrait;
    private leaveCacheOnSet = true;
    
    private $_settable = [
        'first_value' => null,
        'second_value' => null
    ];
    
    private function derived($first_value)
    {
        return $first_value * 21;
    }
}

$obj = new LeaveCacheExample();
$obj->first_value = 15;
// isset($obj->derived) returns false

$der = $obj->derived; // $der == 315
// isset($obj->derived) returns true

$obj->second_value = 'some new value';
// isset($obj->derived) returns true
```

## Exceptions

There are a few ocassions where CalcuTrait can throw exceptions.

| Message | Reason |
|---------|--------|
| 'Tried to set unknown property on '.__CLASS__.' class: '.$name.' with value '.$value' | A value was attempted to be set on the object, but the property it is being set to is neither a publicly set property and it's also not an index of the ```$_settable``` array. The ```$name``` and ```$value``` variables in the message are replaced with the name of the property being set and the value it is being set to. |
| 'Asked for undefined property on '.__CLASS__.' class: '.$name | A property value was asked for that is not either the name of an actual property, a ```$_settable``` value, or a method on the class. The $name variable is replaced with the property requested. |
| 'The following properties need to be set on the '.__CLASS__.' object before the method '.$name.' can be called: '.implode(', ', $missing).'.' | At least one dependency required for the requested attribute or method is not present on the class or ```$_settable``` array. The ```$name``` is replaced by the property requested, and the missing requirements are shown as comma separated. |

## A Few Concerns

- With dynamically cascading methods, it can be very easy to go over the nested function limit imposed by PHP, especially if CalcuTrait is used within a framework. Be default, request execution stops at 100 functions deep. This can be changed by upping the value set for the XDebug extension variable ```xdebug.max_nesting_level```.
- When running cascading methods, if somewhere along the chain a method does not have all it's dependencies, an exception will be thrown at the method missing dependencies and not the method called. This can make troubleshooting a little more difficult. Because of this, it helps to trace down bugs using the full stack trace.