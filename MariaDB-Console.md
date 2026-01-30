Using MariaDB Console
---

```mariadb

-- show all databases
show databases;

-- select a database
use uni;

-- show tables;
show tables;

-- describe a table structure
desc student;
describe student;

-- select a column
select name from student; -- specific columns, use ","
select * from student; -- * means all columns
select name, id from student; -- you can have different column orders

-- insert values
insert into student values (NULL, "Next Student");

```