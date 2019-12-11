# SQL
- Its a language that is designed to allow both technical and non-technical users query, manipulate and transform data from a relational database
- SQL is a simple, safe and scalable storage for websites and mobile apps
- Important to know what a relational database is. It is a collection of related tables
- You can interact with databases using SQL
- In order to retrieve data from SQL you need to write SELECT statements referred to as queries 
- Queries are made up of columns and rows like excel
- You can use logical operators 
- Examples:
`=	Case sensitive exact string comparison (notice the single equals)	col_name = "abc"
!= or <>	Case sensitive exact string inequality comparison	col_name != "abcd"
LIKE	Case insensitive exact string comparison	col_name LIKE "ABC"
NOT LIKE	Case insensitive exact string inequality comparison	col_name NOT LIKE "ABCD"
%	Used anywhere in a string to match a sequence of zero or more characters (only with LIKE or NOT LIKE)	col_name LIKE "%AT%"
(matches "AT", "ATTIC", "CAT" or even "BATS")
_	Used anywhere in a string to match a single character (only with LIKE or NOT LIKE)	col_name LIKE "AN_"
(matches "AND", but not "AN")
IN (…)	String exists in a list	col_name IN ("A", "B", "C")
NOT IN (…)	String does not exist in a list	col_name NOT IN ("D", "E", "F")`
- Database normalization: it minimizes duplicate data in any single table and allows for data in the database to grow independently of each other 
- JOIN clause in a query, we can combine row data across two separate tables using this unique key.