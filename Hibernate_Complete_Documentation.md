# Hibernate Framework - Complete Documentation

## 1. What is Hibernate?

Hibernate is a Java ORM (Object-Relational Mapping) framework that simplifies database operations by mapping Java objects to database tables. It abstracts JDBC complexity and provides a high-level API for database interactions.

**Key Benefits:**
- Reduces boilerplate JDBC code
- Database independence (switch databases easily)
- Automatic SQL generation
- Built on top of JDBC API
- Implements JPA (Java Persistence API) standards

---

## 2. ORM (Object-Relational Mapping)

ORM bridges the gap between object-oriented Java and relational databases:
- Java objects ↔ Database tables
- Object properties ↔ Table columns
- Object relationships ↔ Foreign keys

---

## 3. Hibernate Architecture

```
┌─────────────────────────────────────────┐
│      Java Application                   │
├─────────────────────────────────────────┤
│      Hibernate Framework                │
│  ┌──────────────────────────────────┐   │
│  │ SessionFactory (Thread-safe)     │   │
│  │ Session (Thread-local)           │   │
│  │ Transaction Management           │   │
│  │ Query Language (HQL/Criteria)    │   │
│  └──────────────────────────────────┘   │
├─────────────────────────────────────────┤
│      JDBC API                           │
├─────────────────────────────────────────┤
│      Database Driver                    │
├─────────────────────────────────────────┤
│      Database (MySQL, Oracle, etc.)     │
└─────────────────────────────────────────┘
```

---

## 4. Core Components

### 4.1 SessionFactory
- Thread-safe, immutable object
- Created once per application
- Holds database connection pool
- Expensive to create (create once, reuse)

### 4.2 Session
- Thread-local, not thread-safe
- Represents single database connection
- Used for CRUD operations
- Should be closed after use

### 4.3 Transaction
- Manages database transactions
- Ensures data consistency
- Supports rollback on failure

### 4.4 Query
- HQL (Hibernate Query Language) - object-oriented
- Native SQL queries
- Criteria API - programmatic queries

---

## 5. Configuration

### 5.1 hibernate.cfg.xml (XML Configuration)
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE hibernate-configuration PUBLIC
    "-//Hibernate/Hibernate Configuration DTD 3.0//EN"
    "http://hibernate.sourceforge.net/hibernate-configuration-3.0.dtd">

<hibernate-configuration>
    <session-factory>
        <!-- Database Connection Settings -->
        <property name="hibernate.dialect">org.hibernate.dialect.MySQLDialect</property>
        <property name="hibernate.connection.driver_class">com.mysql.jdbc.Driver</property>
        <property name="hibernate.connection.url">jdbc:mysql://localhost:3306/mydb</property>
        <property name="hibernate.connection.username">root</property>
        <property name="hibernate.connection.password">password</property>

        <!-- Connection Pool -->
        <property name="hibernate.c3p0.min_size">5</property>
        <property name="hibernate.c3p0.max_size">20</property>

        <!-- Hibernate Behavior -->
        <property name="hibernate.show_sql">true</property>
        <property name="hibernate.format_sql">true</property>
        <property name="hibernate.hbm2ddl.auto">update</property>

        <!-- Mapping Files -->
        <mapping class="com.example.User"/>
        <mapping class="com.example.Post"/>
    </session-factory>
</hibernate-configuration>
```

### 5.2 Annotation-Based Configuration (Modern Approach)
```java
@Entity
@Table(name = "users")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "username", nullable = false, unique = true)
    private String username;

    @Column(name = "email")
    private String email;
}
```

---

## 6. Entity Mapping

### 6.1 Basic Annotations
```java
@Entity                          // Marks class as entity
@Table(name = "users")          // Maps to database table
public class User {
    @Id                         // Primary key
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "username", nullable = false, unique = true, length = 50)
    private String username;

    @Column(name = "email")
    private String email;

    @Transient                  // Not persisted
    private String tempField;

    @Temporal(TemporalType.TIMESTAMP)
    private Date createdAt;
}
```

### 6.2 Primary Key Generation Strategies
```java
@GeneratedValue(strategy = GenerationType.IDENTITY)      // Auto-increment
@GeneratedValue(strategy = GenerationType.SEQUENCE)      // Database sequence
@GeneratedValue(strategy = GenerationType.TABLE)         // Separate table
@GeneratedValue(strategy = GenerationType.UUID)          // UUID
```

---

## 7. Relationships

### 7.1 One-to-One Relationship
```java
// User has one Profile
@Entity
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String username;

    @OneToOne(cascade = CascadeType.ALL)
    @JoinColumn(name = "profile_id")
    private Profile profile;
}

@Entity
public class Profile {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String bio;

    @OneToOne(mappedBy = "profile")
    private User user;
}
```

### 7.2 One-to-Many Relationship
```java
// User has many Posts
@Entity
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String username;

    @OneToMany(mappedBy = "user", cascade = CascadeType.ALL, fetch = FetchType.LAZY)
    private List<Post> posts = new ArrayList<>();
}

@Entity
public class Post {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String title;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id")
    private User user;
}
```

### 7.3 Many-to-Many Relationship
```java
// Student enrolls in many Courses, Course has many Students
@Entity
public class Student {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;

    @ManyToMany(cascade = CascadeType.ALL, fetch = FetchType.LAZY)
    @JoinTable(
        name = "student_course",
        joinColumns = @JoinColumn(name = "student_id"),
        inverseJoinColumns = @JoinColumn(name = "course_id")
    )
    private List<Course> courses = new ArrayList<>();
}

@Entity
public class Course {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String courseName;

    @ManyToMany(mappedBy = "courses")
    private List<Student> students = new ArrayList<>();
}
```

### 7.4 Cascade Types
```java
CascadeType.PERSIST    // Cascade persist operation
CascadeType.MERGE      // Cascade merge operation
CascadeType.REMOVE     // Cascade delete operation
CascadeType.REFRESH    // Cascade refresh operation
CascadeType.DETACH     // Cascade detach operation
CascadeType.ALL        // All of the above
```

### 7.5 Fetch Types
```java
FetchType.LAZY         // Load related data only when accessed (default for collections)
FetchType.EAGER        // Load related data immediately (default for single objects)
```

---

## 8. CRUD Operations

### 8.1 Create
```java
Session session = sessionFactory.openSession();
Transaction tx = session.beginTransaction();

User user = new User();
user.setUsername("john_doe");
user.setEmail("john@example.com");

session.save(user);  // or session.persist(user)
tx.commit();
session.close();
```

### 8.2 Read
```java
Session session = sessionFactory.openSession();

// By ID
User user = session.get(User.class, 1L);

// HQL Query
Query query = session.createQuery("FROM User WHERE username = :username");
query.setParameter("username", "john_doe");
User user = (User) query.uniqueResult();

session.close();
```

### 8.3 Update
```java
Session session = sessionFactory.openSession();
Transaction tx = session.beginTransaction();

User user = session.get(User.class, 1L);
user.setEmail("newemail@example.com");
session.update(user);  // or session.merge(user)

tx.commit();
session.close();
```

### 8.4 Delete
```java
Session session = sessionFactory.openSession();
Transaction tx = session.beginTransaction();

User user = session.get(User.class, 1L);
session.delete(user);

tx.commit();
session.close();
```

---

## 9. Query Languages

### 9.1 HQL (Hibernate Query Language)
```java
// Object-oriented query language
Session session = sessionFactory.openSession();

// SELECT
Query query = session.createQuery("FROM User WHERE age > :age");
query.setParameter("age", 18);
List<User> users = query.list();

// UPDATE
Query updateQuery = session.createQuery("UPDATE User SET email = :email WHERE id = :id");
updateQuery.setParameter("email", "new@example.com");
updateQuery.setParameter("id", 1L);
updateQuery.executeUpdate();

// DELETE
Query deleteQuery = session.createQuery("DELETE FROM User WHERE id = :id");
deleteQuery.setParameter("id", 1L);
deleteQuery.executeUpdate();

session.close();
```

### 9.2 Native SQL
```java
Session session = sessionFactory.openSession();

SQLQuery query = session.createSQLQuery("SELECT * FROM users WHERE age > ?");
query.setInteger(0, 18);
query.addEntity(User.class);
List<User> users = query.list();

session.close();
```

### 9.3 Criteria API
```java
Session session = sessionFactory.openSession();

Criteria criteria = session.createCriteria(User.class);
criteria.add(Restrictions.gt("age", 18));
criteria.add(Restrictions.like("username", "john%"));
criteria.addOrder(Order.asc("username"));

List<User> users = criteria.list();
session.close();
```

---

## 10. Session Management

### 10.1 Session Lifecycle
```
┌─────────────┐
│  Transient  │  (New object, not in DB)
└──────┬──────┘
       │ session.save()
       ↓
┌─────────────┐
│ Persistent  │  (In session, in DB)
└──────┬──────┘
       │ session.evict() or session.close()
       ↓
┌─────────────┐
│  Detached   │  (Not in session, in DB)
└──────┬──────┘
       │ session.merge()
       ↓
┌─────────────┐
│ Persistent  │
└─────────────┘
```

### 10.2 Best Practices
```java
// Use try-with-resources (Java 7+)
try (Session session = sessionFactory.openSession()) {
    Transaction tx = session.beginTransaction();
    // Operations
    tx.commit();
} catch (Exception e) {
    // Handle exception
}

// Or traditional approach
Session session = sessionFactory.openSession();
Transaction tx = null;
try {
    tx = session.beginTransaction();
    // Operations
    tx.commit();
} catch (Exception e) {
    if (tx != null) tx.rollback();
} finally {
    session.close();
}
```

---

## 11. Lazy Loading vs Eager Loading

### 11.1 Lazy Loading (Default for Collections)
```java
@OneToMany(mappedBy = "user", fetch = FetchType.LAZY)
private List<Post> posts;

// posts are NOT loaded until accessed
User user = session.get(User.class, 1L);
// At this point, posts are not loaded

List<Post> userPosts = user.getPosts();  // NOW posts are loaded
```

### 11.2 Eager Loading
```java
@OneToMany(mappedBy = "user", fetch = FetchType.EAGER)
private List<Post> posts;

// posts are loaded immediately
User user = session.get(User.class, 1L);
// posts are already loaded
```

### 11.3 N+1 Query Problem
```java
// PROBLEM: Causes N+1 queries
List<User> users = session.createQuery("FROM User").list();
for (User user : users) {
    System.out.println(user.getPosts());  // Extra query for each user
}

// SOLUTION: Use JOIN FETCH
Query query = session.createQuery("FROM User u JOIN FETCH u.posts");
List<User> users = query.list();
```

---

## 12. Inheritance Mapping

### 12.1 Single Table Inheritance
```java
@Entity
@Table(name = "employees")
@Inheritance(strategy = InheritanceType.SINGLE_TABLE)
@DiscriminatorColumn(name = "emp_type")
public class Employee {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
}

@Entity
@DiscriminatorValue("MANAGER")
public class Manager extends Employee {
    private int teamSize;
}

@Entity
@DiscriminatorValue("DEVELOPER")
public class Developer extends Employee {
    private String programmingLanguage;
}
```

### 12.2 Joined Table Inheritance
```java
@Entity
@Inheritance(strategy = InheritanceType.JOINED)
public class Employee {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
}

@Entity
@PrimaryKeyJoinColumn(name = "emp_id")
public class Manager extends Employee {
    private int teamSize;
}
```

### 12.3 Table Per Class Inheritance
```java
@Entity
@Inheritance(strategy = InheritanceType.TABLE_PER_CLASS)
public class Employee {
    @Id
    @GeneratedValue(strategy = GenerationType.TABLE)
    private Long id;
    private String name;
}

@Entity
public class Manager extends Employee {
    private int teamSize;
}
```

---

## 13. Validation and Constraints

```java
@Entity
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @NotNull(message = "Username cannot be null")
    @Size(min = 3, max = 50, message = "Username must be 3-50 characters")
    @Column(nullable = false, unique = true)
    private String username;

    @Email(message = "Email should be valid")
    @Column(unique = true)
    private String email;

    @Min(value = 18, message = "Age must be at least 18")
    @Max(value = 100, message = "Age must not exceed 100")
    private int age;

    @Pattern(regexp = "^[0-9]{10}$", message = "Phone must be 10 digits")
    private String phone;
}
```

---

## 14. Performance Optimization

### 14.1 Batch Processing
```java
Session session = sessionFactory.openSession();
Transaction tx = session.beginTransaction();

for (int i = 0; i < 10000; i++) {
    User user = new User();
    user.setUsername("user" + i);
    session.save(user);

    if (i % 100 == 0) {
        session.flush();
        session.clear();  // Clear session cache
    }
}

tx.commit();
session.close();
```

### 14.2 Query Optimization
```java
// Use pagination
Query query = session.createQuery("FROM User");
query.setFirstResult(0);      // Start from 0
query.setMaxResults(10);      // Fetch 10 records
List<User> users = query.list();

// Use projection (fetch only needed columns)
Query query = session.createQuery("SELECT u.id, u.username FROM User u");
List<Object[]> results = query.list();
```

### 14.3 Caching
```java
// First-level cache (Session-level, automatic)
User user1 = session.get(User.class, 1L);  // Query executed
User user2 = session.get(User.class, 1L);  // From cache, no query

// Second-level cache (SessionFactory-level, optional)
@Entity
@Cacheable
@Cache(usage = CacheConcurrencyStrategy.READ_WRITE)
public class User {
    // ...
}
```

---

## 15. Exception Handling

```java
Session session = null;
try {
    session = sessionFactory.openSession();
    Transaction tx = session.beginTransaction();
    
    User user = new User();
    user.setUsername("john");
    session.save(user);
    
    tx.commit();
} catch (HibernateException e) {
    System.err.println("Hibernate error: " + e.getMessage());
} catch (Exception e) {
    System.err.println("General error: " + e.getMessage());
} finally {
    if (session != null && session.isOpen()) {
        session.close();
    }
}
```

---

## 16. Common Annotations Summary

| Annotation | Purpose |
|-----------|---------|
| @Entity | Marks class as entity |
| @Table | Maps to database table |
| @Id | Primary key |
| @GeneratedValue | Auto-generate ID |
| @Column | Map to column |
| @Transient | Exclude from persistence |
| @OneToOne | One-to-one relationship |
| @OneToMany | One-to-many relationship |
| @ManyToOne | Many-to-one relationship |
| @ManyToMany | Many-to-many relationship |
| @JoinColumn | Foreign key column |
| @JoinTable | Join table for many-to-many |
| @Temporal | Date/time mapping |
| @Enumerated | Enum mapping |
| @Lob | Large object (BLOB/CLOB) |
| @Version | Optimistic locking |

---

## 17. Practical Example: Complete Application

```java
// Entity Classes
@Entity
@Table(name = "users")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true)
    private String username;

    @Email
    private String email;

    @OneToMany(mappedBy = "user", cascade = CascadeType.ALL, fetch = FetchType.LAZY)
    private List<Post> posts = new ArrayList<>();

    // Getters and Setters
}

@Entity
@Table(name = "posts")
public class Post {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String title;

    private String content;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id", nullable = false)
    private User user;

    // Getters and Setters
}

// DAO/Repository Class
public class UserDAO {
    private SessionFactory sessionFactory;

    public UserDAO(SessionFactory sessionFactory) {
        this.sessionFactory = sessionFactory;
    }

    public void saveUser(User user) {
        try (Session session = sessionFactory.openSession()) {
            Transaction tx = session.beginTransaction();
            session.save(user);
            tx.commit();
        }
    }

    public User getUserById(Long id) {
        try (Session session = sessionFactory.openSession()) {
            return session.get(User.class, id);
        }
    }

    public List<User> getAllUsers() {
        try (Session session = sessionFactory.openSession()) {
            return session.createQuery("FROM User", User.class).list();
        }
    }

    public void updateUser(User user) {
        try (Session session = sessionFactory.openSession()) {
            Transaction tx = session.beginTransaction();
            session.update(user);
            tx.commit();
        }
    }

    public void deleteUser(Long id) {
        try (Session session = sessionFactory.openSession()) {
            Transaction tx = session.beginTransaction();
            User user = session.get(User.class, id);
            if (user != null) {
                session.delete(user);
            }
            tx.commit();
        }
    }
}

// Main Application
public class HibernateApp {
    public static void main(String[] args) {
        SessionFactory sessionFactory = new Configuration()
            .configure("hibernate.cfg.xml")
            .addAnnotatedClass(User.class)
            .addAnnotatedClass(Post.class)
            .buildSessionFactory();

        UserDAO userDAO = new UserDAO(sessionFactory);

        // Create
        User user = new User();
        user.setUsername("john_doe");
        user.setEmail("john@example.com");
        userDAO.saveUser(user);

        // Read
        User retrievedUser = userDAO.getUserById(1L);
        System.out.println("User: " + retrievedUser.getUsername());

        // Update
        retrievedUser.setEmail("newemail@example.com");
        userDAO.updateUser(retrievedUser);

        // Delete
        userDAO.deleteUser(1L);

        sessionFactory.close();
    }
}
```

---

## 18. Key Takeaways

1. **Hibernate simplifies database operations** by mapping Java objects to database tables
2. **SessionFactory** is thread-safe and created once; **Session** is thread-local and created per request
3. **Relationships** (One-to-One, One-to-Many, Many-to-Many) map object associations to database foreign keys
4. **Lazy loading** improves performance by loading data only when needed
5. **HQL** is object-oriented and database-independent
6. **Cascade** operations propagate changes to related entities
7. **Transactions** ensure data consistency and support rollback
8. **Caching** improves performance by reducing database queries
9. Always close sessions and transactions properly
10. Use try-with-resources for automatic resource management

---

## 19. Useful Resources

- Official Hibernate Documentation: https://hibernate.org/orm/documentation/
- JPA Specification: https://jakarta.ee/specifications/persistence/
- Hibernate Validator: https://hibernate.org/validator/
- Hibernate Search: https://hibernate.org/search/

