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
   SELECT [column name / *] // '*' for all data
   from [table name]
   where [search condition] // IMPORTANT & USEFUL
   limit [number of returned record] 
   offset [偏移量，默认为0];
   ```
   *an example*
   ```
   SELECT * from user where user_id = 1;
   // if outputs the row where user_id is 1

   SELECT name, address 
   from Employee, Department
   where Dpt_name = "Research" AND Dpt_no = Dno;
   // serarch the people that work in reserach department
   //  it has two tble, using dno (joint attribute) to connect them
   ```
   - `IMPORTANT` **where clause**
      - AND / OR to set multiple conditions
      - all 操作符用于cs比较的都work
      - [column] [operater] [condition]
    - Duplicates
      ```
      SELECT all salary from employee; // all elements 

      selet distinct salary from employee; // only distinct
      ```
   - Ambiguities  
      > If attributes in different tables have the same name, using "`.`" to specify the table.
      ```
      SELECT Fname, Employee.Name, Address
      from Employee, Department
      where Department.Name="research"
         and Department.Dnumber=Employee.Dnumber;
      ```
   - Union, except, intersect
      > Union combines two SQL   SELECT command together to from one table result.
      ```
      /* 
      Make a list of all project numbers for projects that involve an employee whose last name is "Smith", either as a workder or as a manager of the department that controls the project
      */

         SELECT distinct Pnumber
      from Employee, Department, Project 
      where Fname="Smith" and Dnum=Dnumber and Mgr_ssn=Ssn)
      
      Union

         SELECT distinct Pnumber
      from Employee, Works_on, Project
      where Fname="Smith" and Essn=Ssn and Pnumber=Pno)
      ```
   - Arithmetic Operators
      - addition 
      - subtraction 
      - multiplication 
      - division
      ``` 
      // show resulting salaries if every employee working on the "ProductX" project is given a 10 percent raise. 
      
      SELECT Fname, Lname, 1.1*salary as Increased_sal
      from Employee as E, Works_On as W, Project as P
      where E.Ssn=W.Essn and W.Pno=P.Pnumber and P.Pname="ProductX";
      ```
   - Between 
      > It  SELECT the data between two numberes
      ```
      SELECT *
      from Employee 
      where (salary between 3000 and 5000) and Dno=5;
      ```

   - Order by 
      > can chagne the order according to multiple attributes
      ```
      /*
      Retrieve a list of employees and the projects they are working on, ordered by department and, whithin each department, ordered alphabetically by last name, then first name. 
      */

      SELECT D.Dname, E.Lname, E.Fname, P.Pname 
      from Department D, Works_on W, Project P, Employee E
      where E.Ssn=W.Essn and W.Pno=P.Pnumber and P.Dnum=D.Dnumber
      order by D.Dname, E.Lname, E.Fname;

      // chagne oerder 
      order by D.Dname DESC, E.Lname ASC, E.Fname ASC;
      ```
   - IN  
      check [MySQL doc](https://dev.mysql.com/doc/refman/8.0/en/select.html) or [Third party explain](https://www.mysqltutorial.org/mysql-basics/mysql-in/)  
      Check whether the value is in a list of values
      ```
      SELECT cities 
      FROM world
      WHERE country IN ("USA, "China");
      ```

      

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
   SELECT [some filed] from [table name]
   where [filed 1] like "[% formate]";

   '%a'     //以a结尾的数据
   'a%'     //以a开头的数据
   '%a%'    //含有a的数据
   '_a_'    //三位且中间字母是a的
   '_a'     //两位且结尾字母是a的
   'a_'     //两位且开头字母是a的
   ```