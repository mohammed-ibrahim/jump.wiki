Welcome to the jump wiki!
(Note: Part of this document is yet to be completed, please send your feedback to emmi.in@hotmail.com, thanks for your patience :))

### How to write ini configuration

The ini configuration for input is pretty simple.
There are 3 types of sections and 3 types of methods that's all you need to know to start importing.
### Types of sections
### Database configuration `[db]` and `type=db`
    The db configuration is used to connect to database. Where in basic username, password, jdbc url, and and simple flag log_sql are used.
  + Note: if the key `log_sql=true` is set to true, it will dump the sql's to console and log file. In is recommended to set `false` for huge imports.

```ini
[db]
type=db
user=root
password=
driver=com.mysql.jdbc.Driver
url=jdbc:mysql://localhost/temp
log_sql=true

```

### Import configuration `[any-name]` and `type=insert`
 + There are 4 keys in this segment. They are `[type, table, fields, rows]`
```ini
[import-1]
type=insert
table=employees
fields= name=fake(name), dob=fake(date), gender=one_of(M, F), slug=fake(slug), salary=random_between(100, 200)
rows=50
```

 + `type` key, this field distinguished and identifies the particular section. If `type` is set to `insert` then the section is used to generate sql statements. If `type` is set to `permissible-values` then the section basically defines the foreign key entires. If `type` is set to `db` then it simply stands for database configuration, as we have seen earlier in this document.

  + `table` stands for table name to where the data has to be inserted.

  + `fields` It is list of comma separated field name and function names which gives configuration information on how to generate the columns. 

```ini
fields= name=fake(name), dob=fake(date), gender=one_of(M, F), slug=fake(slug), salary=random_between(100, 200)
```

   You can see the above fields, they are actually comma separated `column_name` = `function`(`parameter`, `..`). The above configuration actually generates the sql like `insert into employees(name, dob, gender, slug, salary) values ( ... , ... , ... , ... , ) ....` and so on.

   + `column_name` is simply as it sounds used for column name, in above example you can see that `name = fake(name)` here `name` is the column name in the table employees.

   + `function` defines how to populate the values in the rows. Supported functions are
    + `fake` this function generates a fake value based on the `parameter` passed to it. Supported parameters are `[name, name_title, int, long, float, double, first_name, last_name, month, year, date, current_date, time_stamp, zipcode, country, city, address, street_address, latitude, longitude, color, height, phone_number, email, gender, true_false, boolean, slug, website, url]`. Fake(name) generates a value like 'Mr Chris Shields', Fake(date) generates a value like '2015-12-21 10:42:33.534' .. and so on 
    + `one_of` this function takes list of parameters as input and substitutes randomly values into each row for the particular column. E.g. `one_of(M, F)` puts the value M or F randomly in each the row.
    + `sql` This function takes the sql-string as input, the sql is executed and the first row of the result is fetched and inserted serially into the current table.
    + `between` This function takes two integers as input, generates a sequence between two numbers and substitutes it into the column serially.
    + `random_between` This function takes two integers as input, generates a sequence between two numbers and substitutes it into the column randomly.


+ `rows` simply stands on how many rows are required to be inserted into the database.