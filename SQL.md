##SQL##
```sql
### - Where, Having, Group By, Order By ###
	- The HAVING clause enables you to specify conditions that filter which group results appear in the final results
	- The following is the position of the HAVING clause in a query
		SELECT-->FROM-->WHERE-->GROUP BY-->HAVING-->ORDER BY
	 	Ex:-SELECT ID, NAME, AGE, ADDRESS, SALARY FROM CUSTOMERS GROUP BY age HAVING COUNT(age) >= 2;

### - Union and Union All ###
### - Inner Join, Left Join, Right Join, Full Join ###
	- SELECT table1.column1, table2.column2 FROM table1 INNER JOIN table2 ON table1.common_field = table2.common_field;
	- The SQL FULL JOIN combines the results of both left and right outer joins

### - SQL SELECT TOP Clause ###
	- SQL Server / MS Access Syntax: - SELECT TOP number|percent column_name(s) FROM table_name;
	- MySQL Syntax:- SELECT column_name(s) FROM table_name LIMIT number;
	- Oracle Syntax:- SELECT column_name(s) FROM table_name WHERE ROWNUM <= number;

### - Case When ###
	SELECT player_name,
       year,
       CASE WHEN year = 'SR' THEN 'yes'
            ELSE NULL END AS is_a_senior
	FROM benn.college_football_players

### - Customer_id with Null values will not be returned in following query ###
	- SELECT count(*) AS cust_not_123_total FROM orders WHERE customer_id <> '123'
	- Null Is Null vs Null = Null
		Ex:- 1) select case when null = null then 'Yup' else 'Nope' end as Result; (Is wrong, returns else part)
			 2) select case when null is null then 'Yup' else 'Nope' end as Result; (Is correct, returns 'yup')
	- Null in Sub Query may go wrong
		sql> SELECT * FROM runners;   
		+----+--------------+
		| id | name         |
		+----+--------------+
		|  1 | John Doe     |
		|  2 | Jane Doe     |
		|  3 | Alice Jones  |
		|  4 | Bobby Louis  |
		|  5 | Lisa Romero  |
		+----+--------------+
		sql> SELECT * FROM races;
		+----+----------------+-----------+
		| id | event          | winner_id |
		+----+----------------+-----------+
		|  1 | 100 meter dash |  2        |
		|  2 | 500 meter dash |  3        |
		|  3 | cross-country  |  2        |
		|  4 | triathalon     |  NULL     |
		+----+----------------+-----------+
		SELECT * FROM runners WHERE id NOT IN (SELECT winner_id FROM races) (Is wrong)
		SELECT * FROM runners WHERE id NOT IN (SELECT winner_id FROM races WHERE winner_id IS NOT null) (Is correct)

### - Alias: ###
	- SELECT Id, YEAR(BillingDate) AS BillingYear  FROM Invoices WHERE BillingYear >= 2010; (Is wrong)
	- SELECT Id, YEAR(BillingDate) AS BillingYear FROM Invoices WHERE YEAR(BillingDate) >= 2010; (Is correct)

### - Write a query to add 2 where Nmbr is 0 and add 3 where Nmbr is 1. ###
	- update TBL set Nmbr = case when Nmbr > 0 then Nmbr+3 else Nmbr+2 end;

### - Write a SQL query to find the 10th highest employee salary from an Employee table. Explain your answer ###
	SELECT TOP (1) Salary FROM
	(
		SELECT DISTINCT TOP (10) Salary FROM Employee ORDER BY Salary DESC
	) AS Emp ORDER BY Salary

### - Truncate vs Delete ###
	- Truncate is used to delete table content and the action can not be rolled back, whereas Delete is used to delete one or more rows in the table and can be rolled back.

### - Select Odd user IDs: ###
	- SELECT TOP 100 user_id FROM dbo.users WHERE user_id % 2 = 1 ORDER BY user_id


