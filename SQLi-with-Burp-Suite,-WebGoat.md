## What is SQL injection?
SQL injection is a type of cyber attack where a hacker inserts malicious SQL code into an application's queries to gain access to unauthorized data and perform harmful database operations.

## Can you give an example of how a hacker could use SQL injection to gain unauthorized access?
Here is an example of how a hacker could exploit SQL injection:

A web page query looks like:
"SELECT * FROM Users WHERE Username = '"+ entered_username +"' AND Password = '"+ entered_password +"'"

A hacker enters the username: ' OR 1=1--
This modifies the query to always return true and log them in without knowing the password:

"SELECT * FROM Users WHERE Username = '' OR 1=1--' AND Password = '"+ entered_password +"'"

## What are some ways to prevent SQL injection attacks on a web server?
- Use parameterized queries instead of string concatenation
- Validate and sanitize user input
- Use the principle of least privilege for database users
- Install a web application firewall to filter malicious requests
- Keep frameworks and databases updated with the latest security patches

## Source
https://www.varonis.com/blog/sql-injection-identification-and-prevention-part-1

## What I want to learn more about