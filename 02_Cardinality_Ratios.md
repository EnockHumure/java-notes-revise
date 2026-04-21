# Cardinality Ratios in Hibernate - Complete Guide

## What is Cardinality?

**Cardinality** is a word that means: **"How many objects can be related to each other?"**

Think of it like relationships in real life:
- How many friends can one person have?
- How many books can one author write?
- How many students can one teacher teach?

---

## Types of Cardinality Ratios

There are **4 main types** of relationships:

1. **One-to-One (1:1)**
2. **One-to-Many (1:N)**
3. **Many-to-One (N:1)**
4. **Many-to-Many (N:N)**

---

## 1. One-to-One (1:1) Relationship

### Real-Life Example: Person and Passport

In real life:
- **One person has exactly ONE passport**
- **One passport belongs to exactly ONE person**

```
Person: John ──────→ Passport: ABC123
Person: Sarah ─────→ Passport: XYZ789
Person: Mike ──────→ Passport: PQR456
```

### Why One-to-One?
- Each person gets only one passport
- Each passport is issued to only one person
- It's a **unique, exclusive relationship**

### Database Structure

```
persons table:
┌────┬───────┬──────────────┐
│ id │ name  │ passport_id  │
├────┼───────┼──────────────┤
│ 1  │ John  │ 1            │
│ 2  │ Sarah │ 2            │
│ 3  │ Mike  │ 3            │
└────┴───────┴──────────────┘

passports table:
┌────┬──────────┬─────────────┐
│ id │ number   │ expiry_date │
├────┼──────────┼─────────────┤
│ 1  │ ABC123   │ 2025-01-15  │
│ 2  │ XYZ789   │ 2026-05-20  │
│ 3  │ PQR456   │ 2024-12-10  │
└────┴──────────┴─────────────┘
```

**Notice:** Foreign key (passport_id) is in the persons table

### Java Code

```java
// Person Entity
@Entity
@Table(name = "persons")
public class Person {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;
    
    @Column(nullable = false)
    private String name;
    
    @OneToOne(cascade = CascadeType.ALL)  // One person, one passport
    @JoinColumn(name = "passport_id")     // Foreign key in persons table
    private Passport passport;
    
    // Getters and Setters
    public int getId() { return id; }
    public void setId(int id) { this.id = id; }
    
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    
    public Passport getPassport() { return passport; }
    public void setPassport(Passport passport) { this.passport = passport; }
}

// Passport Entity
@Entity
@Table(name = "passports")
public class Passport {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;
    
    @Column(nullable = false, unique = true)
    private String number;
    
    @Column
    private String expiryDate;
    
    @OneToOne(mappedBy = "passport")  // Reverse mapping
    private Person person;
    
    // Getters and Setters
    public int getId() { return id; }
    public void setId(int id) { this.id = id; }
    
    public String getNumber() { return number; }
    public void setNumber(String number) { this.number = number; }
    
    public String getExpiryDate() { return expiryDate; }
    public void setExpiryDate(String expiryDate) { this.expiryDate = expiryDate; }
    
    public Person getPerson() { return person; }
    public void setPerson(Person person) { this.person = person; }
}

// Usage
public class OneToOneExample {
    public static void main(String[] args) {
        SessionFactory factory = new Configuration()
            .configure("hibernate.cfg.xml")
            .addAnnotatedClass(Person.class)
            .addAnnotatedClass(Passport.class)
            .buildSessionFactory();
        
        try (Session session = factory.openSession()) {
            Transaction tx = session.beginTransaction();
            
            // Create passport
            Passport passport = new Passport();
            passport.setNumber("ABC123");
            passport.setExpiryDate("2025-01-15");
            
            // Create person and link passport
            Person person = new Person();
            person.setName("John");
            person.setPassport(passport);
            
            // Save person (passport is automatically saved due to cascade)
            session.save(person);
            
            tx.commit();
            System.out.println("Person and Passport saved!");
        }
    }
}
```

### Key Points for One-to-One:
- ✅ One object relates to exactly ONE other object
- ✅ Relationship is **exclusive and unique**
- ✅ Foreign key is stored in one table
- ✅ Use `@OneToOne` annotation
- ✅ Use `@JoinColumn` to specify foreign key
- ✅ Use `mappedBy` on the reverse side

---

## 2. One-to-Many (1:N) Relationship

### Real-Life Example: Teacher and Students

In real life:
- **One teacher teaches MANY students**
- **Each student has ONE teacher**

```
Teacher: Mr. Smith ──→ Student: John
                   ──→ Student: Sarah
                   ──→ Student: Mike
                   ──→ Student: Lisa
```

### Why One-to-Many?
- One teacher can teach multiple students
- Each student is taught by only one teacher
- It's a **one-sided relationship** (teacher has many, student has one)

### Database Structure

```
teachers table:
┌────┬──────────┐
│ id │ name     │
├────┼──────────┤
│ 1  │ Mr. Smith│
│ 2  │ Ms. Jones│
└────┴──────────┘

students table:
┌────┬────────┬────────────┐
│ id │ name   │ teacher_id │
├────┼────────┼────────────┤
│ 1  │ John   │ 1          │
│ 2  │ Sarah  │ 1          │
│ 3  │ Mike   │ 1          │
│ 4  │ Lisa   │ 2          │
└────┴────────┴────────────┘
```

**Notice:** Foreign key (teacher_id) is in the students table (the "many" side)

### Java Code

```java
// Teacher Entity (One side)
@Entity
@Table(name = "teachers")
public class Teacher {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;
    
    @Column(nullable = false)
    private String name;
    
    @OneToMany(mappedBy = "teacher", cascade = CascadeType.ALL, fetch = FetchType.LAZY)
    private List<Student> students = new ArrayList<>();
    
    // Getters and Setters
    public int getId() { return id; }
    public void setId(int id) { this.id = id; }
    
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    
    public List<Student> getStudents() { return students; }
    public void setStudents(List<Student> students) { this.students = students; }
    
    // Helper method to add student
    public void addStudent(Student student) {
        students.add(student);
        student.setTeacher(this);
    }
}

// Student Entity (Many side)
@Entity
@Table(name = "students")
public class Student {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;
    
    @Column(nullable = false)
    private String name;
    
    @ManyToOne(fetch = FetchType.LAZY)  // Many students, one teacher
    @JoinColumn(name = "teacher_id")    // Foreign key in students table
    private Teacher teacher;
    
    // Getters and Setters
    public int getId() { return id; }
    public void setId(int id) { this.id = id; }
    
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    
    public Teacher getTeacher() { return teacher; }
    public void setTeacher(Teacher teacher) { this.teacher = teacher; }
}

// Usage
public class OneToManyExample {
    public static void main(String[] args) {
        SessionFactory factory = new Configuration()
            .configure("hibernate.cfg.xml")
            .addAnnotatedClass(Teacher.class)
            .addAnnotatedClass(Student.class)
            .buildSessionFactory();
        
        try (Session session = factory.openSession()) {
            Transaction tx = session.beginTransaction();
            
            // Create teacher
            Teacher teacher = new Teacher();
            teacher.setName("Mr. Smith");
            
            // Create students
            Student student1 = new Student();
            student1.setName("John");
            
            Student student2 = new Student();
            student2.setName("Sarah");
            
            Student student3 = new Student();
            student3.setName("Mike");
            
            // Add students to teacher
            teacher.addStudent(student1);
            teacher.addStudent(student2);
            teacher.addStudent(student3);
            
            // Save teacher (students are automatically saved)
            session.save(teacher);
            
            tx.commit();
            System.out.println("Teacher and Students saved!");
            
            // Retrieve and display
            Teacher retrievedTeacher = session.get(Teacher.class, 1);
            System.out.println("Teacher: " + retrievedTeacher.getName());
            System.out.println("Students:");
            for (Student s : retrievedTeacher.getStudents()) {
                System.out.println("  - " + s.getName());
            }
        }
    }
}
```

### Key Points for One-to-Many:
- ✅ One object relates to MANY other objects
- ✅ Foreign key is in the "many" side table
- ✅ Use `@OneToMany` on the "one" side
- ✅ Use `@ManyToOne` on the "many" side
- ✅ Use `mappedBy` to indicate reverse relationship
- ✅ Use `fetch = FetchType.LAZY` for performance

---

## 3. Many-to-One (N:1) Relationship

### Real-Life Example: Students and Teacher (from student's perspective)

In real life:
- **Many students have ONE teacher**
- **One teacher teaches many students**

```
Student: John ──→ Teacher: Mr. Smith
Student: Sarah ─→ Teacher: Mr. Smith
Student: Mike ──→ Teacher: Mr. Smith
```

### Why Many-to-One?
- Multiple students are taught by the same teacher
- Each student belongs to only one teacher
- It's the **reverse view of One-to-Many**

### Database Structure

```
students table:
┌────┬────────┬────────────┐
│ id │ name   │ teacher_id │
├────┼────────┼────────────┤
│ 1  │ John   │ 1          │
│ 2  │ Sarah  │ 1          │
│ 3  │ Mike   │ 1          │
└────┴────────┴────────────┘

teachers table:
┌────┬──────────┐
│ id │ name     │
├────┼──────────┤
│ 1  │ Mr. Smith│
└────┴──────────┘
```

### Java Code

```java
// Student Entity (Many side)
@Entity
@Table(name = "students")
public class Student {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;
    
    @Column(nullable = false)
    private String name;
    
    @ManyToOne(fetch = FetchType.LAZY)  // Many students, one teacher
    @JoinColumn(name = "teacher_id")
    private Teacher teacher;
    
    // Getters and Setters
    public int getId() { return id; }
    public void setId(int id) { this.id = id; }
    
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    
    public Teacher getTeacher() { return teacher; }
    public void setTeacher(Teacher teacher) { this.teacher = teacher; }
}

// Teacher Entity (One side)
@Entity
@Table(name = "teachers")
public class Teacher {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;
    
    @Column(nullable = false)
    private String name;
    
    // Getters and Setters
    public int getId() { return id; }
    public void setId(int id) { this.id = id; }
    
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
}

// Usage
public class ManyToOneExample {
    public static void main(String[] args) {
        SessionFactory factory = new Configuration()
            .configure("hibernate.cfg.xml")
            .addAnnotatedClass(Student.class)
            .addAnnotatedClass(Teacher.class)
            .buildSessionFactory();
        
        try (Session session = factory.openSession()) {
            Transaction tx = session.beginTransaction();
            
            // Create teacher
            Teacher teacher = new Teacher();
            teacher.setName("Mr. Smith");
            session.save(teacher);
            
            // Create students and assign teacher
            Student student1 = new Student();
            student1.setName("John");
            student1.setTeacher(teacher);
            session.save(student1);
            
            Student student2 = new Student();
            student2.setName("Sarah");
            student2.setTeacher(teacher);
            session.save(student2);
            
            tx.commit();
            System.out.println("Students and Teacher saved!");
            
            // Retrieve student and get teacher
            Student retrievedStudent = session.get(Student.class, 1);
            System.out.println("Student: " + retrievedStudent.getName());
            System.out.println("Teacher: " + retrievedStudent.getTeacher().getName());
        }
    }
}
```

### Key Points for Many-to-One:
- ✅ Many objects relate to ONE object
- ✅ Foreign key is in the "many" side table
- ✅ Use `@ManyToOne` annotation
- ✅ Use `@JoinColumn` to specify foreign key
- ✅ Reverse of One-to-Many relationship

---

## 4. Many-to-Many (N:N) Relationship

### Real-Life Example: Students and Courses

In real life:
- **Many students enroll in MANY courses**
- **Many courses have MANY students**

```
Student: John ──→ Math
              ──→ Science
              ──→ English

Student: Sarah ──→ Math
               ──→ English

Course: Math ──→ John
            ──→ Sarah

Course: Science ──→ John

Course: English ──→ John
                ──→ Sarah
```

### Why Many-to-Many?
- One student can take multiple courses
- One course can have multiple students
- It's a **complex relationship** that needs a **junction table**

### Database Structure

```
students table:
┌────┬────────┐
│ id │ name   │
├────┼────────┤
│ 1  │ John   │
│ 2  │ Sarah  │
└────┴────────┘

courses table:
┌────┬──────────┐
│ id │ name     │
├────┼──────────┤
│ 1  │ Math     │
│ 2  │ Science  │
│ 3  │ English  │
└────┴──────────┘

student_course table (JUNCTION TABLE):
┌────────────┬───────────┐
│ student_id │ course_id │
├────────────┼───────────┤
│ 1          │ 1         │
│ 1          │ 2         │
│ 1          │ 3         │
│ 2          │ 1         │
│ 2          │ 3         │
└────────────┴───────────┘
```

**Important:** A **junction table** (also called join table) is created to connect students and courses!

### Java Code

```java
// Student Entity
@Entity
@Table(name = "students")
public class Student {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;
    
    @Column(nullable = false)
    private String name;
    
    @ManyToMany(cascade = CascadeType.ALL, fetch = FetchType.LAZY)
    @JoinTable(
        name = "student_course",                    // Junction table name
        joinColumns = @JoinColumn(name = "student_id"),
        inverseJoinColumns = @JoinColumn(name = "course_id")
    )
    private List<Course> courses = new ArrayList<>();
    
    // Getters and Setters
    public int getId() { return id; }
    public void setId(int id) { this.id = id; }
    
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    
    public List<Course> getCourses() { return courses; }
    public void setCourses(List<Course> courses) { this.courses = courses; }
    
    // Helper method to enroll in course
    public void enrollCourse(Course course) {
        courses.add(course);
        course.getStudents().add(this);
    }
}

// Course Entity
@Entity
@Table(name = "courses")
public class Course {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;
    
    @Column(nullable = false)
    private String name;
    
    @ManyToMany(mappedBy = "courses")  // Reverse mapping
    private List<Student> students = new ArrayList<>();
    
    // Getters and Setters
    public int getId() { return id; }
    public void setId(int id) { this.id = id; }
    
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    
    public List<Student> getStudents() { return students; }
    public void setStudents(List<Student> students) { this.students = students; }
}

// Usage
public class ManyToManyExample {
    public static void main(String[] args) {
        SessionFactory factory = new Configuration()
            .configure("hibernate.cfg.xml")
            .addAnnotatedClass(Student.class)
            .addAnnotatedClass(Course.class)
            .buildSessionFactory();
        
        try (Session session = factory.openSession()) {
            Transaction tx = session.beginTransaction();
            
            // Create courses
            Course math = new Course();
            math.setName("Math");
            
            Course science = new Course();
            science.setName("Science");
            
            Course english = new Course();
            english.setName("English");
            
            // Create students
            Student student1 = new Student();
            student1.setName("John");
            
            Student student2 = new Student();
            student2.setName("Sarah");
            
            // Enroll students in courses
            student1.enrollCourse(math);
            student1.enrollCourse(science);
            student1.enrollCourse(english);
            
            student2.enrollCourse(math);
            student2.enrollCourse(english);
            
            // Save students (courses are automatically saved)
            session.save(student1);
            session.save(student2);
            
            tx.commit();
            System.out.println("Students and Courses saved!");
            
            // Retrieve and display
            Student retrievedStudent = session.get(Student.class, 1);
            System.out.println("Student: " + retrievedStudent.getName());
            System.out.println("Enrolled Courses:");
            for (Course c : retrievedStudent.getCourses()) {
                System.out.println("  - " + c.getName());
            }
        }
    }
}
```

### Key Points for Many-to-Many:
- ✅ Many objects relate to MANY other objects
- ✅ Requires a **junction table** to connect them
- ✅ Use `@ManyToMany` annotation
- ✅ Use `@JoinTable` to define junction table
- ✅ Use `mappedBy` on the reverse side
- ✅ Junction table has foreign keys to both tables

---

## Comparison Table

| Aspect | 1:1 | 1:N | N:1 | N:N |
|--------|-----|-----|-----|-----|
| **Example** | Person-Passport | Teacher-Students | Students-Teacher | Students-Courses |
| **Foreign Key Location** | In one table | In "many" table | In "many" table | Junction table |
| **Annotation (Side 1)** | @OneToOne | @OneToMany | - | @ManyToMany |
| **Annotation (Side 2)** | @OneToOne | @ManyToOne | @ManyToOne | @ManyToMany |
| **Junction Table** | No | No | No | Yes |
| **Unique Relationship** | Yes | No | No | No |
| **Real-Life** | Exclusive | Parent-Child | Child-Parent | Flexible |

---

## Quick Decision Guide

**Use One-to-One when:**
- Each object has exactly ONE related object
- Example: Person-Passport, User-Profile, Employee-Desk

**Use One-to-Many when:**
- One object has MANY related objects
- Example: Teacher-Students, Author-Books, Company-Employees

**Use Many-to-One when:**
- Many objects belong to ONE object
- Example: Students-Teacher, Comments-Post, Orders-Customer

**Use Many-to-Many when:**
- Many objects relate to MANY objects
- Example: Students-Courses, Authors-Books, Actors-Movies

---

## Cascade Types (What happens to related objects)

### What is Cascade?

**Cascade** means: **"When you do something to one object, automatically do it to related objects too"**

### Cascade Types:

```java
CascadeType.PERSIST    // When you save, save related objects too
CascadeType.MERGE      // When you update, update related objects too
CascadeType.REMOVE     // When you delete, delete related objects too
CascadeType.REFRESH    // When you refresh, refresh related objects too
CascadeType.DETACH     // When you detach, detach related objects too
CascadeType.ALL        // Do all of the above
```

### Example:

```java
@OneToMany(mappedBy = "teacher", cascade = CascadeType.ALL)
private List<Student> students;

// When you save teacher, students are automatically saved
// When you delete teacher, students are automatically deleted
```

---

## Fetch Types (When to load related objects)

### What is Fetch?

**Fetch** means: **"When should related objects be loaded?"**

### Fetch Types:

```java
FetchType.LAZY         // Load only when accessed (default for collections)
FetchType.EAGER        // Load immediately (default for single objects)
```

### Example:

```java
// LAZY - Students are NOT loaded until accessed
@OneToMany(mappedBy = "teacher", fetch = FetchType.LAZY)
private List<Student> students;

Teacher teacher = session.get(Teacher.class, 1);
// At this point, students are not loaded

List<Student> studentList = teacher.getStudents();  // NOW students are loaded

// EAGER - Students are loaded immediately
@OneToMany(mappedBy = "teacher", fetch = FetchType.EAGER)
private List<Student> students;

Teacher teacher = session.get(Teacher.class, 1);
// Students are already loaded
```

---

## Summary

**Cardinality** defines how many objects can be related:

| Type | Meaning | Example |
|------|---------|---------|
| **1:1** | One-to-One | Person has one Passport |
| **1:N** | One-to-Many | Teacher has many Students |
| **N:1** | Many-to-One | Many Students have one Teacher |
| **N:N** | Many-to-Many | Many Students take many Courses |

Each cardinality has:
- ✅ Different database structure
- ✅ Different Hibernate annotations
- ✅ Different foreign key placement
- ✅ Different junction table requirements

