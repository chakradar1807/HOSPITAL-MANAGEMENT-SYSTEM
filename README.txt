Hospital Management System
---------------------------
Language: Java
Database: MySQL

Features:
- Add/View Out-Patients
- Update Appointment Status
- Add/View In-Patients with Alarm Time

How to Run:
1. Create database using sql/hospitaldb.sql
2. Compile:
   javac -cp ".;lib/mysql-connector-j-8.4.0.jar" src/*.java
3. Run:
   java -cp ".;lib/mysql-connector-j-8.4.0.jar;src" Main
