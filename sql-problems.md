**1. Combining Two Tables**

SELECT p.firstName, p.lastName, a.city, a.state
FROM Person p
LEFT JOIN Address a
ON p.personId = a.personId

**I basically Joined two tables, different row values from two different tables and used Left Join instead of a regular Join to include the data from the 
Person table as their info was needed regardless if they were present in the second table Address **


**2. Employees Earning More than their Managers**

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


**3. 182. Duplicate Emails**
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

**4. Second Highest Salary**
Table: Employee

+-------------+------+
| Column Name | Type |
+-------------+------+
| id          | int  |
| salary      | int  |
+-------------+------+
id is the primary key (column with unique values) for this table.
Each row of this table contains information about the salary of an employee.
 

Write a solution to find the second highest distinct salary from the Employee table. If there is no second highest salary, return null (return None in Pandas).

The result format is in the following example.

My Query:

SELECT MAX(salary) AS SecondHighestSalary 
FROM
(SELECT salary, 
DENSE_RANK() OVER(ORDER BY salary DESC) AS rnk
FROM Employee) as E
WHERE rnk = 2

Learnings: Making a window table and using it inside the from statement was something new I had to look up stack overflow for this one but I understand it better now

**5. Ranking Scores**
Table: Scores

+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| id          | int     |
| score       | decimal |
+-------------+---------+
id is the primary key (column with unique values) for this table.
Each row of this table contains the score of a game. Score is a floating point value with two decimal places.
 

Write a solution to find the rank of the scores. The ranking should be calculated according to the following rules:

The scores should be ranked from the highest to the lowest.
If there is a tie between two scores, both should have the same ranking.
After a tie, the next ranking number should be the next consecutive integer value. In other words, there should be no holes between ranks.
Return the result table ordered by score in descending order.

The result format is in the following example.

My Query:
Select score,
DENSE_RANK() OVER(ORDER BY score DESC) AS "Rank"
FROM Scores
Learnings: Was aware about dense rank but this query was a little slower on the running side maybe query optimization moving forward???







