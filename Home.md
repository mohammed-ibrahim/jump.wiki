Welcome to the jump wiki!

#How to write ini configuration

The ini configuration for input is pretty simple.
There are 3 types of sections and 3 types of methods that's all you need to know to start importing.
###Types of sections
+ Database configuration `[db]` and `type=db`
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

+ Import configuration `[any-name]` and `type=insert`
Note: There are 4 keys in this segment. They are `[type, table, fields, rows]`
+ Foreign key dependencies `[any-name]` and `type=permissible-values`



#For importing records over 10 million records.