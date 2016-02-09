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
fields= name=fake(name), dob=fake(date), gender=static('M'), slug=fake(slug), salary=fake(int)
rows=50
```

 + `type` key, this field distinguished and identifies the particular section. If `type` is set to `insert` then the section is used to generate sql statements. If `type` is set to `permissible-values` then the section basically defines the foreign key entires. If `type` is set to `db` then it simply stands for database configuration, as we have seen earlier in this document.

  + `table` stands for table name to where the data has to be inserted.

  + `fields` It is list of comma separated field name and function names which gives configuration information on how to generate the columns. 

```ini
table=employees
fields= name=fake(name), dob=fake(date), gender=static('M'), slug=fake(slug), salary=fake(int)
```

   You can see the above fields, they are actually comma separated `column_name` = `function`(`parameter`). The above configuration actually generates the sql like `insert into employees(name, dob, gender, slug, salary) values ( ... , ... , ... , ... , ) ....` and so on.

   + `column_name` is simply as it sounds used for column name, in above example you can see that `name = fake(name)` here `name` is the column name in the table employees.

   + `function` defines how to populate the values in the rows. Supported functions are
    + `fake` this function generates a fake value based on the `parameter` passed to it. Supported parameters are `[name, name_title, int, long, float, double, first_name, last_name, month, year, date, current_date, time_stamp, zipcode, country, city, address, street_address, latitude, longitude, color, height, phone_number, email, gender, true_false, boolean, slug, website, url]`. Fake(name) generates a value like 'Mr Chris Shields', Fake(date) generates a value like '2015-12-21 10:42:33.534' .. and so on 
    + `static` this function takes the `parameter` and substitutes it into each row for the particular column. E.g. `static('M')` puts the value 'M' in each the row.
    + `section` this function takes the values from the section of the type `permissible-values`. E.g. `section(employee-ids)` now this row will contain the values that are fetched by the sql given in the section `employee-ids` of the configuration.

+ `rows` simply stands on how many rows are required to be inserted into the database. For importing huge number of rows (<10 million entries) please see the section below (#For importing records over 10 million records.)



### Foreign key dependencies `[any-name]` and `type=permissible-values`
 + This section has only two keys that needs to be taken care of `type=permissible-values` which marks the section as this section should be used to load foreign keys.
 + `sql=select is as av from ....` which defines the way how to fetch the foreign key entries.


### For importing records over 10 million records.
Note: This part of document is yet to be completed! Thanks for your patience.