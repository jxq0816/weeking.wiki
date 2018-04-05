# 学校表college
中国目前有2879所大学 2^13=4096 

id varchar(13) primary key

name varchar(15) not null

province varchar(10) not null


***

# 学院表school
id varchar(15) primary key

name varchar(15) not null

college_id varchar(13) not null


***

# 学生表student
id varchar(20) primary key 

stud_no varchar(10) not null

shool_id varchar(15) not null

name varchar(15) not null


***

# 课程表course
id varchar(20) primary key

name varchar(15) not null

is_double bit not null

***

# 选课表stud_course
id varchar(20) primary key 

student_id varchar(15) not null 

course_id varchar(20) not null


***

# 课程时间表course_time
id varchar(20) primary key 

course_id varchar(15) primary key 

week_no int not null

start_period int not null

end_period int not null

start_time varchar(5) 

end_time varchar(5) 
  
location varchar(20) not null

