`cd c:/` //direktori partisi hardis

`cd xampp` //direktori folder xampp

`cd mysql` //direktori folder mysql di dalam folder xampp

`cd bin` //direktori folder bin di dalam mysql

`mysql -u root -p `

`CREATE TABLE my_employeed( hire_date DATE , first_name VARCHART(15), last_name VARCHART(15) );`

`CREATE TABLE my_employeed(hire_date TIME,first_name VARCHAR(15),last_name VARCHAR(15));`

`CREATE TABLE departements(departement_id INT,departement_name VARCHAR(15), departement_manager VARCHAR(15));`

`INSERT INTO my_employeed VALUES (DEFAULT , 'Angelina' , 'Wright');`

`UPDATE my_employeed SET first_name='Anggelin', last_name='Wright' WHERE hire_date='16:03:18';`


//

`CREATE TABLE employees(employee_id INT, first_name VARCHAR(15), last_name VARCHART(15), phone_number VARCHAR(13));`

`CREATE TABLE my_employeed(hire_date TIME,first_name VARCHAR(15),last_name VARCHAR(15));`

`CREATE TABLE departements(departement_id INT,departement_name VARCHAR(15), departement_manager VARCHAR(15));`

`INSERT INTO employees VALUES ('303' , 'Angelina' , 'Wright', '654321');`

`UPDATE employees SET phone_number='123456', last_name='Jones' WHERE employee_id='303';`

`DELETE FROM employee WHERE employee_id='303';`

