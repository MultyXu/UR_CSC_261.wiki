> This page is used for store MySQL commands for CSC 261  
> * MySQL with PHP need to be updataed
---
## Basci and admin:
- connect to MySQL server
```MySQL
[file dir]/bin/mysql -u [user] -p
[enter passward]s

exit // disconnect from mysql server
```
Now the cmd will promt `>mysql`.

1. To see all the databases
```MySQL
show databases;
```

2. To deal with database, first you should use one
```MySQL
use [db name];
```

3. To see all the table stored in db
```
show tables;
show table status from [db name]; // detailed db info
```

4. To see all the columns and data types of a tables in the used db
```
show columns from [table name]; // or
show index from [table name]; // detailed info
```
---
## Databases commands
1. Create db
```
create database [db name];
```

2. delete db
```
drop dtabase [db name];
```

3. start to process a specific db
```
use [db name];
```
---
## Some frequent use data type
1. number
   1. bigint
   2. int 
   3. smallint 
   4. tinyint 
   5. bit
2. Character string 
   1. char(n) [fix length]
   2. varchar(N) [variable length]
      1. use `||` to connect to string 
3. Bit Stirng
   1. bit(n)
   2. bit varying(n)
      1. store as `B'10101'`
4. Boolean 
   1. true, falso, unknown 
5. data 
   1. YYYY-MM-DD
6. time
   1. HH:MM:SS

Create your own data type
```
create domian [type name] as [basic type];
create ssn_type as char(9); // example
```
---
## Table commands
1. create table needs: name, column, & type.
```
create table [table name] ([column_name] [column_type], ...);
```

2. set primary key 
```
// after create the columns
primary key ([column_name])
```

- Not Null restriction 
```
create table if not exits [name] (
   [name] varchar(10) not null
)
// if nothing entered, shows error
```

- Auto increment 
```
create table if not exits [name] (
   [id] int unsigned auto_increment,
   primary key (id)
)
// when add a new row, id + 1, usually used for primary key.
```

