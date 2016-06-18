
					DATABASE
There are twenty nine tables in database. These are explaining below;
A.1	ATTENDANCE TABLE
This table stores attendance records.
Field	Type	Attributes	Null	Default	Extra
 scheduleid 	smallint 	UNSIGNED	No 	0 	 
 personid 	mediumint(8) 	UNSIGNED	No 	0 	 
 date 	Date	 	No 	0000-00-00 	 
 present 	enum('y', 'n')	 	No 	y 	 

A.2	AUTHORITY TABLE
This table stores authorities for each user group.
Field	Type	Attributes	Null	Default	Extra
 schoolid 	smallint(5) 	UNSIGNED	No 	0 	 
 userid 	tinyint(3) 	UNSIGNED	No 	0 	 
 adddrop 	enum('y', 'n')	 	No 	n 	 
 attendance 	enum('y', 'n')	 	No 	n 	 
 calendar 	enum('y', 'n')	 	No 	n 	 
 schedule 	enum('y', 'n')	 	No 	n 	 
 evaluate_question 	enum('y', 'n')	 	No 	n 	 
 evaluate_answer 	enum('y', 'n')	 	No 	n 	 
 semester 	enum('y', 'n')	 	No 	n 	 
 template 	enum('y', 'n')	 	No 	n 	 
 curriculum 	enum('y', 'n')	 	No 	n 	 
 course 	enum('y', 'n')	 	No 	n 	 
 person 	enum('y', 'n')	 	No 	n 	 
 student 	enum('y', 'n')	 	No 	n 	 

A.3	CALENDAR TABLE
This tables stores calendar events.
Field	Type	Attributes	Null	Default	Extra
 calendarid 	mediumint(8) 	UNSIGNED	No 	 	auto_increment 
 semesterid 	tinyint(3) 	UNSIGNED	No 	0 	 
 event 	varchar(255)	 	No 	 	 
 type 	tinyint(3) 	UNSIGNED	No 	1 	 
 begindate 	date	 	No 	0000-00-00 	 
 enddate 	date	 	Yes 	NULL 	 

A.4	COURSE CURRICULUM TABLE
This table stores course curriculum for each department.
Field	Type	Attributes	Null	Default	Extra
 curriculumid 	smallint(6)	 	No 	 	auto_increment 
 departmentid 	smallint(6)	 	No 	0 	 
 templateid 	smallint(6)	 	Yes 	NULL 	 
 semester 	tinyint(3) 	UNSIGNED	No 	0 	 
 type 	tinyint(3) 	UNSIGNED	No 	0 	 
 credit 	tinyint(4)	 	No 	0 	 

A.5	COURSE EQUAL PREREQUISITE TABLE
This table stores equal and prerequisite course for each course
Field	Type	Attributes	Null	Default	Extra
 templateid1 	mediumint(8) 	UNSIGNED	No 	0 	 
 templateid2 	mediumint(8) 	UNSIGNED	No 	0 	 
 type 	enum('e', 'p')	 	No 	e 	 

A.6	COURSE TEMPLATE TABLE
This table stores course template for each department.
Field	Type	Attributes	Null	Default	Extra
 templatecourseid 	smallint(5) 	UNSIGNED	No 	 	auto_increment 
 courseno 	varchar(10)	 	No 	 	 
 departmentid 	smallint(5) 	UNSIGNED	No 	0 	 
 coursetype 	tinyint(4)	 	No 	1 	 
 name 	varchar(50)	 	No 	 	 
 credit 	tinyint(3) 	UNSIGNED	No 	3 	 
 theory 	tinyint(3) 	UNSIGNED	No 	3 	 
 practice 	tinyint(3) 	UNSIGNED	No 	0 	 
 laboratory 	tinyint(3) 	UNSIGNED	No 	0 	 
 objective 	varchar(255)	 	Yes 	NULL 	 
 description 	mediumtext	 	Yes 	NULL 	 
 offeredsemester 	tinyint(4)	 	Yes 	NULL 	 
 technical 	enum('y', 'n')	 	No 	n 	 

A.7	DEPARTMENT TABLE
This table stores department for each faculty.
Field	Type	Attributes	Null	Default	Extra
 departmentid 	smallint(5) 	UNSIGNED	No 	 	auto_increment 
 departmentno 	varchar(10)	 	Yes 	NULL 	 
 facultyid 	smallint(5) 	UNSIGNED	No 	0 	 
 name 	varchar(50)	 	No 	 	 
 comment 	varchar(255)	 	Yes 	NULL 	 
 phone 	varchar(11)	 	Yes 	NULL 	 
 fax 	varchar(11)	 	Yes 	NULL 	 
 email 	varchar(60)	 	Yes 	NULL 	 
 web 	varchar(60)	 	Yes 	NULL 	 

A.8	EXAM TABLE
This table stores exams of course.
Field	Type	Attributes	Null	Default	Extra
 examid 	int(10) 	UNSIGNED	No 	 	auto_increment 
 courseid 	mediumint(8) 	UNSIGNED	No 	0 	 
 type 	tinyint(4)	 	No 	1 	 
 date 	date	 	No 	0000-00-00 	 
 duedate 	date	 	Yes 	NULL 	 
 comment 	mediumtext	 	No 	 	 
 header 	mediumtext	 	Yes 	NULL 	 
 footer 	mediumtext	 	Yes 	NULL 	 
 percentage 	tinyint(4)	 	No 	0 	 

A.9	FACULTY TABLE
This table stores faculty for each school.
Field	Type	Attributes	Null	Default	Extra
 facultyid 	smallint(5) 	UNSIGNED	No 	 	auto_increment 
 schoolid 	tinyint(3) 	UNSIGNED	No 	0 	 
 facultyno 	varchar(10)	 	No 	 	 
 name 	varchar(50)	 	No 	 	 
 comment 	varchar(255)	 	Yes 	NULL 	 
 phone 	varchar(11)	 	Yes 	NULL 	 
 fax 	varchar(11)	 	Yes 	NULL 	 
 email 	varchar(60)	 	Yes 	NULL 	 
 web 	varchar(60)	 	Yes 	NULL 	 

A.10	GRADE TABLE
This table stores grades for each student whose taken by him.
Field	Type	Attributes	Null	Default	Extra
 examid 	int(10) 	UNSIGNED	No 	0 	 
 personid 	mediumint(8) 	UNSIGNED	No 	0 	 
 grade 	float	 	Yes 	NULL 	 

A.11	HISTORY DISCIPLINE TABLE
This table stores discipline record for each person and student
Field	Type	Attributes	Null	Default	Extra
 disciplineid 	smallint(5) 	UNSIGNED	No 	 	auto_increment 
 educationid 	mediumint(8) 	UNSIGNED	No 	0 	 
 event 	varchar(255)	 	No 	 	 
 punishment 	varchar(255)	 	Yes 	NULL 	 
 eventdate 	date	 	No 	0000-00-00 	 

A.12	HISTORY EDUCATION TABLE
This table stores education history for each person and student.
Field	Type	Attributes	Null	Default	Extra
 educationid 	mediumint(8) 	UNSIGNED	No 	 	auto_increment 
 personid 	mediumint(8) 	UNSIGNED	No 	0 	 
 studentno 	varchar(10)	 	No 	 	 
 level 	tinyint(3) 	UNSIGNED	No 	0 	 
 here 	enum('y', 'n')	 	No 	n 	 
 school 	varchar(50)	 	Yes 	NULL 	 
 faculty 	varchar(50)	 	Yes 	NULL 	 
 department 	varchar(50)	 	Yes 	NULL 	 
 gradetype 	varchar(10)	 	Yes 	NULL 	 
 studyyear 	tinyint(3) 	UNSIGNED	Yes 	NULL 	 
 entrytype 	tinyint(3) 	UNSIGNED	Yes 	NULL 	 
 status 	tinyint(3) 	UNSIGNED	No 	0 	 
 registrationdate 	date	 	No 	0000-00-00 	 
 startdate 	date	 	Yes 	NULL 	 
 enddate 	date	 	Yes 	NULL 	 
 diplomano 	varchar(8)	 	Yes 	NULL 	 
 diplomatype 	varchar(50)	 	Yes 	NULL 	 
 diplomadate 	date	 	Yes 	NULL 	 
 diplomagrade 	float 	UNSIGNED	Yes 	NULL 	 
 gpa 	float 	UNSIGNED	Yes 	NULL 	 

A.13	HISTORY HEALTH TABLE
This table store health history for each person and student.
Field	Type	Attributes	Null	Default	Extra
 healthid 	mediumint(8) 	UNSIGNED	No 	 	auto_increment 
 personid 	mediumint(8) 	UNSIGNED	No 	0 	 
 problem 	mediumtext	 	No 	 	 
 startdate 	date	 	No 	0000-00-00 	 
 enddate 	date	 	No 	0000-00-00 	 

A.14	HISTORY LEGAL TABLE
This table stores legal history for each person and student.
Field	Type	Attributes	Null	Default	Extra
 legalid 	smallint(5) 	UNSIGNED	No 	 	auto_increment 
 personid 	mediumint(8) 	UNSIGNED	No 	0 	 
 punishment 	varchar(255)	 	No 	 	 
 event 	varchar(255)	 	No 	 	 
 society 	varchar(255)	 	No 	 	 
 startdate 	date	 	No 	0000-00-00 	 

A.15	HISTORY WORK TABLE
This table stores word history for each person and student.
Field	Type	Attributes	Null	Default	Extra
 workid 	smallint(5) 	UNSIGNED	No 	 	auto_increment 
 personid 	mediumint(8) 	UNSIGNED	No 	0 	 
 status 	varchar(50)	 	Yes 	NULL 	 
 here 	enum('y', 'n')	 	No 	n 	 
 society 	varchar(100)	 	No 	 	 
 unit 	varchar(100)	 	Yes 	NULL 	 
 department 	varchar(100)	 	Yes 	NULL 	 
 startdate 	date	 	No 	0000-00-00 	 
 enddate 	date	 	Yes 	NULL 	 

A.16	HOUR TABLE
This table stores course hour for each school.
Field	Type	Attributes	Null	Default	Extra
 hourid 	tinyint(3) 	UNSIGNED	No 	 	auto_increment 
 schoolid 	tinyint(3) 	UNSIGNED	No 	0 	 
 day 	tinyint(3) 	UNSIGNED	No 	0 	 
 hour 	tinyint(3) 	UNSIGNED	No 	0 	 
 Beginhour 	time	 	No 	00:00:00 	 
 endhour 	time	 	No 	00:00:00 	 
 closed 	enum('y', 'n')	 	Yes 	n 	 

A.17	LANG TABLE
This table stores language names and encoding codes.
Field	Type	Attributes	Null	Default	Extra
 langid 	tinyint(3) 	UNSIGNED	No 	 	auto_increment 
 name 	varchar(10)	 	No 	 	 
 encoding 	varchar(15)	 	No 	 	 

A.18	PERSON TABLE
This table stores persons and students.
Field	Type	Attributes	Null	Default	Extra
 personid 	mediumint(8) 	UNSIGNED	No 	 	auto_increment 
 schoolid 	tinyint(3) 	UNSIGNED	No 	0 	 
 personno 	varchar(10)	 	No 	 	 
 roomid 	smallint(5) 	UNSIGNED	Yes 	NULL 	 
 usergroup 	tinyint(3) 	UNSIGNED	No 	1 	 
 persontype 	tinyint(4)	 	No 	1 	 
 workstatus 	varchar(30)	 	Yes 	NULL 	 
 title 	varchar(10)	 	Yes 	NULL 	 
 firstname 	varchar(30)	 	No 	 	 
 lastname 	varchar(20)	 	No 	 	 
 sex 	enum('m', 'f')	 	No 	m 	 
 password 	varchar(32)	 	No 	 	 
 image 	enum('y', 'n')	 	Yes 	n 	 
 marital 	enum('y', 'n')	 	Yes 	n 	 
 driverlicence 	enum('y', 'n')	 	Yes 	n 	 
 bloodgroup 	varchar(10)	 	Yes 	NULL 	 
 healthstatus 	varchar(30)	 	Yes 	NULL 	 
 religion 	varchar(15)	 	Yes 	NULL 	 
 motherjob 	varchar(100)	 	Yes 	NULL 	 
 fatherjob 	varchar(100)	 	Yes 	NULL 	 
 country 	varchar(50)	 	Yes 	NULL 	 
 city 	varchar(30)	 	Yes 	NULL 	 
 Town 	varchar(50)	 	Yes 	NULL 	 
 address 	varchar(100)	 	Yes 	NULL 	 
 birthday 	date	 	No 	0000-00-00 	 
 birthlocation 	varchar(50)	 	No 	 	 
 fathername 	varchar(50)	 	No 	 	 
 mothername 	varchar(50)	 	No 	 	 
 idcity 	varchar(30)	 	No 	 	 
 idtown 	varchar(20)	 	No 	 	 
 idvolume 	varchar(10)	 	No 	 	 
 idpage 	smallint(5) 	UNSIGNED	No 	0 	 
 idfileno 	smallint(5) 	UNSIGNED	No 	0 	 
 iddate 	date	 	No 	0000-00-00 	 
 idserial 	varchar(10)	 	No 	 	 
 email 	varchar(100)	 	Yes 	NULL 	 
 mobile 	varchar(11)	 	Yes 	NULL 	 
 phone1 	varchar(11)	 	Yes 	NULL 	 
 phone2 	varchar(11)	 	Yes 	NULL 	 
 language 	tinyint(3) 	UNSIGNED	No 	1 	 
 Style 	varchar(10)	 	No 	default 	 
 adddrop 	enum('y', 'n')	 	No 	n 	 

A.19	ROOM TABLE
This table stores rooms for each faculty.
Field	Type	Attributes	Null	Default	Extra
 roomid 	smallint(5) 	UNSIGNED	No 	 	auto_increment 
 roomno 	varchar(10)	 	No 	 	 
 facultyid 	smallint(5) 	UNSIGNED	Yes 	NULL 	 
 building 	varchar(50)	 	Yes 	NULL 	 
 type 	tinyint(4)	 	No 	1 	 
 capacity 	smallint(5) 	UNSIGNED	Yes 	NULL 	 
 volume 	smallint(5) 	UNSIGNED	Yes 	NULL 	 
 area 	smallint(5) 	UNSIGNED	Yes 	NULL 	 
 phone 	varchar(15)	 	Yes 	NULL 	 
 comment 	varchar(255)	 	Yes 	NULL 	 

A.20	SCHEDULE TABLE
This table stores schedules for each course.
Field	Type	Attributes	Null	Default	Extra
 scheduleid 	mediumint(8) 	UNSIGNED	No 	 	auto_increment 
 courseid 	mediumint(8) 	UNSIGNED	No 	0 	 
 roomid 	smallint(5) 	UNSIGNED	No 	0 	 
 hourid 	tinyint(3) 	UNSIGNED	No 	0 	 
 sharable 	enum('y', 'n')	 	Yes 	n 	 

A.21	SCHOOL TABLE
This table stores schools.
Field	Type	Attributes	Null	Default	Extra
 schoolid 	smallint(6)	 	No 	 	auto_increment 
 name 	varchar(50)	 	No 	 	 
 command 	varchar(255)	 	Yes 	NULL 	 
 phone 	varchar(11)	 	Yes 	NULL 	 
 Fax 	varchar(11)	 	Yes 	NULL 	 
 email 	varchar(60)	 	Yes 	NULL 	 
 web 	varchar(60)	 	Yes 	NULL 	 
 maxcredit 	tinyint(4)	 	No 	29 	 
 boundarycredit 	tinyint(4)	 	No 	21 	 
 boundarygpa 	float	 	No 	1.5 	 
 gpagrade 	float 	UNSIGNED	No 	4 	 
 gradetype 	smallint(5) 	UNSIGNED	No 	100 	 

A.22	SEMESTER TABLE
This table stores semester dates and name for each school.
Field	Type	Attributes	Null	Default	Extra
 semesterid 	smallint(5) 	UNSIGNED	No 	 	auto_increment 
 schoolid 	tinyint(3) 	UNSIGNED	No 	0 	 
 name 	varchar(50)	 	No 	 	 
 begindate 	date	 	No 	0000-00-00 	 
 enddate 	date	 	No 	0000-00-00 	 

A.23	TOOK COURSE TABLE
This table stores course which taken by student.
Field	Type	Attributes	Null	Default	Extra
 courseid 	mediumint(8) 	UNSIGNED	No 	0 	 
 personid 	mediumint(8) 	UNSIGNED	No 	0 	 
 grade 	char(2)	 	No 	 	 
 lettergrade 	char(2)	 	No 	 	 
 status 	varchar(5)	 	No 	 	 
 closed 	enum('y', 'n')	 	No 	n 	 

A.24	WORD TABLE
This table stores words for each language.
Field	Type	Attributes	Null	Default	Extra
 wordid 	smallint(5) 	UNSIGNED	No 	 	auto_increment 
 langid 	tinyint(3) 	UNSIGNED	No 	0 	 
 word 	varchar(100)	 	No 	 	 

A.25	COURSE TABLE
This table stores information about courses which open for each semester and teacher.
Field	Type	Attributes	Null	Default	Extra
 courseid 	mediumint(8) 	UNSIGNED	No 	 	auto_increment 
 templateid 	smallint(5) 	UNSIGNED	No 	0 	 
 departmentid 	smallint(5) 	UNSIGNED	Yes 	NULL 	 
 semesterid 	smallint(5) 	UNSIGNED	No 	0 	 
 personid 	mediumint(8) 	UNSIGNED	No 	0 	 
 assistantid 	mediumint(9)	 	Yes 	NULL 	 
 section 	char(1)	 	No 	A 	 
 required 	enum('y', 'n')	 	No 	n 	 
 capacity 	smallint(6)	 	No 	0 	 
 outdepartment 	smallint(5) 	UNSIGNED	No 	0 	 
 outfaculty 	smallint(5) 	UNSIGNED	No 	0 	 
 web 	varchar(100)	 	Yes 	NULL 	 
 email 	varchar(100)	 	Yes 	NULL 	 
 mainbook 	varchar(255)	 	Yes 	NULL 	 
 referencebook1 	varchar(255)	 	Yes 	NULL 	 
 referencebook2 	varchar(255)	 	Yes 	NULL 	 
 referencebook3 	varchar(255)	 	Yes 	NULL 	 
 project 	varchar(255)	 	Yes 	NULL 	 
 assignment 	varchar(255)	 	Yes 	NULL 	 
 lab 	varchar(255)	 	Yes 	NULL 	 
 grading 	varchar(255)	 	Yes 	NULL 	 
 honercode 	varchar(255)	 	Yes 	NULL 	 
 latework 	varchar(255)	 	Yes 	NULL 	 
 content 	mediumtext	 	Yes 	NULL 	 


B	CONSTANT VALUES
The values used by programs. The database stores the numbers before each phrase. 
Person types in person table;
1.	Other
2.	Academician
3.	Person
4.	Student
5.	Director

User groups in person table;
1.	Student
2.	Assistant
3.	Teacher
4.	Chairman
5.	Student Affair
6.	Administrator
7.	Other

Name of day in hour table;
1.	Monday
2.	Tuesday
3.	Wednesday
4.	Thursday
5.	Friday
6.	Saturday
7.	Sunday

Course types in course template table;
1.	Collage
2.	Undergraduate
3.	Master
4.	PhD
5.	Public

Event types in calendar type;
1.	Academic
2.	Activity
3.	Announcement
4.	Holiday

Exam types in exam types;
1.	Final
2.	Midterm
3.	Assignment
4.	Experiment
5.	Project
6.	Quiz
7.	Dialog

Levels in history education tables;
1.	Primary school
2.	Middle school
3.	High school
4.	Önlisans 
5.	Lisans
6.	Yüksek lisans
7.	Doktora
8.	Uzmanlık
9.	Other

Entry types in history education table;
1.	Normal kayıtla
2.	Sınavla
3.	Yatay Geçiş
4.	Dikey Geçiş

Status in history education table;
1.	Aday öğrenci
2.	Active
3.	Kaydı dondurulmuş
4.	Uzaklaştırılmış
5.	Kendi isteği ile kaydı silinmiş
6.	İlişkisi kesilmiş (Devamsızlık)
7.	İlişkisi kesilmiş (Başarısız)
8.	İlişkisi kesilmiş (Sağlık Sorunu)
9.	İlişkisi kesilmiş (Vefat)
10.	İlişkisi kesilmiş (Yatay geçiş)
11.	İlişkisi kesilmiş (Dikey geçiş)
12.	Mezun

Types in room tables;
1.	Classroom
2.	Laboratory
3.	Cffice
4.	Teacher
5.	Assistant
6.	Bothroom
7.	Other

