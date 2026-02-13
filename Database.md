# Database `Uni`

## Entities

1. Student
2. Teacher
3. Class

### Student

1. ID: integer, auto increment
2. Name: full name


### Teacher

A nation-wide university with multiple branches typically has around 5k teachers. We want to support 10k teachers. A `smallint unisigned` MariaDB variable type supports 65,535 values. We select this as our ID type.

1. ID: smallint unsigned, auto increment
2. Name: full name


### Class

A class is a course being offered in a particular semester of a year with one teacher and several students. There should be at least 5 students.

1. ID: integer, auto increment
2. Course-Code: Unique course code
3. Course-Name: One-line course name.
4. Semester: Monsoon/Winter/Summer [YYYY]
5. Teacher: The teacher who is teaching this course (Foreign Key)

## Joins

### Join-Student-Class

There is many-to-many relation between `Class` and `Student` entities. A student can be enrolled into many classes, and a class typically has many students.

**Table Structure**:
1. Class ID
2. Student ID
3. Apply composite key (class id, student id)
