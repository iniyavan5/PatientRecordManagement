Patient Record Management System:
Project Overview:
The Patient Record Management System is a Java-based web application developed using:
Servlets (Controller)
JSP (View)
JDBC (Database Connectivity)
Oracle Database (Backend)

MVC Architecture:
This application allows users to:
Add new patient records
View specific patient records
View all patient records
It performs proper validations and prevents duplicate entries.

Technologies Used:
Java
Servlets
JSP
JDBC
Oracle XE
Apache Tomcat
Eclipse IDE

Project Architecture (MVC):
Model        → PatientBean
DAO          → PatientDAO
Service      → Administrator
Controller   → MainServlet
View         → JSP & HTML pages
Database     → Oracle (PATIENT_TB)

Database Design:
Table: PATIENT_TB
Column Name	Datatype
PATIENTID	VARCHAR2(12 BYTE)
PATIENTNAME	VARCHAR2(50 BYTE)
DISEASE	VARCHAR2(50 BYTE)
ADMISSION_DATE	DATE
AGE	NUMBER
REMARKS	VARCHAR2(100 BYTE)

Sequence: PATIENT_SEQ
Start Value: 10
Max Value: 99
Increment By: 1

How To Run The Project:
Install Oracle XE
Create table PATIENT_TB
Create sequence PATIENT_SEQ
Update DB credentials in DBUtil.java
Deploy project in Apache Tomcat

Run:
http://localhost:8080/ProjectName/menu.html

Outputs:
1.Menu Page
File: menu.html
<img width="543" height="260" alt="image" src="https://github.com/user-attachments/assets/2c8f71fe-496c-4160-acc8-21efef4fbf80" />

2. Add Patient Page
File: addPatient.jsp
<img width="609" height="425" alt="image" src="https://github.com/user-attachments/assets/24ee7b8e-4519-49a7-a323-25db7d7f0b9e" />

3.Success Page
File:success.html
<img width="521" height="238" alt="image" src="https://github.com/user-attachments/assets/4a3f7afe-c507-4a64-84ac-bbc6441933d3" />

4.View Patient Page
File: viewPatient.jsp
<img width="522" height="322" alt="image" src="https://github.com/user-attachments/assets/7035a591-8998-4224-9e46-df0461758634" />

5.Display Patient Record
File: displayPatient.jsp
<img width="541" height="366" alt="image" src="https://github.com/user-attachments/assets/0e7dba5c-26e4-45d2-8897-0555d38e94e1" />

6.View All Patients Page
File: viewAllPatients.jsp
<img width="583" height="283" alt="image" src="https://github.com/user-attachments/assets/58f53dcf-7a6a-4757-9fef-c11072a8c6ee" />

7.Display All Records
File: displayAllPatients.jsp

<img width="530" height="322" alt="image" src="https://github.com/user-attachments/assets/1b999649-ddd2-483b-9563-6a3ecbf0b4da" />


Error Page
File: error.html // for all invalid exception in addrecord also for record exists will be acceseed
<img width="482" height="214" alt="image" src="https://github.com/user-attachments/assets/9f5c2bd8-031a-4ffa-8840-759da0944e88" />

File: displayAllPatients.jsp // initially no records in viewallrecords
<img width="1641" height="792" alt="image" src="https://github.com/user-attachments/assets/83e66708-e055-4ead-a571-317403a70296" />

File: displayPatient.jsp // invalid search in view record
<img width="510" height="228" alt="image" src="https://github.com/user-attachments/assets/8f2d1faf-a57b-4ab6-9c70-eb4ad71bcee9" />

Validations Implemented:
Null check
Patient name length ≥ 2
Disease length ≥ 2
Age > 0
Duplicate record prevention
Proper date handling

Test Cases Covered:
Test Case	Status
Add patient with valid values	✅
Add patient with invalid name	✅
Add patient with null values	✅
Add duplicate record	✅
View valid patient	✅
View invalid patient	✅
Fetch all records	✅
Fetch when table empty	✅



Developed By
Iniyavan RK
Java Web Application Project
