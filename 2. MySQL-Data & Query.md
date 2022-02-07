
## Data commands
1. `IMPORTANT` **Search data**  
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

2. **insert data into existing table** 
   ```
   insert into [table name] (filed1, filed2, ... ,filedN) 
                           values
                           (value1, value2, ...,valueN);

   // real example
   insert into user (user_name, user_email, user_age) value ("Multy", "multyxu@gmail.com","23");

   // if we used `auto_increment` for id, it will give a new id for the new row.
   ```
   >*Note: we can use enter to create a new line start by `->` to enter a long line of command.*   

3. **delete data** (can delete one row)
   ```
   DELETE FROM [table name] WHERE [condition];
   // without where, all data will be deleted
   ```

4. **Update data**
   ```
   UPDATE [table name] 
   SET [filed 1] = [new value], [multiple expression]
   WHERE [condition];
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