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

## Table contents after execution
```sql
select * from employees limit 10;
+----+-----------------------+-------------+--------+
| id | name                  | gender      | salary |
+----+-----------------------+-------------+--------+
|  1 | Alexander Graham Bell | Female      |    300 |
|  2 | Nicola Tesla          | Unspecified |    300 |
|  3 | Alexander Graham Bell | Female      |    100 |
|  4 | Alexander Graham Bell | Unspecified |    300 |
|  5 | Nicola Tesla          | Male        |    100 |
|  6 | Nicola Tesla          | Male        |    100 |
|  7 | Alexander Graham Bell | Unspecified |    200 |
|  8 | Hermen Smith          | Female      |    200 |
|  9 | Alexander Graham Bell | Unspecified |    100 |
| 10 | Nicola Tesla          | Unknown     |    200 |
+----+-----------------------+-------------+--------+
```