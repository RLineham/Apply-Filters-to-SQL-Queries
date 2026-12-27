[<Back to Profile](https://github.com/RLineham/RLineham)
# Apply Filters to SQL Queries

## Project description
You are a security professional at a large organization. Part of your job is to investigate security issues to help keep the system secure. You recently discovered some potential security issues that involve login attempts and employee machines.
Your task is to examine the organization’s data in their employees and log_in_attempts tables. You’ll need to use SQL filters to retrieve records from different datasets and investigate the potential security issues.

## Retrieve after hours failed login attempts
You recently discovered a potential security incident that occurred after business hours. To investigate this, you need to query the log_in_attempts table and review after hours login activity. Use filters in SQL to create a query that identifies all failed login attempts that occurred after 18:00. 

    SELECT *
    FROM log_in_attempts
    WHERE success = 0 AND login_time > ‘18:00:00’;

## Retrieve login attempts on specific dates
A suspicious event occurred on 2022-05-09. To investigate this event, you want to review all login attempts which occurred on this day and the day before. Use filters in SQL to create a query that identifies all login attempts that occurred on 2022-05-09 or 2022-05-08. 

    SELECT *
    FROM log_in_attempts
    WHERE login_date = ‘2022-05-09’ OR login_date = ‘2022-05-08’;

## Retrieve login attempts outside of Mexico
    SELECT *
    FROM log_in_attempts
    WHERE NOT country LIKE ‘Mex%’;
Using the NOT modifier to find all login attempts outwith the specified location. As Mexico is saved as both Mexico and Mex, I have included the "LIKE" operator with the "%" wildcard symbol.

## Retrieve employees in Marketing
Your team wants to perform security updates on specific employee machines in the Marketing department. You’re responsible for getting information on these employee machines and will need to query the employees table. Use filters in SQL to create a query that identifies all employees in the Marketing department for all offices in the East building. 

    SELECT *
    FROM employees
    WHERE department = ‘Marketing’ AND office LIKE ‘East%’;

## Retrieve employees in Finance or Sales
    SELECT *
    FROM employees
    WHERE department = ‘Finance’ OR department = ‘Sales’;
Using the SQL to query the employees table using the WHERE action to only return employees from specified departments, either finance or sales department using the OR action and specifying the string to lookup.

## Retrieve all employees not in IT
    SELECT *
    FROM employees
    WHERE NOT department = ‘Information Technology’;
Using the NOT action in SQL to retrieve all employees that does not constrain the specified string in the department column. 

## Summary
Overall, SQL filters are useful as they allow you to efficiently find information held within a database that would be too time consuming to find manually. It is also important to have an understanding of SQL filters to ensure I can properly defend against tactics of malicious actors such as SQL injection attacks.
