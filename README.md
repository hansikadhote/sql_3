# sql_3
use college_demo;
insert into Department (dept_id,dept_name)
values(1,'electrical'),
(2,'ECE');
 select*from department;
 insert into student(roll_no,name,aadhar_no,dept_id)
 values (101,'manthan','123456789123',1),
 (201,'Radha','987654321987',2);
 select*from student;
 insert into course (course_id,course_name,dept_id)
 values(1,'maths',1),
 (2,'socialscience',2);
 select*from course;
 insert into enrollment(roll_no,course_id,semester,grade)
 values (101,1,1,'B'),
 (201,2,3,'A');
 select*from enrollment;
