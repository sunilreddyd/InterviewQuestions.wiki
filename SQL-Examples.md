Questions:
> 1) Get Record count from following tables
> 	employees
> 	dept_emp
> 	Salaries
> 	titles
> 	departments
> 	dept_manager

        a. select count(*) from titles; --443308
        b. select count(*) from departments; --9
        c. select count(*) from employees;--300024
        d. select count(*) from salaries;--2844047
        e. select count(*) from dept_emp;--331603
        f. select count(*) from dept_manager;--24


> 2) Get Employee firstName and Last Name, Emp ID and Hire Date from Employee table
> 3) Get Employee Name, Salary
> 4) Get Employee ID, Name, Department ID, Name
> 5) Get Employee ID, Name, Salary, Department ID, Name
> 6) Get manager for each department
> 7) Get Empl Title, Name
> 8) Get Department ID, Name, Manager, Employee Count for each department
> 9) Get Department ID, Name, Manager, Employee Count for department which has more than 20k Employees
> 10) Get top 10 salaries for Employees
> 11) Get Employees who Joined Between two dates
> 12) Get Unique Title in Organization
> 13) Get Salaries of all Department Managers
> 14) Get Avg Salary of Each Department
> 15) Get Male Employees Count in Org and Get Female Employees Count in Org
> 16) Get Employees Avg Age
> 17) Get Employees who worked for more than 10 Years
> 18) Get Employees with Same Last Name
> 19) Get Employees with Same First Name
> 20) Get Employees with Same First Name and Last Name



Answers:

`1)`
	`select count(*) from titles; --443308`

	`select count(*) from departments; --9`

	`select count(*) from employees;--300024`

	`select count(*) from salaries;--2844047`

	`select count(*) from dept_emp;--331603`

	`select count(*) from dept_manager;--24`


`2) `
	`select emp_no, first_name, last_name, hire_date from employees;`
	
`3)`
	`select emp.emp_no, emp.first_name, emp.last_name, sal.salary from employees`
	`emp, salaries sal where emp.emp_no=sal.emp_no and emp.emp_no=10001;`
	
`4) `
	`select emp.emp_no, emp.first_name, emp.last_name, dept.dept_no,`
	`dept.dept_name from employees emp, departments dept, dept_emp de`
	`where emp.emp_no=de.emp_no and de.dept_no=dept.dept_no and emp.emp_no='10001';`
`5)`
	`select emp.emp_no, emp.first_name, emp.last_name, dept.dept_no,`
	`dept.dept_name, sal.salary `
	`from employees emp, departments dept, dept_emp de, salaries sal`
	`where emp.emp_no=de.emp_no and de.dept_no=dept.dept_no `
	`and emp.emp_no='10001' and sal.emp_no=emp.emp_no;`
	
`6)`
	`select dept.dept_no, dept.dept_name, emp.emp_no, emp.first_name, `
	`emp.last_name, dm.from_date, dm.to_date`
	`from employees emp, departments dept, dept_manager dm`
	`where dept.dept_no=dm.dept_no and dm.emp_no=emp.emp_no order by`
	`dm.from_date;`
	
`7)`
	`select emp.emp_no, ti.title, emp.first_name, emp.last_name`
	`from employees emp, titles ti`
	`where emp.emp_no=ti.emp_no and emp.emp_no=110511;`

`8)`

	`a) select dept.dept_no, dept.dept_name, emp.emp_no, emp.first_name,`
	`emp.last_name, count(emp1.emp_no)`
	`from departments dept, dept_manager dm, employees emp, dept_emp de,`
	`employees emp1`
	`where dept.dept_no=dm.dept_no and dm.emp_no=emp.emp_no `
	`and emp1.emp_no=de.emp_no and dept.dept_no=de.dept_no and`
	`dept.dept_no='d001' group by dept.dept_no, dept.dept_name,`
	`emp.emp_no, emp.first_name, emp.last_name;`

	`b) select dept.dept_no, dept.dept_name, emp.emp_no, emp.first_name,`
	`emp.last_name, count(emp1.emp_no)`
	`from departments dept, dept_manager dm, employees emp, dept_emp de,`
	`employees emp1`
	`where dept.dept_no=dm.dept_no and dm.emp_no=emp.emp_no `
	`and emp1.emp_no=de.emp_no and dept.dept_no=de.dept_no group by`
	`dept.dept_no, dept.dept_name,`
	`emp.emp_no, emp.first_name, emp.last_name order by dept.dept_no;`
	

`9)`
	
	`a) select dept.dept_no, dept.dept_name, emp.emp_no, emp.first_name,`
	`emp.last_name, count(emp1.emp_no) as "TotalEmployees" `
	`from departments dept, dept_manager dm, employees emp, dept_emp de,`
	`employees emp1`
	`where dept.dept_no=dm.dept_no and dm.emp_no=emp.emp_no `
	`and emp1.emp_no=de.emp_no and dept.dept_no=de.dept_no group by`
	`dept.dept_no, dept.dept_name,`
	`emp.emp_no, emp.first_name, emp.last_name having TotalEmployees>=20000`
	`order by dept.dept_no;`

	`b) select dept.dept_no, dept.dept_name, emp.emp_no, emp.first_name,`
	`emp.last_name, count(emp1.emp_no) as "TotalEmployees" `
	`from departments dept, dept_manager dm, employees emp, dept_emp de,`
	`employees emp1`
	`where dept.dept_no=dm.dept_no and dm.emp_no=emp.emp_no `
	`and emp1.emp_no=de.emp_no and dept.dept_no=de.dept_no group by`
	`dept.dept_no, dept.dept_name,`
	`emp.emp_no, emp.first_name, emp.last_name having TotalEmployees between`
	`20000 and 30000`
	`order by dept.dept_no;`
	


`10)`
	`select * from salaries order by salary desc limit 10;`
	
`11)`
	`a) select * from employees where hire_date = '1986-08-28';`
	
	`b) select * from employees where hire_date in ('1986-08-28', '1989-09-12');`
	
	`c) select * from employees where hire_date between '1990-01-01' and`
	`'1990-12-31';`
	
	`d) select * from employees where hire_date between `
	`CAST('1990-01-01' as DATE) and CAST('1990-12-31' as DATE);`
	
`12)`
	`select distinct title from titles;`
	
`13)`
	`select dept.dept_no, dept.dept_name, emp.emp_no, emp.first_name,`
	`emp.last_name, sal.salary`
	`from dept_manager dm, departments dept, employees emp, salaries sal `
	`where dm.dept_no = dept.dept_no and dm.emp_no=emp.emp_no and`
	`emp.emp_no=sal.emp_no and dept.dept_no='d009';`
	
`14)`
	`a) select distinct emp.*, sal.*, de.*, dept.* from employees emp, salaries`
	`sal, dept_emp de, departments dept `
	`where emp.emp_no=sal.emp_no and emp.emp_no=de.emp_no and`
	`de.dept_no=dept.dept_no and dept.dept_no='d001';`

	`b) select emp.*, sal.*, de.*, dept.* from employees emp, salaries sal,`
	`dept_emp de, departments dept `
	`where emp.emp_no=sal.emp_no and emp.emp_no=de.emp_no and`
	`de.dept_no=dept.dept_no and emp.emp_no='10017';`

	`c) select dept.dept_no, dept.dept_name, sum(sal.salary) `
	`from employees emp, salaries sal, dept_emp de, departments dept `
	`where emp.emp_no=sal.emp_no and emp.emp_no=de.emp_no and`
	`de.dept_no=dept.dept_no `
	`and dept.dept_no='d001' `
	`group by dept.dept_no, dept.dept_name;`

	`d) select dept.dept_no, dept.dept_name, sum(sal.salary) `
	`from employees emp, salaries sal, dept_emp de, departments dept `
	`where emp.emp_no=sal.emp_no and emp.emp_no=de.emp_no and`
	`de.dept_no=dept.dept_no `
	`group by dept.dept_no, dept.dept_name;`

	`e) select dept.dept_no, dept.dept_name, avg(sal.salary) `
	`from employees emp, salaries sal, dept_emp de, departments dept `
	`where emp.emp_no=sal.emp_no and emp.emp_no=de.emp_no and`
	`de.dept_no=dept.dept_no `
	`group by dept.dept_no, dept.dept_name;`


`15)`
	`a) Select Gender, count(emp_no) from employees group by Gender;`
	
	`b) Select count(*) from employees where gender='M';`
	
	`c) Select count(*) from employees where gender='F';`

`16)`
	`a) select CURDATE();`
	
	`b) select YEAR(CURDATE());`
	
	`c) select *, YEAR(CURDATE()) - YEAR(birth_date) from employees;`
	
	`d) select Avg(YEAR(CURDATE()) - YEAR(birth_date)) from employees;`
	
	`e) select Gender, Avg(YEAR(CURDATE()) - YEAR(birth_date)) from employees `
	`group by Gender`

`17)`
	`a) select count(*) from employees where YEAR(hire_date)>=1995 `
	`order by hire_date;`
	
	`b) select max(hire_date), min(hire_date) from employees;`
	`c) select year(max(hire_date)), year(min(hire_date))+10 from employees;`

	`d) select count(*) from employees where `
	`YEAR(hire_date)<=(select max(year(hire_date)) from employees) `
	`and YEAR(hire_date)>=(select min(year(hire_date))+10 from employees)`
	`order by hire_date;`
	

`18)`
	`Select last_name, count(emp_no) from employees group by last_name;`

`19)`
	`Select first_name, count(emp_no) from employees group by first_name;`
	
`20)`
	`Select first_name, last_name, count(emp_no) from employees `
	`group by first_name, last_name;`
	


