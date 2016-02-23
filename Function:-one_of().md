## one_of()
```php
function one_of(param1, param2, param3, ...)
```

The function one_of randomly chooses form the supplied list and substitutes into the column.

## Usage
```ini
[import-1]
type        =   insert
table       =   employees
fields      =   name = one_of("Hermen Smith", "Nicola Tesla", "Alexander Graham Bell"), gender = one_of(Male, Female, Unknown, Unspecified), salary = one_of(100, 200, 300)
rows        =   100
```
