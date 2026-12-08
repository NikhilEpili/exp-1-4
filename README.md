# exp-1-4
# BDA Practical Exam – Solutions to All 5 Questions

# Q1. To create Employee data with salary in a single table

**Reference:** Experiment 2 – MySQL employee table creation, pages 1 and 2.

### Step 1: Open the terminal and start MySQL

```
mysql -u root -p
```

Enter your lab MySQL password. In the default Cloudera QuickStart environment, this is commonly `cloudera`.

### Step 2: Create a database

```
CREATE DATABASE IF NOT EXISTS company;

USE company;
```

### Step 3: Create the employee table

```
CREATE TABLE employee
(
    empid INT PRIMARY KEY,
    name VARCHAR(30),
    department VARCHAR(20),
    salary INT
);
```

### Step 4: Insert employee records

```
INSERT INTO employee VALUES
(101,'Amit','HR',25000),
(102,'Rahul','IT',40000),
(103,'Sneha','Finance',45000),
(104,'Neha','Marketing',35000),
(105,'Ravi','Sales',30000);
```

### Step 5: Display the employee records

```
SELECT * FROM employee;
```

**Expected output:**

| empid | name  | department | salary |
| ----- | ----- | ---------- | ------ |
| 101   | Amit  | HR         | 25000  |
| 102   | Rahul | IT         | 40000  |
| 103   | Sneha | Finance    | 45000  |
| 104   | Neha  | Marketing  | 35000  |
| 105   | Ravi  | Sales      | 30000  |

### Step 6: Exit MySQL

```
EXIT;
```

**Result:** Employee data along with salary has been successfully created and displayed in a single table.

### Additional commands if the examiner asks

```
DESCRIBE employee;

SELECT name, salary FROM employee;

SELECT MAX(salary) FROM employee;

SELECT AVG(salary) FROM employee;
```

---

# Q2. Create two DataFrames containing roll no, name, class and roll no, subject, marks. Merge both DataFrames and print the output.

The question does not specify Pandas or PySpark, so I have provided both methods. For a BDA practical using Cloudera, prepare the PySpark method as well.

## Method 1: Using Python Pandas

### Step 1: Import Pandas

```
import pandas as pd
```

### Step 2: Create the first DataFrame

```
df1 = pd.DataFrame({
    'roll_no': [1, 2, 3],
    'name': ['Amit', 'Rahul', 'Sneha'],
    'class': ['TY', 'TY', 'TY']
})

print(df1)
```

**Output:**

| roll_no | name  | class |
| ------- | ----- | ----- |
| 1       | Amit  | TY    |
| 2       | Rahul | TY    |
| 3       | Sneha | TY    |

### Step 3: Create the second DataFrame

```
df2 = pd.DataFrame({
    'roll_no': [1, 2, 3],
    'subject': ['BDA', 'BDA', 'BDA'],
    'marks': [85, 90, 78]
})

print(df2)
```

**Output:**

| roll_no | subject | marks |
| ------- | ------- | ----- |
| 1       | BDA     | 85    |
| 2       | BDA     | 90    |
| 3       | BDA     | 78    |

### Step 4: Merge both DataFrames

```
result = pd.merge(df1, df2, on='roll_no')

print(result)
```

**Final output:**

| roll_no | name  | class | subject | marks |
| ------- | ----- | ----- | ------- | ----- |
| 1       | Amit  | TY    | BDA     | 85    |
| 2       | Rahul | TY    | BDA     | 90    |
| 3       | Sneha | TY    | BDA     | 78    |

## Method 2: Using PySpark in Cloudera

Open the terminal and execute:

```
pyspark
```

### Complete program

```
data1 = [
    (1, "Amit", "TY"),
    (2, "Rahul", "TY"),
    (3, "Sneha", "TY")
]

df1 = sqlContext.createDataFrame(
    data1, ["roll_no", "name", "class"]
)

df1.show()

data2 = [
    (1, "BDA", 85),
    (2, "BDA", 90),
    (3, "BDA", 78)
]

df2 = sqlContext.createDataFrame(
    data2, ["roll_no", "subject", "marks"]
)

df2.show()

result = df1.join(df2, "roll_no", "inner")

result.show()
```

**Expected output:**

```
+-------+-----+-----+-------+-----+
|roll_no| name|class|subject|marks|
+-------+-----+-----+-------+-----+
|      1| Amit|   TY|    BDA|   85|
|      2|Rahul|   TY|    BDA|   90|
|      3|Sneha|   TY|    BDA|   78|
+-------+-----+-----+-------+-----+
```

The row order may vary in PySpark.

**Result:** Both DataFrames are successfully merged using the common column `roll_no`.

**Viva question:** Why do we use `roll_no` to merge?

**Answer:** Because roll number is the common column in both DataFrames and is used to match corresponding student records.

---

# Q3. Create a table in Hive and display the employee records after loading the data into the table.

**Reference:** Experiment 3, pages 1–3. Your lab experiment creates a CSV file, uploads it to HDFS, creates a Hive table and loads the CSV data into it.

**Create CSV file**

Local file system

**Upload file to HDFS**

hdfs dfs -put

**Create Hive database and table**

**Load data into table**

LOAD DATA INPATH

**Display employee records**

SELECT \* FROM employee;

## Part A: Commands in Linux terminal

### Step 1: Create a local directory

```
mkdir -p /home/cloudera/exp3

cd /home/cloudera/exp3
```

### Step 2: Create an employee CSV file

This is the same `cat` and `EOF` method used in your experiment.

```
cat << 'EOF' > employee.csv
1,Pooja,IT,50000
2,Reena,HR,45000
3,Vishal,Marketing,55000
4,Vijay,Sales,60000
5,Rahul,DWM,48000
EOF
```

### Step 3: Verify the local file

```
cat employee.csv
```

### Step 4: Create a directory in HDFS

```
hdfs dfs -mkdir -p /input
```

### Step 5: Upload the CSV file to HDFS

```
hdfs dfs -put /home/cloudera/exp3/employee.csv /input/
```

### Step 6: Verify the uploaded file

```
hdfs dfs -cat /input/employee.csv
```

### Step 7: Start Hive

```
hive
```

## Part B: Commands inside Hive

### Step 8: Create a database

```
CREATE DATABASE IF NOT EXISTS companydb;

USE companydb;
```

### Step 9: Create the employee table

```
CREATE TABLE IF NOT EXISTS employee
(
    id INT,
    name STRING,
    dept STRING,
    salary DOUBLE
)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
STORED AS TEXTFILE;
```

### Step 10: Load data into the table

```
LOAD DATA INPATH '/input/employee.csv'
INTO TABLE employee;
```

### Step 11: Display the table structure

```
DESCRIBE employee;
```

**Output:**

| Column | Data type |
| ------ | --------- |
| id     | int       |
| name   | string    |
| dept   | string    |
| salary | double    |

### Step 12: Display employee records

```
SELECT * FROM employee;
```

**Expected output:**

| id | name   | dept      | salary  |
| -- | ------ | --------- | ------- |
| 1  | Pooja  | IT        | 50000.0 |
| 2  | Reena  | HR        | 45000.0 |
| 3  | Vishal | Marketing | 55000.0 |
| 4  | Vijay  | Sales     | 60000.0 |
| 5  | Rahul  | DWM       | 48000.0 |

**Result:** The employee data has been successfully loaded from HDFS into the Hive table and displayed.

### Additional queries from Experiment 3

These are useful if your examiner asks you to perform additional operations.

**Display employees with salary greater than 50000:**

```
SELECT * FROM employee
WHERE salary > 50000;
```

**Perform basic descriptive analytics:**

```
SELECT
    COUNT(*) AS total_employees,
    AVG(salary) AS avg_salary,
    MIN(salary) AS min_salary,
    MAX(salary) AS max_salary,
    SUM(salary) AS total_salary
FROM employee;
```

| Operation       | Output |
| --------------- | ------ |
| Total employees | 5      |
| Average salary  | 51600  |
| Minimum salary  | 45000  |
| Maximum salary  | 60000  |
| Total salary    | 258000 |

---

# Q4. Create a table in Hive and add a partition as country='AUS'.

This question extends Experiment 3 by introducing Hive partitioning.

## Part A: Create the partition

### Step 1: Start Hive

```
hive
```

### Step 2: Create and select a database

```
CREATE DATABASE IF NOT EXISTS companydb;

USE companydb;
```

### Step 3: Create a partitioned table

```
CREATE TABLE employee_partition
(
    id INT,
    name STRING,
    dept STRING,
    salary DOUBLE
)
PARTITIONED BY (country STRING)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
STORED AS TEXTFILE;
```

### Step 4: Add the partition

```
ALTER TABLE employee_partition
ADD PARTITION (country='AUS');
```

### Step 5: Display the partition

```
SHOW PARTITIONS employee_partition;
```

**Output:**

```
country=AUS
```

**Your question is technically completed here.** However, if the examiner asks you to load and display records from the partition, continue with the following steps.

## Part B: Load data into the partition

### Step 6: Exit Hive

```
EXIT;
```

### Step 7: Create a CSV file in the Linux terminal

```
cd /home/cloudera

cat << 'EOF' > aus.csv
101,John,IT,60000
102,David,HR,55000
103,Emma,Finance,65000
EOF
```

### Step 8: Upload the file to HDFS

```
hdfs dfs -mkdir -p /input

hdfs dfs -put aus.csv /input/
```

### Step 9: Start Hive

```
hive
```

```
USE companydb;
```

### Step 10: Load data into the AUS partition

```
LOAD DATA INPATH '/input/aus.csv'
INTO TABLE employee_partition
PARTITION (country='AUS');
```

### Step 11: Display the records

```
SELECT * FROM employee_partition
WHERE country='AUS';
```

**Expected output:**

| id  | name  | dept    | salary  | country |
| --- | ----- | ------- | ------- | ------- |
| 101 | John  | IT      | 60000.0 | AUS     |
| 102 | David | HR      | 55000.0 | AUS     |
| 103 | Emma  | Finance | 65000.0 | AUS     |

### Understanding partitioning

Only the AUS partition is created in this practical. Other countries illustrate how additional partitions could be organized.

**Viva question:** Why do we use partitioning in Hive?

**Answer:** Partitioning divides a large table into smaller sections based on a column such as country or year. This improves query performance because Hive can scan only the required partition instead of the entire table.

---

# Q5. Hadoop Basic Commands – All 22 Commands

**Reference:** Experiment 1 and your provided ProjectPro Hadoop commands tutorial.&#x20;

I have arranged the commands in the same order as the website and used common file and directory names so you can practice them sequentially.

## Initial setup

Open the Linux terminal in Cloudera.

Create three sample files in your local file system:

```
cd /home/cloudera

echo "Welcome to Hadoop" > sample1.txt

echo "Big Data Analytics" > sample2.txt

echo "HDFS Practical Exam" > sample3.txt

mkdir -p /home/cloudera/backup
```

## 1. help

Displays available Hadoop commands and their descriptions.

```
hadoop fs -help
```

For a specific command:

```
hadoop fs -help ls
```

## 2. usage

Displays the syntax of a particular command.

```
hadoop fs -usage ls
```

## 3. ls

Lists files and directories in HDFS.

```
hadoop fs -ls /
```

To display the user directory:

```
hadoop fs -ls /user/cloudera
```

To display files recursively:

```
hadoop fs -ls -R /user/cloudera
```

## 4. mkdir

Creates a directory in HDFS.

```
hadoop fs -mkdir /user/cloudera/practical
```

Create another directory for later operations:

```
hadoop fs -mkdir /user/cloudera/practical2
```

## 5. copyFromLocal

Copies a file from the local system to HDFS.

```
hadoop fs -copyFromLocal sample1.txt /user/cloudera/practical/
```

## 6. put

Uploads a local file to HDFS.

```
hadoop fs -put sample2.txt /user/cloudera/practical/
```

## 7. moveFromLocal

Moves a local file to HDFS and removes the original local file.

```
hadoop fs -moveFromLocal sample3.txt /user/cloudera/practical/
```

## 8. du

Displays file sizes in HDFS.

```
hadoop fs -du /user/cloudera/practical
```

Human-readable format:

```
hadoop fs -du -h /user/cloudera/practical
```

## 9. df

Displays HDFS storage capacity and available space.

```
hadoop fs -df
```

## 10. expunge

Clears eligible files from HDFS Trash.

```
hadoop fs -expunge
```

Avoid running this on a shared lab environment without permission, since it affects trash contents.

## 11. cat

Displays the contents of an HDFS file.

```
hadoop fs -cat /user/cloudera/practical/sample1.txt
```

**Output:**

```
Welcome to Hadoop
```

## 12. cp

Copies a file from one HDFS directory to another HDFS directory.

```
hadoop fs -cp /user/cloudera/practical/sample1.txt /user/cloudera/practical2/
```

## 13. mv

Moves a file from one HDFS directory to another.

```
hadoop fs -mv /user/cloudera/practical/sample2.txt /user/cloudera/practical2/
```

## 14. rm

Deletes a file from HDFS.

```
hadoop fs -rm /user/cloudera/practical/sample3.txt
```

To delete a directory recursively, create a temporary directory first:

```
hadoop fs -mkdir /user/cloudera/temp_exam

hadoop fs -rm -r /user/cloudera/temp_exam
```

## 15. tail

Displays the last 1 KB of a file.

```
hadoop fs -tail /user/cloudera/practical/sample1.txt
```

To continuously monitor the end of the file:

```
hadoop fs -tail -f /user/cloudera/practical/sample1.txt
```

Press `Ctrl+C` to stop monitoring.

## 16. copyToLocal

Copies a file from HDFS to the local system.

```
hadoop fs -copyToLocal /user/cloudera/practical/sample1.txt /home/cloudera/backup/
```

## 17. get

Downloads a file from HDFS to the local system.

```
hadoop fs -get /user/cloudera/practical2/sample2.txt /home/cloudera/backup/
```

## 18. touchz

Creates an empty file in HDFS.

```
hadoop fs -touchz /user/cloudera/practical/empty.txt
```

## 19. setrep

Changes the replication factor of a file.

```
hadoop fs -setrep -w 1 /user/cloudera/practical/sample1.txt
```

Here, `1` represents the replication factor.

## 20. chgrp

Changes the group ownership of a file or directory.

```
sudo -u hdfs hadoop fs -chgrp -R cloudera /user/cloudera/practical
```

## 21. chown

Changes the owner of a file or directory.

```
sudo -u hdfs hadoop fs -chown -R cloudera /user/cloudera/practical
```

To change both owner and group:

```
sudo -u hdfs hadoop fs -chown -R cloudera:cloudera /user/cloudera/practical
```

## 22. chmod

Changes file or directory permissions.

```
hadoop fs -chmod 700 /user/cloudera/practical
```

Here, `700` means the owner has read, write and execute permissions, while the group and others have no permissions.

---

# Quick Revision – All 22 Hadoop Commands

| No. | Command         | Purpose                       |
| --- | --------------- | ----------------------------- |
| 1   | `help`          | Command descriptions          |
| 2   | `usage`         | Command syntax                |
| 3   | `ls`            | List files and directories    |
| 4   | `mkdir`         | Create directory              |
| 5   | `copyFromLocal` | Local → HDFS                  |
| 6   | `put`           | Local → HDFS                  |
| 7   | `moveFromLocal` | Move local → HDFS             |
| 8   | `du`            | File storage usage            |
| 9   | `df`            | Filesystem capacity           |
| 10  | `expunge`       | Clear eligible trash contents |
| 11  | `cat`           | Display file contents         |
| 12  | `cp`            | Copy within HDFS              |
| 13  | `mv`            | Move within HDFS              |
| 14  | `rm`            | Delete files or directories   |
| 15  | `tail`          | Display last 1 KB             |
| 16  | `copyToLocal`   | HDFS → Local                  |
| 17  | `get`           | HDFS → Local                  |
| 18  | `touchz`        | Create empty file             |
| 19  | `setrep`        | Change replication factor     |
| 20  | `chgrp`         | Change group                  |
| 21  | `chown`         | Change owner                  |
| 22  | `chmod`         | Change permissions            |

## Important: Understand file transfer commands

Remember the direction of file transfer. The examiner may ask the difference between these commands.

---

# Common errors you may face during the practical

These are particularly important because some of them occurred in your uploaded lab experiments.

| Error                     | Solution                                |
| ------------------------- | --------------------------------------- |
| NameNode is in safe mode  | Check safe mode status                  |
| File already exists       | Use a new filename or directory         |
| No such file or directory | Verify the file path                    |
| Permission denied         | Check ownership and permissions         |
| Hive parse exception      | Check spelling, commas and semicolons   |
| MySQL access denied       | Check username and password             |
| Hive table already exists | Use `IF NOT EXISTS` or a new table name |

### Safe mode error

This error occurred on page 1 of your Experiment 1 PDF.

Check the status:

```
hdfs dfsadmin -safemode get
```

If your instructor permits leaving safe mode:

```
hdfs dfsadmin -safemode leave
```

### Local and HDFS directory confusion

Remember these two commands:

```
ls /home/cloudera
```

Displays local files.

```
hadoop fs -ls /user/cloudera
```

Displays HDFS files.

### Important distinction between MySQL and Hive

| MySQL                                   | Hive                                     |
| --------------------------------------- | ---------------------------------------- |
| Start using `mysql -u root -p`          | Start using `hive`                       |
| Uses `VARCHAR`                          | Commonly uses `STRING`                   |
| Supports primary keys in this lab setup | Older Hive does not enforce primary keys |
| Uses `INSERT INTO` in Experiment 2      | Uses `LOAD DATA INPATH` in Experiment 3  |
| Relational database                     | Data warehouse system                    |
