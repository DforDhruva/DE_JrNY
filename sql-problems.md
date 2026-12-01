_1. Combining Two Tables_

SELECT p.firstName, p.lastName, a.city, a.state
FROM Person p
LEFT JOIN Address a
ON p.personId = a.personId

**I basically Joined two tables, different row values from two different tables and used Left Join instead of a regular Join to include the data from the 
Person table as their info was needed regardless if they were present in the second table Address **


2. Employees Earning More than their Managers

Table: Employee

+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| id          | int     |
| name        | varchar |
| salary      | int     |
| managerId   | int     |
+-------------+---------+
id is the primary key (column with unique values) for this table.
Each row of this table indicates the ID of an employee, their name, salary, and the ID of their manager.
 

Write a solution to find the employees who earn more than their managers.

Return the result table in any order.

The result format is in the following example.

My Query:

SELECT m.name AS Employee
FROM Employee e
JOIN Employee m 
ON e.id = m.managerId
WHERE m.salary > e.salary

Learnings: The concept of self joins seems confusing to me but I did encounter this problem before and learned that I was just comparing the employee Ids with the manager ID column, after running a failed test the tables visuals helped me compare the salaries of two entities to get the solution.


3. 182. Duplicate Emails
  Table: Person

+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| id          | int     |
| email       | varchar |
+-------------+---------+
id is the primary key (column with unique values) for this table.
Each row of this table contains an email. The emails will not contain uppercase letters.
 

Write a solution to report all the duplicate emails. Note that it's guaranteed that the email field is not NULL.

Return the result table in any order.

The result format is in the following example.

 

Example 1:

Input: 
Person table:
+----+---------+
| id | email   |
+----+---------+
| 1  | a@b.com |
| 2  | c@d.com |
| 3  | a@b.com |
+----+---------+
Output: 
+---------+
| Email   |
+---------+
| a@b.com |
+---------+
Explanation: a@b.com is repeated two times.

My Query: 
SELECT email
FROM Person
HAVING COUNT(email) > 2

Learnings: Simply put just filtered the duplicate mails by using the HAVING function, the order of execution in SQL MATTERS A LOT
