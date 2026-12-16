# Experiment 3: DML Commands

## AIM
To study and implement DML (Data Manipulation Language) commands.

## THEORY

### 1. INSERT INTO
Used to add records into a relation.
These are three type of INSERT INTO queries which are as
A)Inserting a single record
**Syntax (Single Row):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES (value_1, value_2, ...);
```
**Syntax (Multiple Rows):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES
(value_1, value_2, ...),
(value_3, value_4, ...);
```
**Syntax (Insert from another table):**
```sql
INSERT INTO table_name SELECT * FROM other_table WHERE condition;
```
### 2. UPDATE
Used to modify records in a relation.
Syntax:
```sql
UPDATE table_name SET column1 = value1, column2 = value2 WHERE condition;
```
### 3. DELETE
Used to delete records from a relation.
**Syntax (All rows):**
```sql
DELETE FROM table_name;
```
**Syntax (Specific condition):**
```sql
DELETE FROM table_name WHERE condition;
```
### 4. SELECT
Used to retrieve records from a table.
**Syntax:**
```sql
SELECT column1, column2 FROM table_name WHERE condition;
```
**Question 1**
--
Write a SQL statement to change the first_name column of employees table with 'John' for those employees whose department_id is 80 and gets a commission_pct is less than .35.
```sql
update  EMPLOYEES
set first_name = "John"
where department_id = 80; 
```

**Output:**

<img width="935" height="149" alt="438865269-270cdc26-dd39-4e3f-b793-e85dea9682f9" src="https://github.com/user-attachments/assets/3e04d98a-cd73-41aa-b74a-5d62f573a03f" />


**Question 2**
---
Change the supplier name to upper case where contact person contains ' Singh' in suppliers table.

```sql
update suppliers
set supplier_name =upper(supplier_name)
where contact_person like "%Singh%";
```

**Output:**

<img width="908" height="130" alt="438866396-8cbf0db3-3442-446f-897e-c82a054fedcd" src="https://github.com/user-attachments/assets/30362fc4-f673-4af5-a6d8-8bd26040fd30" />


**Question 3**
---
Write a SQL statement to double the availability of the product with product_id 1.

```sql
update PRODUCTS
set availability = availability*2
where product_id  = 1;
```

**Output:**

<img width="658" height="146" alt="438867995-cb6f4107-a89f-42d6-9376-b9e526ef0b8e" src="https://github.com/user-attachments/assets/908f4d44-aef9-4979-b916-60b62147d491" />


**Question 4**
---
Write a SQL statement to change the EMAIL and COMMISSION_PCT column of the following EMPLOYEES table with 'not available' and 0.55 for those employees whose DEPARTMENT_ID is 110.

```sql
update   EMPLOYEES
set EMAIL = "not available", 
 COMMISSION_PCT = 0.55
where DEPARTMENT_ID = 110;
```

**Output:**





**Question 5**
---
Write a SQL query to Delete All Doctors with a NULL Last Name

```sql
delete  from Doctors
where last_name IS NULL;

```

**Output:**




**Question 6**
---
Write a SQL query to remove rows from the table 'customer' with the following condition -

```sql
delete from Customer
where cust_city LIKE"L%";
```

**Output:**

<img width="926" height="280" alt="438874615-4fb910d8-0951-4b75-bb93-cb2a00554be7" src="https://github.com/user-attachments/assets/913a4931-b81f-43e8-956e-b1c2fad0c91f" />


**Question 7**
---

Write a SQL query to Delete customers from 'customer' table where 'CUST_CITY' is not 'New York' and 'OUTSTANDING_AMT' is greater than 5000.
```sql
delete from Customer
where CUST_CITY != 'New York' 
and OUTSTANDING_AMT > 5000;
```

**Output:**

<img width="906" height="197" alt="438876061-c2248e4b-ec6c-4b0d-86a8-d0d15b4b0c88" src="https://github.com/user-attachments/assets/3f076e8f-7ec3-43ff-aa11-ce80bbf38416" />


**Question 8**
---

Write a SQL query to Delete All Doctors with a NULL Specialization

```sql
delete from Doctors
where specialization is NULL;
```

**Output:**

<img width="475" height="391" alt="438885373-90a1bfbb-308d-400e-88e8-b39b1d3e08a6" src="https://github.com/user-attachments/assets/9aa0a9a5-3167-4bc9-a720-239f4d476f27" />


**Question 9**
---
Write a SQL query to Delete customers from 'customer' table where 'GRADE' is odd.

```sql
delete from Customer
where GRADE %2 =1;
```

**Output:**

<img width="950" height="143" alt="438886621-938af0d2-e13f-45e2-8ce2-47a4d5259177" src="https://github.com/user-attachments/assets/7f7ee1ac-9c09-4851-84ff-d61701ba5595" />


**Question 10**
---
Write a query to fetch 3 top salaried records from EmployeePosition table.

```sql
select * from EmployeePosition
order by salary desc
limit 3;
```

**Output:**

<img width="671" height="203" alt="438887980-690411a0-d15d-4428-af4d-df620dbb53db" src="https://github.com/user-attachments/assets/6edb44b2-4e93-46d8-b562-ee9da8766225" />


## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.
