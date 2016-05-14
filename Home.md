Welcome to the jump wiki!
(Note: Part of this document is yet to be completed, please send your feedback to emmi.in@hotmail.com, thanks for your patience :))

### How to write jump script?

### Demo
Login to mysql shell and type the below commands

#### 1 Create a sample database
```sql
create database jump_tutorial;
```

#### 2 Switch to the newly created database
```sql
use jump_tutorial;
```

#### 3 Create sample table
```sql
create table sample_table (
    field_1  int not null,       # one_of(1 ,2, 3, 4, 5) example
    field_2  int not null,       # static(66) example
    field_3  int not null,       # serial(1, 2, 3, 4, 5, 6, 7) example
    field_4  int not null,       # between(100, 200) example
    field_5  int not null,       # random_between(2000, 3000) example
    field_6  text not null,      # now() example
    field_7  text not null,      # fake(name) example
    field_8  text not null,      # fake(int) example
    field_9  text not null,      # fake(month) example
    field_10 text not null,      # fake(date) example
    field_11 text not null,      # fake(year) example
    field_12 text not null,      # fake(address) example
    field_13 text not null,      # fake(zipcode) example
    field_14 text not null,      # fake(country) example
    field_15 text not null,      # fake(city) example
    field_16 text not null,      # fake(street_address) example
    field_17 text not null,      # fake(latitude) example
    field_18 text not null,      # fake(longitude) example
    field_19 text not null,      # fake(color) example
    field_20 text not null,      # fake(phone_number) example
    field_21 text not null,      # fake(email) example
    field_22 text not null,      # fake(gender) example
    field_23 text not null,      # fake(website) example
    field_24 text not null       # fake(url) example
)
```

#### 4 Open the file vi env.sh and copy the following contents into the file.
```bash
vi env.sh
```

```bash
export JU_DB_USER="root"
export JU_DB_USER_PASS=""
export JU_DB_DRIVER="com.mysql.jdbc.Driver"
export JU_DB_URL="jdbc:mysql://localhost/jump_tutorial"
export JU_LOG_SQL="false"
export JU_DEBUG="false"
```

#### 5 Open the file jump_tutorial.ju and copy the following contents to the file.
```bash
vi jump_tutorial.ju
```

```sql
insert(sample_table, 30) {
    field_1  = one_of(1 ,2, 3, 4, 5),
    field_2  = static(66),
    field_3  = serial(1, 2, 3, 4, 5, 6, 7),
    field_4  = between(100, 200),
    field_5  = random_between(2000, 3000),
    field_6  = now(),
    field_7  = fake(name),
    field_8  = fake(int),
    field_9  = fake(month),
    field_10 = fake(date),
    field_11 = fake(year),
    field_12 = fake(address),
    field_13 = fake(zipcode),
    field_14 = fake(country),
    field_15 = fake(city),
    field_16 = fake(street_address),
    field_17 = fake(latitude),
    field_18 = fake(longitude),
    field_19 = fake(color),
    field_20 = fake(phone_number),
    field_21 = fake(email),
    field_22 = fake(gender),
    field_23 = fake(website),
    field_24 = fake(url)
}
```



The jump script is pretty simple.
There are two types of operations

# Insert operation

### Syntax
```sql
insert(<table_name>, <num_rows>) {
    field_name_1 = function_name(params, ...),
    field_name_2 = function_name(params, ...)
}

```

# Sql operation

### Syntax
```sql
sql() {
    "sql_1", 
    "sql_2",...
}
```

### Types of sections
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