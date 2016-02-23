# All supported functions
[fake, one_of, static, serial, sql, between, random_between]

## fake()
```php
function fake(param)
```

Returns a fake auto-generated parameter which is wrapper over java's fake factory.
param can be one of the following
+ name 
+ name_title
+ int
+ long 
+ float
+ double
+ first_name
+ last_name
+ month
+ year 
+ date 
+ current_date
+ time_stamp
+ zipcode
+ country
+ city 
+ address
+ street_address
+ latitude
+ longitude
+ color
+ height
+ phone_number
+ email
+ gender
+ true_false
+ boolean
+ slug 
+ website
+ url

#### Usage
```ini
[import-1]
type        =   insert
table       =   employees
fields      =   name=fake(name), street_address = fake(address), email_id = fake(email), salary=fake(int)
rows        =   100
```

#### Output
```sql
select id,name, website from practices limit 10;
+----+------------------------------+-------------------------------------------------------------+------------------------------------+----------------+
| id | name                         | street_address                                              | email_id                           | salary         |
+----+------------------------------+-------------------------------------------------------------+------------------------------------+----------------+
| 1  | Dr. Elzie Dibbert I          | 78900 Harman IslandsKenjishire, OK 15718                    | winona.bergnaum@robel.com          |            423 |
| 2  | Grove Ebert                  | 282 Ivory UnionsTurcottefurt, SD 20819-9289                 | ah.marquardt@ondricka.com          |          42354 |
| 3  | Adolfo Bauch DVM             | 74758 Carter PointKerlukeview, OR 48121                     | kward@hotmail.com                  |         252345 |
| 4  | Dr. Weldon Eichmann DDS      | 293 Alyvia WayKaidenberg, NH 31941                          | rolla14@daughertyrutherford.com    |         523523 |
| 5  | Theodis Metz                 | 4623 Weber SpurEast Archer, TX 81833                        | gleason.dahlia@hotmail.com         |         234523 |
| 6  | Miss Robyn Cummerata         | 1319 Felipa DaleHilllton, DE 76216                          | langosh.margaretha@gmail.com       |         235234 |
| 7  | Dedra Waters                 | 13782 Wyman Union Apt. 666West Winterburgh, NJ 75312        | lenon.bogan@hotmail.com            |         231344 |
| 8  | Heidy Gibson                 | 30422 Howe Dam Suite 664Willmouth, AK 67231-9539            | vlasta84@hotmail.com               |         566565 |
| 9  | Dr. Marion Cremin MD         | 7705 Nitzsche CourtNorth Roslyn, CA 21815-7410              | roob.carri@hotmail.com             |           2232 |
| 10 | Lyndon Heidenreich           | 2042 Verona CurveNorth Kailaburgh, TN 09141-9699            | gibson.michal@yahoo.com            |            234 |
+----+------------------------------+-------------------------------------------------------------+------------------------------------+----------------+
```