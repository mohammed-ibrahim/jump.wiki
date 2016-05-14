

```sql
sql() {
    "drop database if exists jump_tutorial",

    "create database jump_tutorial",

    "create table jump_tutorial.users (
        id int(11) primary key not null auto_increment,
        name text not null,
        dob date not null,
        salary int(11) not null
    )",

    "create table jump_tutorial.user_addresses (
        id int(11) primary key not null auto_increment,
        user_id int(11) not null,
        country varchar(100) not null,
        zipcode varchar(100) not null,
        street_address text not null,
        constraint fk_user_id foreign key (user_id) references jump_tutorial.users (id)
    )"
}

insert(jump_tutorial.users, 10) {
    name = fake(name),
    dob = fake(date),
    salary = random_between(1000, 2000)
}

insert(jump_tutorial.user_addresses, 20) {
    user_id = from_sql("select id from jump_tutorial.users"),
    country = fake(country),
    zipcode = fake(zipcode),
    street_address = fake(address)
}
```