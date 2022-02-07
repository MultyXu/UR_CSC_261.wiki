> This page is used for store MySQL commands for CSC 261  
> * MySQL with PHP need to be updataed
---
## Basic and admin:
- connect to MySQL server
```MySQL
[file dir]/bin/mysql -u [user] -p
[enter passward]s

exit // disconnect from mysql server
```
Now the cmd will promt `>mysql`.

1. **To see all the databases**
```MySQL
show databases;
```

2. To deal with database, first you should use one
```MySQL
use [db name];
```

3. **To see all the table stored in db**
```
show tables;
show table status from [db name]; // detailed db info
describe [table] // show table structure
```
---

## User creation & privilage
1. create user with passward   
   see [user document](https://dev.mysql.com/doc/refman/5.7/en/create-user.html) for more detail 
   ```
   create '[username]'@'localhost' identified by '[passward]';
   ```
2. grant privilage  
   see [grant document](https://dev.mysql.com/doc/refman/5.7/en/grant.html)
   ```
   grant [some privilage] on [something] to [somebody];
   ```
3. revoke privilage
   see [revoke document](https://dev.mysql.com/doc/refman/5.7/en/revoke.html)
   ```
   revoke [some privilage] on [something] from [somebody];
   ```
---

## Databases commands
1. **Create db**
   ```
   create database [db name];
   ```

2. **delete db**
   ```
   drop dtabase [db name];
   ```

3. **start to process a specific db**
   ```
   use [db name];
   ```
---
## Some frequent use data type  
Can refer to [this link](https://www.w3schools.com/sql/sql_datatypes.asp)
1. **number**
   1. bigint
   2. int 
   3. smallint 
   4. tinyint 
   5. bit
   6. Decimal(4,2)
2. **Character string** 
   1. char(n) [fix length]
   2. varchar(N) [variable length]
      1. use `||` to connect to string 
3. **Bit Stirng**
   1. bit(n)
   2. bit varying(n)
      1. store as `B'10101'`
4. **Boolean** 
   1. true, falso, unknown 
5. **data** 
   1. YYYY-MM-DD
6. time
   1. HH:MM:SS
7. **Create your own data type**
   ```
   create domian [type name] as [basic type];
   create ssn_type as char(9); // example
   ```
---

## Table commands
1. **check all data in a table**
   ```
   SELECT * from [table name]
   ```
   - To see all the columns and data types of a tables in the used db
      ```
      show columns from [table name]; // or
      show index from [table name]; // detailed info
      ```

2. **create table needs: name, column, & type.**
   ```
   create table [table name] ([column name] [column type] [other], ...);
   ```

3. **set primary key** 
   ```
   // after create the columns
   primary key ([column name])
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

4. **delete table**
   ```
   drop table [table name];
   ```

5. **change the existing table**
   >it start with `alter` to  SELECT the table, and add other command for modification.
   ```
   // SELECT which table you want to alter
   alter table [table name] 
      -> // then + one/multiple  comand below
   ```  
   1. `add` / `modify` column
      ``` 
      add/modify [column name] [data type] [other]
      [first / after] [column name], // optional where to add
      ```
   2. delete column
      ```
      drop [column name],
      ```
   3. rename column using `change` (it has the function of `modify`)
      ```
      change [old name] [new name] [other modificaiton],
      ```
   4. rename table using `rename`
      ```
      rename [new table name];
---
