# DBMS-1

SQL script analysis
The script sets up and interacts with a database table named FeePayments, demonstrating basic SQL data definition and transaction control language (TCL) commands.
Script breakdown
DROP TABLE IF EXISTS FeePayments;: This command removes the FeePayments table if it already exists in the database.
CREATE TABLE FeePayments (...): This defines a new table named FeePayments with the following columns:
payment_id: An integer that acts as the PRIMARY KEY, meaning it is a unique identifier for each payment.
student_name: A string with a maximum length of 100 characters that cannot be NULL.
amount: A decimal number with a check constraint that ensures the value is always greater than 0.
payment_date: A date value that cannot be NULL.
START TRANSACTION;: This initiates a new database transaction. All subsequent SQL statements will be treated as a single unit of work.
INSERT INTO FeePayments VALUES (1, 'Ashish', 5000.00, '2024-06-01');: A new record is inserted into the table.
INSERT INTO FeePayments VALUES (2, 'Smaran', 4500.00, '2024-06-02');: Another record is inserted.
INSERT INTO FeePayments VALUES (3, 'Vaibhav', 5500.00, '2024-06-03');: A third record is inserted.
COMMIT;: This command saves all changes from the transaction, making them permanent in the database.
Output 1: After COMMIT
The SELECT * FROM FeePayments; statement after the COMMIT shows the three successfully inserted records.
payment_id | student_name | amount   | payment_date
-----------|--------------|----------|-------------
1          | Ashish       | 5000.00  | 2024-06-01
2          | Smaran       | 4500.00  | 2024-06-02
3          | Vaibhav      | 5500.00  | 2024-06-03
Script breakdown (continued)
START TRANSACTION;: A new transaction begins.
INSERT INTO FeePayments VALUES (4, 'Kiran', 6000.00, '2024-06-04');: A new record is inserted.
INSERT INTO FeePayments VALUES (1, 'Ashish', -2000.00, '2024-06-05');: This statement attempts to insert a record that violates two constraints:
Primary Key Constraint: payment_id 1 already exists.
Check Constraint: The amount value is not greater than 0.
ROLLBACK;: Because of the violation or general practice, this command is executed, which discards all changes made since the last START TRANSACTION;.
Output 2: After ROLLBACK
The second SELECT * FROM FeePayments; shows that the record for 'Kiran' was discarded, and the original three records are unchanged.
payment_id | student_name | amount   | payment_date
-----------|--------------|----------|-------------
1          | Ashish       | 5000.00  | 2024-06-01
2          | Smaran       | 4500.00  | 2024-06-02
3          | Vaibhav      | 5500.00  | 2024-06-03
Script breakdown (continued)
START TRANSACTION;: A third transaction begins.
INSERT INTO FeePayments VALUES (5, 'Ravi', 4800.00, '2024-06-06');: A new record is inserted.
INSERT INTO FeePayments VALUES (6, NULL, 5200.00, '2024-06-07');: This attempts to insert a record with a NULL student_name, which violates the NOT NULL constraint.
ROLLBACK;: Because of the constraint violation, all changes in this transaction are undone.
Output 3: After second ROLLBACK
The third SELECT * FROM FeePayments; shows that the record for 'Ravi' was discarded, and the table remains unchanged.
payment_id | student_name | amount   | payment_date
-----------|--------------|----------|-------------
1          | Ashish       | 5000.00  | 2024-06-01
2          | Smaran       | 4500.00  | 2024-06-02
3          | Vaibhav      | 5500.00  | 2024-06-03
Output 4: Final query
The final SELECT * FROM FeePayments; confirms that the table state is the same as after the first successful COMMIT.
payment_id | student_name | amount   | payment_date
-----------|--------------|----------|-------------
1          | Ashish       | 5000.00  | 2024-06-01
2          | Smaran       | 4500.00  | 2024-06-02
3          | Vaibhav      | 5500.00  | 2024-06-03
README file for the SQL script
Project: Fee Payments SQL Script
This project contains a simple SQL script that demonstrates the creation of a FeePayments table and showcases the use of database transactions, including COMMIT and ROLLBACK, along with several table constraints.
Prerequisites
To run this script, you will need a database management system (DBMS) that supports standard SQL, such as:
MySQL
MariaDB
PostgreSQL
File contents
fee_payments_script.sql: The SQL script file containing all the database commands.
How to use
Run the script in a SQL client:
Copy and paste the entire script into your preferred SQL client.
Execute the script line by line or all at once.
Observe the output:
The script includes SELECT * FROM FeePayments; statements at key points to display the state of the table.
The output demonstrates how COMMIT makes changes permanent and how ROLLBACK discards them.
You will also see how constraint violations (PRIMARY KEY, NOT NULL, and CHECK) cause transactions to fail, preserving the database's integrity.
Script details
The script performs the following actions:
Initial Setup: Drops the FeePayments table if it exists and then creates it with several constraints (PRIMARY KEY, NOT NULL, CHECK).
Successful Transaction: Inserts three valid records and commits the changes.
Failed Transaction (Rollback 1): Attempts to insert a duplicate primary key and a negative amount. The ROLLBACK command is then used to discard these changes.
Failed Transaction (Rollback 2): Attempts to insert a NULL value into a NOT NULL column. Another ROLLBACK prevents the changes from being saved.
Author
This script was created for demonstration purposes to illustrate SQL transaction concepts.
