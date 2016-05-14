### Structure 

Jump script is series of function, only two function are supported at the moment. 
+ sql()
+ insert()

### sql() Syntax
```sql
sql() {
    "select 1",
    "select 2",
    ....
}
```

### insert() Syntax
```sql
insert(table_name, rows) {
    field_name = population_function(function_params, ...),
    field_name = population_function(function_params, ...),
    ....
}
```