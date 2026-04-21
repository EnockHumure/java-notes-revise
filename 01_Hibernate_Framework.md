# Hibernate Framework - Complete Guide

## 1. What is a Framework?

A **framework** is a set of **pre-structured libraries and reusable components** that help speed up software development.

### Real-Life Analogy:
Think of building a house:
- **Without framework:** You buy individual bricks, cement, wood, nails, tools separately (takes time, confusing)
- **With framework:** You get a complete kit with everything organized and ready to use (saves time, organized)

**Benefits:**
- ✅ Reusable components
- ✅ Faster development
- ✅ Standardized approach
- ✅ Less code to write
- ✅ Better organization

---

## 2. What is Hibernate?

**Hibernate** is a **Java library** that provides a mechanism for **data persistence** from a Java application to a database.

### What is Data Persistence?

**Data persistence** means: **Saving data permanently** so it doesn't get lost when the application closes.

### Real-Life Example:

```
Without Hibernate:
┌─────────────────────────────────────┐
│ Java Application                    │
│ Student student = new Student();    │
│ student.setName("John");            │
│ // Data is lost when app closes!    │
└─────────────────────────────────────┘

With Hibernate:
┌─────────────────────────────────────┐
│ Java Application                    │
│ Student student = new Student();    │
│ student.setName("John");            │
│ hibernateSession.save(student);     │
│ // Data is saved to database!       │
└─────────────────────────────────────┘
         ↓ (Hibernate saves)
┌─────────────────────────────────────┐
│ Database                            │
│ students table:                     │
│ id | name                           │
│ 1  | John                           │
└─────────────────────────────────────┘
```

---

## 3. What is JDBC?

**JDBC** = **Java Database Connectivity**

JDBC is a **low-level API** (Application Programming Interface) that allows Java programs to connect to and interact with databases.

### What JDBC Does:

JDBC provides the **basic tools** to:
1. Connect to a database
2. Send SQL queries
3. Get results back
4. Close the connection

### JDBC Example (Manual SQL):

```java
// JDBC - You write SQL manually
try {
    // 1. Load driver
    Class.forName("com.mysql.jdbc.Driver");
    
    // 2. Create connection
    Connection conn = DriverManager.getConnection(
        "jdbc:mysql://localhost:3306/mydb", 
        "root", 
        "password"
    );
    
    // 3. Create statement
    String sql = "INSERT INTO students (name, email, age) VALUES (?, ?, ?)";
    PreparedStatement ps = conn.prepareStatement(sql);
    ps.setString(1, "John");
    ps.setString(2, "john@email.com");
    ps.setInt(3, 20);
    
    // 4. Execute query
    ps.executeUpdate();
    
    // 5. Close connection
    ps.close();
    conn.close();
} catch (Exception e) {
    System.err.println("Error: " + e.getMessage());
}
```

### Problems with JDBC:
- ❌ Lots of boilerplate code
- ❌ You have to write SQL manually
- ❌ Error-prone
- ❌ Repetitive code
- ❌ Hard to maintain

---

## 4. What is ORM?

**ORM** = **Object Relational Mapping**

ORM is a **technique** that **automatically maps Java objects to database tables**.

### What ORM Does:

ORM **bridges the gap** between:
- **Java World** (Objects, classes, properties)
- **Database World** (Tables, columns, rows)

```
Java World (Objects)          Database World (Tables)
─────────────────────────────────────────────────────
Student class        ←→       students table
- name               ←→       name column
- email              ←→       email column
- age                ←→       age column

Student object       ←→       One row in table
john (object)        ←→       John's record
```

### How ORM Works:

```
Step 1: You create a Java object
┌─────────────────────────────┐
│ Student student = new...    │
│ student.setName("John");    │
│ student.setEmail("john@..") │
└─────────────────────────────┘
         ↓
Step 2: ORM automatically converts to SQL
┌─────────────────────────────┐
│ INSERT INTO students        │
│ (name, email)               │
│ VALUES ('John', 'john@...')│
└─────────────────────────────┘
         ↓
Step 3: SQL is executed in database
┌─────────────────────────────┐
│ Database saves the data     │
└─────────────────────────────┘
```

### ORM Example (Hibernate):

```java
// ORM - Hibernate handles SQL automatically
Student student = new Student();
student.setName("John");
student.setEmail("john@email.com");
student.setAge(20);

hibernateSession.save(student);  // That's it! Hibernate does the rest
```

### Benefits of ORM:
- ✅ No manual SQL writing
- ✅ Clean, simple code
- ✅ Less error-prone
- ✅ Database independent
- ✅ Easy to maintain

---

## 5. Relationship: JDBC → Hibernate → ORM

```
JDBC (Low-level)
  ↑
  │ (Hibernate uses JDBC internally)
  │
Hibernate (High-level)
  ↑
  │ (Hibernate implements)
  │
ORM (Concept/Technique)
```

### Simple Explanation:

- **JDBC** = The basic tool for database connection
- **ORM** = The concept of mapping objects to tables
- **Hibernate** = A tool that uses JDBC and implements ORM

### Real-Life Analogy:

```
JDBC = Driving a car manually (you control everything)
ORM = The concept of automatic transmission
Hibernate = An automatic car (uses automatic transmission)
```

---

## 6. Hibernate and JPA

### What is JPA?

**JPA** = **Java Persistence API**

JPA is a **standard specification** for ORM in Java.

### Relationship:

```
JPA (Standard/Specification)
         ↑
         │ (Hibernate implements)
         │
Hibernate (Implementation)
```

### Real-Life Analogy:

- **JPA** = Recipe (standard way to make a dish)
- **Hibernate** = Chef (follows the recipe)

### Benefits:

- ✅ Hibernate follows JPA standards
- ✅ Your code is portable (can switch to other JPA implementations)
- ✅ Standard annotations (@Entity, @Column, etc.)

---

## 7. Configuration Techniques

There are **2 main ways** to configure Hibernate:

### Technique 1: Reverse Engineering (Database First)

**When:** Database already exists

**Process:**
1. Create database tables first
2. Run Hibernate reverse engineering tool
3. Hibernate automatically generates POJO classes

```
Database Tables (Created First)
         ↓
Hibernate Reverse Engineering Tool
         ↓
POJO Classes (Generated Automatically)
```

**Example:**

```sql
-- Database (Created First)
CREATE TABLE students (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100),
    email VARCHAR(100)
);
```

```java
// Hibernate generates this automatically
@Entity
@Table(name = "students")
public class Student {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;
    
    @Column
    private String name;
    
    @Column
    private String email;
}
```

**When to use:**
- ✅ When database already exists
- ✅ When working with legacy systems
- ✅ When database design is fixed

---

### Technique 2: Annotation Mapping (Code First)

**When:** Starting new project

**Process:**
1. Create POJO classes with annotations
2. Configure Hibernate to auto-create tables
3. Run application
4. Hibernate automatically creates database tables

```
POJO Classes with Annotations (Created First)
         ↓
Hibernate Configuration (hbm2ddl.auto = CREATE/UPDATE)
         ↓
Database Tables (Generated Automatically)
```

**Example:**

```java
// Java Code (Created First)
@Entity
@Table(name = "students")
public class Student {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;
    
    @Column(nullable = false)
    private String name;
    
    @Column(unique = true)
    private String email;
}

// When you run the app, Hibernate creates:
// CREATE TABLE students (
//     id INT PRIMARY KEY AUTO_INCREMENT,
//     name VARCHAR(100) NOT NULL,
//     email VARCHAR(100) UNIQUE
// );
```

**When to use:**
- ✅ When starting new project
- ✅ When you want to control database design from Java
- ✅ When using modern development practices

---

## 8. Configuration Steps

### Step 1: Create Hibernate Configuration File

Create `hibernate.cfg.xml` in the `src` folder:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE hibernate-configuration PUBLIC
    "-//Hibernate/Hibernate Configuration DTD 3.0//EN"
    "http://hibernate.sourceforge.net/hibernate-configuration-3.0.dtd">

<hibernate-configuration>
    <session-factory>
        <!-- JDBC Properties - Database Connection Settings -->
        <property name="hibernate.dialect">org.hibernate.dialect.MySQLDialect</property>
        <property name="hibernate.connection.driver_class">com.mysql.jdbc.Driver</property>
        <property name="hibernate.connection.url">jdbc:mysql://localhost:3306/myschool</property>
        <property name="hibernate.connection.username">root</property>
        <property name="hibernate.connection.password">password</property>
        
        <!-- Configuration Properties - Hibernate Behavior -->
        <property name="hibernate.show_sql">true</property>
        <property name="hibernate.format_sql">true</property>
        
        <!-- Miscellaneous Properties - Auto-create tables -->
        <property name="hibernate.hbm2ddl.auto">update</property>
        
        <!-- Mapping - Tell Hibernate about entity classes -->
        <mapping class="com.school.Student"/>
        <mapping class="com.school.Teacher"/>
    </session-factory>
</hibernate-configuration>
```

### JDBC Properties Explained:

| Property | What It Does | Example |
|----------|-------------|---------|
| **hibernate.dialect** | Tells Hibernate which database you're using | MySQLDialect, OracleDialect |
| **driver_class** | Database driver (translator for database) | com.mysql.jdbc.Driver |
| **url** | Where is the database located | jdbc:mysql://localhost:3306/mydb |
| **username** | Database user | root |
| **password** | Database password | password123 |

### Configuration Properties Explained:

| Property | What It Does | Value |
|----------|-------------|-------|
| **show_sql** | Print SQL queries to console | true/false |
| **format_sql** | Format SQL nicely for readability | true/false |
| **hbm2ddl.auto** | Auto-create/update database tables | CREATE, UPDATE, CREATE-DROP, VALIDATE |

### hbm2ddl.auto Options:

```
CREATE       → Drop existing tables and create new ones
UPDATE       → Create tables if they don't exist, update if they do
CREATE-DROP  → Create tables on startup, drop on shutdown
VALIDATE     → Validate existing tables (don't create/modify)
```

---

### Step 2: Create POJO Class with Annotations

Create `Student.java` in the `model` package:

```java
package com.school.model;

import javax.persistence.*;

@Entity                          // This is a database entity
@Table(name = "students")        // Maps to students table
public class Student {
    
    @Id                          // Primary key (unique identifier)
    @GeneratedValue(strategy = GenerationType.IDENTITY)  // Auto-increment ID
    private int id;
    
    @Column(name = "student_name", nullable = false)  // Column name, cannot be empty
    private String name;
    
    @Column(name = "student_email", unique = true)    // Email must be unique
    private String email;
    
    @Column(name = "student_age")
    private int age;
    
    // Getters and Setters
    public int getId() { return id; }
    public void setId(int id) { this.id = id; }
    
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
    
    public int getAge() { return age; }
    public void setAge(int age) { this.age = age; }
}
```

### Annotations Explained:

| Annotation | What It Does |
|-----------|-------------|
| **@Entity** | Tells Hibernate this class is a database table |
| **@Table(name="...")** | Specifies the table name in database |
| **@Id** | Marks this field as primary key (unique identifier) |
| **@GeneratedValue** | Auto-generate ID (auto-increment) |
| **@Column** | Maps field to database column |
| **nullable=false** | Column cannot be empty |
| **unique=true** | Column value must be unique |

---

### Step 3: Create HibernateUtil Helper Class

Create `HibernateUtil.java` in the `util` package:

```java
package com.school.util;

import org.hibernate.SessionFactory;
import org.hibernate.cfg.Configuration;
import com.school.model.Student;
import com.school.model.Teacher;

public class HibernateUtil {
    private static SessionFactory sessionFactory;
    
    static {
        try {
            // Create SessionFactory from hibernate.cfg.xml
            sessionFactory = new Configuration()
                .configure("hibernate.cfg.xml")
                .addAnnotatedClass(Student.class)
                .addAnnotatedClass(Teacher.class)
                .buildSessionFactory();
        } catch (Exception e) {
            System.err.println("Error creating SessionFactory: " + e.getMessage());
            e.printStackTrace();
        }
    }
    
    // Get SessionFactory (created once, reused)
    public static SessionFactory getSessionFactory() {
        return sessionFactory;
    }
    
    // Shutdown SessionFactory (call when app closes)
    public static void shutdown() {
        if (sessionFactory != null) {
            sessionFactory.close();
        }
    }
}
```

---

## 9. Core Components

### SessionFactory

**What it is:** A factory that creates Session objects

**Characteristics:**
- ✅ Created once when application starts
- ✅ Thread-safe (can be used by multiple threads)
- ✅ Expensive to create (takes time and resources)
- ✅ Manages connection pool (like a waiting room for database connections)

### Real-Life Analogy:
SessionFactory = A factory that produces workers

```java
// Create once at startup
SessionFactory factory = new Configuration()
    .configure("hibernate.cfg.xml")
    .buildSessionFactory();
```

---

### Session

**What it is:** A connection to the database that manages objects

**Characteristics:**
- ✅ Created per request (each request gets its own Session)
- ✅ NOT thread-safe (one worker per job)
- ✅ Performs CRUD operations (Create, Read, Update, Delete)
- ✅ Should be closed after work is done

### Real-Life Analogy:
Session = A worker who does the actual job

```java
// Create for each request
Session session = factory.openSession();

// Do work
session.save(student);

// Close when done
session.close();
```

---

### Transaction

**What it is:** A group of operations that either all succeed or all fail

**Characteristics:**
- ✅ Ensures data consistency
- ✅ Supports rollback (undo) on failure
- ✅ Supports commit (save) on success

### Real-Life Analogy:
Transaction = A safety net in a circus

```
Transaction:
BEGIN
  ├─ Operation 1 (Save student)
  ├─ Operation 2 (Update teacher)
  └─ Operation 3 (Delete course)
COMMIT (All succeed) or ROLLBACK (All fail)

If Operation 1 succeeds but Operation 2 fails:
→ ROLLBACK (Undo Operation 1)
→ Database is back to original state
```

```java
Transaction tx = session.beginTransaction();
try {
    session.save(student);
    tx.commit();  // Save changes
} catch (Exception e) {
    tx.rollback();  // Undo changes if error
}
```

---

## 10. How to Use Hibernate (CRUD Operations)

### General Pattern:

```java
try {
    // 1. Create session
    Session session = HibernateUtil.getSessionFactory().openSession();
    
    // 2. Create transaction (for CREATE, UPDATE, DELETE)
    Transaction tx = session.beginTransaction();
    
    // 3. Perform database operations
    // ... (see examples below)
    
    // 4. Commit transaction
    tx.commit();
    
    // 5. Close session
    session.close();
} catch (Exception e) {
    System.err.println("Error: " + e.getMessage());
}
```

---

### CREATE - Insert new data

```java
try {
    Session session = HibernateUtil.getSessionFactory().openSession();
    Transaction tx = session.beginTransaction();
    
    // Create new student object
    Student student = new Student();
    student.setName("John");
    student.setEmail("john@school.com");
    student.setAge(20);
    
    // Save to database
    session.save(student);
    
    tx.commit();
    session.close();
    System.out.println("Student created successfully!");
} catch (Exception e) {
    System.err.println("Error creating student: " + e.getMessage());
}
```

**What happens:**
1. Hibernate creates a Student object in memory
2. Hibernate converts it to SQL: `INSERT INTO students (name, email, age) VALUES ('John', 'john@school.com', 20)`
3. Hibernate executes the SQL in database
4. Data is saved permanently

---

### READ - Retrieve data

```java
try {
    Session session = HibernateUtil.getSessionFactory().openSession();
    
    // Get by ID
    Student student = session.get(Student.class, 1);
    System.out.println("Name: " + student.getName());
    System.out.println("Email: " + student.getEmail());
    
    // Get all students using HQL
    Query query = session.createQuery("SELECT s FROM Student s");
    List<Student> students = query.list();
    
    for (Student s : students) {
        System.out.println(s.getName());
    }
    
    session.close();
} catch (Exception e) {
    System.err.println("Error reading student: " + e.getMessage());
}
```

**What happens:**
1. Hibernate converts `session.get()` to SQL: `SELECT * FROM students WHERE id = 1`
2. Hibernate executes the SQL in database
3. Hibernate converts the result back to Student object
4. You get the Student object in Java

---

### UPDATE - Modify existing data

```java
try {
    Session session = HibernateUtil.getSessionFactory().openSession();
    Transaction tx = session.beginTransaction();
    
    // Get student
    Student student = session.get(Student.class, 1);
    
    // Modify
    student.setEmail("newemail@school.com");
    
    // Update (Hibernate automatically detects changes)
    session.update(student);
    
    tx.commit();
    session.close();
    System.out.println("Student updated successfully!");
} catch (Exception e) {
    System.err.println("Error updating student: " + e.getMessage());
}
```

**What happens:**
1. Hibernate gets the Student object from database
2. You modify the object in Java
3. Hibernate detects the change
4. Hibernate converts it to SQL: `UPDATE students SET email = 'newemail@school.com' WHERE id = 1`
5. Hibernate executes the SQL in database

---

### DELETE - Remove data

```java
try {
    Session session = HibernateUtil.getSessionFactory().openSession();
    Transaction tx = session.beginTransaction();
    
    // Get student
    Student student = session.get(Student.class, 1);
    
    // Delete
    session.delete(student);
    
    tx.commit();
    session.close();
    System.out.println("Student deleted successfully!");
} catch (Exception e) {
    System.err.println("Error deleting student: " + e.getMessage());
}
```

**What happens:**
1. Hibernate gets the Student object from database
2. Hibernate converts it to SQL: `DELETE FROM students WHERE id = 1`
3. Hibernate executes the SQL in database
4. Data is removed permanently

---

## 11. Session and Transaction Management

### Session Lifecycle

Think of a student's journey through school:

```
┌──────────────┐
│  Transient   │  (New student, not enrolled yet)
│  (New)       │
└──────┬───────┘
       │ Enroll (session.save)
       ↓
┌──────────────┐
│ Persistent   │  (Enrolled, in school)
│ (In Session) │
└──────┬───────┘
       │ Leave school (session.close)
       ↓
┌──────────────┐
│  Detached    │  (Left school, but records exist)
│ (Not in      │
│  Session)    │
└──────┬───────┘
       │ Re-enroll (session.merge)
       ↓
┌──────────────┐
│ Persistent   │  (Back in school)
│ (In Session) │
└──────────────┘
```

---

### Best Practice: Try-Catch-Finally

```java
Session session = null;
try {
    session = HibernateUtil.getSessionFactory().openSession();
    Transaction tx = session.beginTransaction();
    
    // Perform operations
    Student student = new Student();
    student.setName("John");
    session.save(student);
    
    tx.commit();
    System.out.println("Success!");
} catch (Exception e) {
    if (session != null && session.getTransaction().isActive()) {
        session.getTransaction().rollback();
    }
    System.err.println("Error: " + e.getMessage());
} finally {
    if (session != null && session.isOpen()) {
        session.close();
    }
}
```

---

## 12. HQL - Hibernate Query Language

**HQL** is an **object-oriented query language** (not SQL).

### Why HQL?

- ✅ Query objects, not tables
- ✅ Database independent
- ✅ Cleaner syntax

### HQL Examples:

```java
Session session = HibernateUtil.getSessionFactory().openSession();

// Get all students
Query query = session.createQuery("FROM Student");
List<Student> allStudents = query.list();

// Get students with age > 20
Query query = session.createQuery("FROM Student WHERE age > :age");
query.setParameter("age", 20);
List<Student> students = query.list();

// Get one student by name
Query query = session.createQuery("FROM Student WHERE name = :name");
query.setParameter("name", "John");
Student student = (Student) query.uniqueResult();

session.close();
```

---

## 13. Complete Example: School Management System

```java
// Student.java
package com.school.model;

import javax.persistence.*;

@Entity
@Table(name = "students")
public class Student {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;
    
    @Column(nullable = false)
    private String name;
    
    @Column(unique = true)
    private String email;
    
    @Column
    private int age;
    
    // Getters and Setters
    public int getId() { return id; }
    public void setId(int id) { this.id = id; }
    
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
    
    public int getAge() { return age; }
    public void setAge(int age) { this.age = age; }
}

// StudentDAO.java
package com.school.dao;

import com.school.model.Student;
import com.school.util.HibernateUtil;
import org.hibernate.Session;
import org.hibernate.Transaction;
import org.hibernate.query.Query;
import java.util.List;

public class StudentDAO {
    
    public void addStudent(Student student) {
        Session session = null;
        try {
            session = HibernateUtil.getSessionFactory().openSession();
            Transaction tx = session.beginTransaction();
            session.save(student);
            tx.commit();
            System.out.println("Student added!");
        } catch (Exception e) {
            System.err.println("Error: " + e.getMessage());
        } finally {
            if (session != null) session.close();
        }
    }
    
    public Student getStudent(int id) {
        Session session = null;
        try {
            session = HibernateUtil.getSessionFactory().openSession();
            return session.get(Student.class, id);
        } catch (Exception e) {
            System.err.println("Error: " + e.getMessage());
            return null;
        } finally {
            if (session != null) session.close();
        }
    }
    
    public List<Student> getAllStudents() {
        Session session = null;
        try {
            session = HibernateUtil.getSessionFactory().openSession();
            Query query = session.createQuery("FROM Student");
            return query.list();
        } catch (Exception e) {
            System.err.println("Error: " + e.getMessage());
            return null;
        } finally {
            if (session != null) session.close();
        }
    }
    
    public void updateStudent(Student student) {
        Session session = null;
        try {
            session = HibernateUtil.getSessionFactory().openSession();
            Transaction tx = session.beginTransaction();
            session.update(student);
            tx.commit();
            System.out.println("Student updated!");
        } catch (Exception e) {
            System.err.println("Error: " + e.getMessage());
        } finally {
            if (session != null) session.close();
        }
    }
    
    public void deleteStudent(int id) {
        Session session = null;
        try {
            session = HibernateUtil.getSessionFactory().openSession();
            Transaction tx = session.beginTransaction();
            Student student = session.get(Student.class, id);
            if (student != null) {
                session.delete(student);
                System.out.println("Student deleted!");
            }
            tx.commit();
        } catch (Exception e) {
            System.err.println("Error: " + e.getMessage());
        } finally {
            if (session != null) session.close();
        }
    }
}

// Main.java
package com.school;

import com.school.model.Student;
import com.school.dao.StudentDAO;
import com.school.util.HibernateUtil;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        StudentDAO dao = new StudentDAO();
        
        // CREATE
        Student student1 = new Student();
        student1.setName("John");
        student1.setEmail("john@school.com");
        student1.setAge(20);
        dao.addStudent(student1);
        
        // READ
        List<Student> students = dao.getAllStudents();
        System.out.println("Total students: " + students.size());
        
        // UPDATE
        Student student = dao.getStudent(1);
        student.setEmail("john.new@school.com");
        dao.updateStudent(student);
        
        // DELETE
        dao.deleteStudent(1);
        
        HibernateUtil.shutdown();
    }
}
```

---

## 14. Summary

| Concept | What It Is | What It Does |
|---------|-----------|-------------|
| **Framework** | Pre-structured libraries | Speeds up development |
| **JDBC** | Low-level database API | Connects Java to database |
| **ORM** | Mapping technique | Maps objects to tables |
| **Hibernate** | ORM implementation | Automates database operations |
| **JPA** | Standard specification | Defines ORM standards |
| **SessionFactory** | Factory object | Creates Session objects |
| **Session** | Database connection | Manages objects and operations |
| **Transaction** | Group of operations | Ensures data consistency |
| **HQL** | Query language | Queries objects (not tables) |

---

## 15. Key Takeaways

1. ✅ **Framework** = Pre-structured libraries to speed up development
2. ✅ **JDBC** = Low-level API that connects Java to database
3. ✅ **ORM** = Technique that maps Java objects to database tables
4. ✅ **Hibernate** = Tool that implements ORM using JDBC
5. ✅ **JPA** = Standard that Hibernate implements
6. ✅ **SessionFactory** = Created once, produces Sessions
7. ✅ **Session** = Created per request, does the actual work
8. ✅ **Transaction** = Ensures all operations succeed or all fail
9. ✅ **CRUD** = Create, Read, Update, Delete operations
10. ✅ **HQL** = Object-oriented query language

