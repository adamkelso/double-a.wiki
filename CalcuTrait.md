In some applications, there will be occasions where a list of objects need dynamically derived attributes or calculated values. There's an infinite number of ways to do this, but CalcuTrait is an attempt to use the modularity provided by inversion of control to make the process as simple and extensible as possible. CalcuTrait essentially creates an IOC container that is local to an individual class and injects arguments into methods on the class based on previously calculated or provided values. What this means is you can have code like this:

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
```

## Scenario

The easiest way to understand the usefulness of CalcuTrait is to look at an example. Assume we are building an application that calculates the values of homes in a county. You might write something like the following:

```php
function age($year_built) {
    return date('Y') - $year_built;
}
    
function value_per_sqft($current_sale_price, $square_footage) {
    return $current_sale_price / $square_footage;
}

adjust_value_for_age($value_per_sqft, $age, $year_factor) {
    return $value_per_sqft - ($age * $year_factor);
}

foreach($homes as $home) {
    $home->age = age($home->year_built);
    $home->value_per_sqft = value_per_sqft(
}
```
