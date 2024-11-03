1)CREATE TABLE Student(
  reg_no INT PRIMARY KEY,
  name VARCHAR(20),
  m1 INT,
  m2 INT,
  m3 INT,
  m4 INT,
  m5 INT);
![Screenshot (165)](https://github.com/user-attachments/assets/30954e82-e4b6-42fc-8463-56f7c876ba1c)

2)ALTER TABLE Student ADD dept VARCHAR(10);
![Screenshot (166)](https://github.com/user-attachments/assets/021e996c-67e9-4965-9fd0-11b8798b0065)

3)INSERT INTO Student VALUES(7001,'Santhiya',99,78,96,95,99);
INSERT INTO Student VALUES(7002,'Saranya',99,79,96,83,91);
INSERT INTO student VALUES(7003,'Priya',80,87,86,94,74);
INSERT INTO student VALUES(7004,'Akshaya',91,81,94,79,88);
INSERT INTO student VALUES(7005,'Vidhya',99,87,85,90,97);
![Screenshot (167)](https://github.com/user-attachments/assets/c9d54226-96ff-4173-89cb-4546cf514fb0)

4)SELECT * FROM Student;
SELECT reg_no,name FROM Student;
![Screenshot (168)](https://github.com/user-attachments/assets/f252b434-4df3-4f2b-adfc-49b3e068a47b)

5)SELECT * FROM Student 
WHERE name='Vidhya';
![Screenshot (169)](https://github.com/user-attachments/assets/e7341040-b5b2-4545-a819-f1cdb267b08f)
6)SELECT * FROM Student 
WHERE m5>90;
![Screenshot (170)](https://github.com/user-attachments/assets/0b11a524-b4a0-4edb-8232-94c4a3da2eef)

7)SELECT * FROM Student 
WHERE name LIKE 's%';
![Screenshot (171)](https://github.com/user-attachments/assets/abb7e710-ed00-4880-a97b-a7c2faa879b8)
8)SELECT * FROM Student 
ORDER BY m1 ;
![Screenshot (172)](https://github.com/user-attachments/assets/f4287604-0eb2-4d12-baf8-932ff3c8f1f7)

9)SELECT COUNT(*) FROM Student;
![Screenshot (173)](https://github.com/user-attachments/assets/03b9dbdc-3951-450d-8328-0293d15b83ee)

10)SELECT SUM(m1)
FROM Student;
SELECT SUM(m2)
FROM Student;
SELECT SUM(m3)
FROM Student;
SELECT SUM(m4)
FROM Student;
SELECT SUM(m5)
FROM Student;
![Screenshot (174)](https://github.com/user-attachments/assets/1bf45284-9a03-4d2d-be82-0dc0ac96daf5)

11)SELECT name,CHAR_LENGTH(name)
FROM Student;

12)SELECT UCASE(name)
FROM Student;
13)SELECT MIN(m1)
FROM Student;
![Screenshot (175)](https://github.com/user-attachments/assets/fe361bf3-3cbf-4201-9a2a-627dfe131018)

14)SELECT CONCAT(m1)
FROM Student;


15)ALTER TABLE student ADD COLUMN dept;
![Screenshot (176)](https://github.com/user-attachments/assets/29a00526-74b6-4205-a6f2-90f6e95f8d65)

16)
UPDATE Student SET dept='csbs';
![Screenshot (177)](https://github.com/user-attachments/assets/49647038-f039-4941-9ac1-37ad0c954a70)

17)
UPDATE Student
SET dept='aids'
WHERE reg_no=7005;

UPDATE Student
SET dept='it'
WHERE reg_no=7002;


UPDATE Student
SET dept='cse'
WHERE reg_no=7004;
![Screenshot (178)](https://github.com/user-attachments/assets/ecfbc947-1049-4872-bc34-5ef2bd975fad)

18)SELECT dept ,COUNT (reg_no) count
FROM Student
GROUP BY dept;
![Screenshot (179)](https://github.com/user-attachments/assets/6079f1df-b680-4cfc-a1f9-1cc68ae20815)

19)SELECT dept ,COUNT (reg_no) AS count
FROM Student
GROUP BY dept
HAVINg COUNT(reg_no)>1;
![Screenshot (180)](https://github.com/user-attachments/assets/fd9723b0-5a00-4cf4-8898-04fc8cdd9a05)








