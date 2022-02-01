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
1. **number**
   1. bigint
   2. int 
   3. smallint 
   4. tinyint 
   5. bit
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
   select * from [table name]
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
   >it start with `alter` to select the table, and add other command for modification.
   ```
   // select which table you want to alter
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

## Data commands
1. **insert data into existing table** 
   ```
   insert into [table name] (filed1, filed2, ... ,filedN) 
                           values
                           (value1, value2, ...,valueN);

   // real example
   insert into user (user_name, user_email, user_age) value ("Multy", "multyxu@gmail.com","23");

   // if we used `auto_increment` for id, it will give a new id for the new row.
   ```
   >*Note: we can use enter to create a new line start by `->` to enter a long line of command.*   

2. `IMPORTANT` **Search data**  
   The basic structure:
   ```
   select [column name / *] // '*' for all data
   from [table name]
   where [search condition] // IMPORTANT & USEFUL
   limit [number of returned record] 
   offset [偏移量，默认为0];
   ```
   *an example*
   ```
   select * from user where user_id = 1;
   // if outputs the row where user_id is 1

   select name, address 
   from Employee, Department
   where Dpt_name = "Research" AND Dpt_no = Dno;
   // serarch the people that work in reserach department
   //  it has two tble, using dno to connect them
   ```
   - `IMPORTANT` **where clause**
      - AND / OR to set multiple conditions
      - all 操作符用于cs比较的都work
      - [column] [operater] [condition]

3. **Modify data**
   ```
   update [table name] set [filed 1] = [new value], [multiple expression]
   where [condition];
   ```

4. **delete data** (can delete one row)
   ```
   delete from [table name] where [condition];
   // without where, all data will be deleted
   ```

5. Use `like` to search value with specific word
   ```
   select [some filed] from [table name]
   where [filed 1] like "[% formate]";

   '%a'     //以a结尾的数据
   'a%'     //以a开头的数据
   '%a%'    //含有a的数据
   '_a_'    //三位且中间字母是a的
   '_a'     //两位且结尾字母是a的
   'a_'     //两位且开头字母是a的
   ```