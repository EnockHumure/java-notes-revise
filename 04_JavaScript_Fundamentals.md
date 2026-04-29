# JavaScript - Complete Guide for Beginners

## 1. What is JavaScript?

**JavaScript** is a **programming language** that runs in web browsers and makes websites **interactive**.

### Real-Life Analogy:

Think of a website like a **restaurant**:
- **HTML** = The menu (structure, what's available)
- **CSS** = The decoration (how it looks, colors, fonts)
- **JavaScript** = The waiter (makes things happen, takes orders, responds to customers)

### What JavaScript Does:

JavaScript makes websites **interactive**:
- ✅ Respond to user clicks
- ✅ Validate form data
- ✅ Update page content without reloading
- ✅ Create animations
- ✅ Fetch data from servers
- ✅ Store data in browser

---

## 2. JavaScript Basics

### Variables - Storing Data

**Variables** are like **containers that hold data**.

```javascript
// Declare variable
let name = "John";
let age = 25;
let isStudent = true;

// Use variable
console.log(name);  // Output: John
console.log(age);   // Output: 25
```

### Real-Life Example:

```javascript
// Storing student information
let studentName = "Ahmed";
let studentAge = 20;
let studentEmail = "ahmed@school.com";
let isEnrolled = true;

console.log("Student: " + studentName);
console.log("Age: " + studentAge);
console.log("Email: " + studentEmail);
console.log("Enrolled: " + isEnrolled);
```

### Variable Types (let, const, var)

```javascript
// let - Can be changed (preferred)
let count = 0;
count = 5;  // OK

// const - Cannot be changed (use by default)
const PI = 3.14;
PI = 3.15;  // ERROR!

// var - Old way (avoid)
var name = "John";
```

**Best Practice:** Use `const` by default, `let` when you need to change

---

## 3. Data Types

### Primitive Data Types

```javascript
// String - Text
let name = "John";
let message = 'Hello, World!';

// Number - Integers and decimals
let age = 25;
let price = 19.99;

// Boolean - True or False
let isStudent = true;
let isTeacher = false;

// Null - No value
let data = null;

// Undefined - Not defined yet
let value;  // undefined

// Symbol - Unique identifier
let id = Symbol('id');
```

### Complex Data Types

```javascript
// Array - List of items
let fruits = ["apple", "banana", "orange"];
let numbers = [1, 2, 3, 4, 5];

// Object - Collection of properties
let student = {
    name: "John",
    age: 20,
    email: "john@school.com",
    isEnrolled: true
};

// Access object properties
console.log(student.name);      // John
console.log(student["age"]);    // 20
```

---

## 4. Operators

### Arithmetic Operators

```javascript
let a = 10;
let b = 3;

console.log(a + b);  // 13 (addition)
console.log(a - b);  // 7 (subtraction)
console.log(a * b);  // 30 (multiplication)
console.log(a / b);  // 3.33 (division)
console.log(a % b);  // 1 (remainder)
console.log(a ** b); // 1000 (exponent)
```

### Comparison Operators

```javascript
let x = 5;
let y = "5";

console.log(x == y);   // true (equal value)
console.log(x === y);  // false (equal value AND type)
console.log(x != y);   // false (not equal)
console.log(x !== y);  // true (not equal value or type)
console.log(x > 3);    // true (greater than)
console.log(x < 10);   // true (less than)
```

### Logical Operators

```javascript
let age = 25;
let hasLicense = true;

// AND - Both must be true
if (age >= 18 && hasLicense) {
    console.log("Can drive");
}

// OR - At least one must be true
if (age < 18 || !hasLicense) {
    console.log("Cannot drive");
}

// NOT - Reverses boolean
if (!hasLicense) {
    console.log("No license");
}
```

---

## 5. Control Flow

### If-Else Statements

```javascript
let age = 20;

if (age < 13) {
    console.log("Child");
} else if (age < 18) {
    console.log("Teenager");
} else if (age < 65) {
    console.log("Adult");
} else {
    console.log("Senior");
}
```

### Real-Life Example: Bank ATM

```javascript
let balance = 1000;
let withdrawAmount = 500;

if (withdrawAmount > balance) {
    console.log("Insufficient funds");
} else if (withdrawAmount <= 0) {
    console.log("Invalid amount");
} else {
    balance = balance - withdrawAmount;
    console.log("Withdrawal successful. New balance: " + balance);
}
```

### Switch Statement

```javascript
let day = 3;
let dayName;

switch(day) {
    case 1:
        dayName = "Monday";
        break;
    case 2:
        dayName = "Tuesday";
        break;
    case 3:
        dayName = "Wednesday";
        break;
    default:
        dayName = "Unknown";
}

console.log(dayName);  // Wednesday
```

### Ternary Operator (Short If-Else)

```javascript
let age = 20;
let status = age >= 18 ? "Adult" : "Minor";
console.log(status);  // Adult
```

---

## 6. Loops

### For Loop

```javascript
// Print numbers 1 to 5
for (let i = 1; i <= 5; i++) {
    console.log(i);
}

// Real-life: Print student names
let students = ["John", "Sarah", "Mike"];
for (let i = 0; i < students.length; i++) {
    console.log(students[i]);
}
```

### While Loop

```javascript
let count = 0;
while (count < 5) {
    console.log(count);
    count++;
}
```

### For-Of Loop (Easier for arrays)

```javascript
let fruits = ["apple", "banana", "orange"];

for (let fruit of fruits) {
    console.log(fruit);
}

// Output:
// apple
// banana
// orange
```

### Real-Life Example: Calculate Total Price

```javascript
let prices = [100, 200, 150, 300];
let total = 0;

for (let price of prices) {
    total = total + price;
}

console.log("Total: " + total);  // Total: 750
```

---

## 7. Functions

### What is a Function?

A **function** is a **reusable block of code**.

### Real-Life Analogy:

Function = A recipe that you can use many times

```javascript
// Define function
function greet(name) {
    console.log("Hello, " + name);
}

// Use function
greet("John");   // Hello, John
greet("Sarah");  // Hello, Sarah
greet("Mike");   // Hello, Mike
```

### Function with Return Value

```javascript
// Function that returns a value
function add(a, b) {
    return a + b;
}

let result = add(5, 3);
console.log(result);  // 8
```

### Real-Life Example: Calculate Discount

```javascript
function calculateDiscount(price, discountPercent) {
    let discount = price * (discountPercent / 100);
    let finalPrice = price - discount;
    return finalPrice;
}

let originalPrice = 100;
let discountPercent = 20;
let finalPrice = calculateDiscount(originalPrice, discountPercent);

console.log("Original: $" + originalPrice);
console.log("Discount: 20%");
console.log("Final Price: $" + finalPrice);  // $80
```

### Arrow Functions (Modern)

```javascript
// Regular function
function add(a, b) {
    return a + b;
}

// Arrow function (same thing)
const add = (a, b) => {
    return a + b;
};

// Short arrow function
const add = (a, b) => a + b;

// Usage
console.log(add(5, 3));  // 8
```

---

## 8. Arrays

### Array Methods

```javascript
let fruits = ["apple", "banana", "orange"];

// Add to end
fruits.push("grape");

// Remove from end
fruits.pop();

// Add to beginning
fruits.unshift("mango");

// Remove from beginning
fruits.shift();

// Find index
let index = fruits.indexOf("banana");

// Check if includes
let hasApple = fruits.includes("apple");

// Get length
let length = fruits.length;
```

### Array Methods: Map, Filter, Reduce

```javascript
let numbers = [1, 2, 3, 4, 5];

// Map - Transform each item
let doubled = numbers.map(num => num * 2);
console.log(doubled);  // [2, 4, 6, 8, 10]

// Filter - Keep only items that match condition
let evenNumbers = numbers.filter(num => num % 2 === 0);
console.log(evenNumbers);  // [2, 4]

// Reduce - Combine all items into one value
let sum = numbers.reduce((total, num) => total + num, 0);
console.log(sum);  // 15
```

### Real-Life Example: Student Grades

```javascript
let grades = [85, 92, 78, 95, 88];

// Calculate average
let average = grades.reduce((sum, grade) => sum + grade, 0) / grades.length;
console.log("Average: " + average);  // 87.6

// Get passing grades (>= 80)
let passingGrades = grades.filter(grade => grade >= 80);
console.log("Passing: " + passingGrades);  // [85, 92, 95, 88]

// Add 5 points to each grade
let boostedGrades = grades.map(grade => grade + 5);
console.log("Boosted: " + boostedGrades);  // [90, 97, 83, 100, 93]
```

---

## 9. Objects

### Creating Objects

```javascript
// Object literal
let student = {
    name: "John",
    age: 20,
    email: "john@school.com",
    isEnrolled: true,
    grades: [85, 92, 78]
};

// Access properties
console.log(student.name);      // John
console.log(student["age"]);    // 20

// Modify properties
student.age = 21;
student.email = "john.new@school.com";

// Add new property
student.phone = "123-456-7890";

// Delete property
delete student.phone;
```

### Object Methods

```javascript
let student = {
    name: "John",
    age: 20,
    greet: function() {
        console.log("Hello, I'm " + this.name);
    }
};

// Call method
student.greet();  // Hello, I'm John
```

### Real-Life Example: Bank Account

```javascript
let account = {
    accountNumber: "123456",
    accountHolder: "John",
    balance: 5000,
    
    deposit: function(amount) {
        this.balance = this.balance + amount;
        console.log("Deposited: $" + amount);
        console.log("New balance: $" + this.balance);
    },
    
    withdraw: function(amount) {
        if (amount > this.balance) {
            console.log("Insufficient funds");
        } else {
            this.balance = this.balance - amount;
            console.log("Withdrawn: $" + amount);
            console.log("New balance: $" + this.balance);
        }
    }
};

// Use account
account.deposit(1000);    // Deposited: $1000, New balance: $6000
account.withdraw(500);    // Withdrawn: $500, New balance: $5500
```

---

## 10. DOM Manipulation

### What is DOM?

**DOM** = **Document Object Model**

The DOM is the **structure of a web page** that JavaScript can interact with.

### Real-Life Analogy:

DOM = The blueprint of a house that you can modify

### Selecting Elements

```javascript
// Select by ID
let element = document.getElementById("myId");

// Select by class
let elements = document.getElementsByClassName("myClass");

// Select by tag
let paragraphs = document.getElementsByTagName("p");

// Modern way (CSS selectors)
let element = document.querySelector("#myId");
let elements = document.querySelectorAll(".myClass");
```

### Modifying Elements

```javascript
let element = document.getElementById("myElement");

// Change text
element.textContent = "New text";

// Change HTML
element.innerHTML = "<strong>Bold text</strong>";

// Change attributes
element.setAttribute("class", "new-class");
element.id = "newId";

// Change styles
element.style.color = "red";
element.style.fontSize = "20px";
element.style.backgroundColor = "yellow";
```

### Real-Life Example: Todo List

```html
<input type="text" id="todoInput" placeholder="Add a todo">
<button id="addBtn">Add</button>
<ul id="todoList"></ul>
```

```javascript
let todoInput = document.getElementById("todoInput");
let addBtn = document.getElementById("addBtn");
let todoList = document.getElementById("todoList");

addBtn.addEventListener("click", function() {
    let todoText = todoInput.value;
    
    if (todoText === "") {
        alert("Please enter a todo");
        return;
    }
    
    // Create new list item
    let li = document.createElement("li");
    li.textContent = todoText;
    
    // Add to list
    todoList.appendChild(li);
    
    // Clear input
    todoInput.value = "";
});
```

---

## 11. Events

### Common Events

```javascript
let button = document.getElementById("myButton");

// Click event
button.addEventListener("click", function() {
    console.log("Button clicked!");
});

// Input event
let input = document.getElementById("myInput");
input.addEventListener("input", function(event) {
    console.log("Input value: " + event.target.value);
});

// Submit event
let form = document.getElementById("myForm");
form.addEventListener("submit", function(event) {
    event.preventDefault();  // Prevent page reload
    console.log("Form submitted!");
});

// Mouse events
button.addEventListener("mouseenter", function() {
    console.log("Mouse entered");
});

button.addEventListener("mouseleave", function() {
    console.log("Mouse left");
});
```

### Real-Life Example: Form Validation

```html
<form id="loginForm">
    <input type="email" id="email" placeholder="Email">
    <input type="password" id="password" placeholder="Password">
    <button type="submit">Login</button>
</form>
```

```javascript
let form = document.getElementById("loginForm");

form.addEventListener("submit", function(event) {
    event.preventDefault();
    
    let email = document.getElementById("email").value;
    let password = document.getElementById("password").value;
    
    // Validate email
    if (email === "") {
        alert("Email is required");
        return;
    }
    
    // Validate password
    if (password.length < 6) {
        alert("Password must be at least 6 characters");
        return;
    }
    
    console.log("Login successful!");
    console.log("Email: " + email);
});
```

---

## 12. Async JavaScript

### Callbacks

```javascript
function fetchData(callback) {
    setTimeout(function() {
        let data = "User data";
        callback(data);
    }, 2000);
}

fetchData(function(data) {
    console.log("Data received: " + data);
});
```

### Promises

```javascript
let promise = new Promise(function(resolve, reject) {
    setTimeout(function() {
        let success = true;
        
        if (success) {
            resolve("Data loaded successfully");
        } else {
            reject("Error loading data");
        }
    }, 2000);
});

promise
    .then(function(result) {
        console.log(result);
    })
    .catch(function(error) {
        console.log(error);
    });
```

### Async-Await (Modern)

```javascript
async function fetchUserData() {
    try {
        let response = await fetch("https://api.example.com/user");
        let data = await response.json();
        console.log(data);
    } catch (error) {
        console.log("Error: " + error);
    }
}

fetchUserData();
```

### Real-Life Example: Fetch Data from API

```javascript
async function getWeather(city) {
    try {
        let response = await fetch(`https://api.weather.com/city/${city}`);
        let data = await response.json();
        
        console.log("City: " + data.city);
        console.log("Temperature: " + data.temperature);
        console.log("Condition: " + data.condition);
    } catch (error) {
        console.log("Error fetching weather: " + error);
    }
}

getWeather("Cairo");
```

---

## 13. Local Storage

### Storing Data in Browser

```javascript
// Store data
localStorage.setItem("username", "John");
localStorage.setItem("age", "25");

// Get data
let username = localStorage.getItem("username");
console.log(username);  // John

// Remove data
localStorage.removeItem("username");

// Clear all data
localStorage.clear();
```

### Real-Life Example: Save User Preferences

```javascript
// Save user preferences
function savePreferences() {
    let theme = document.getElementById("themeSelect").value;
    let language = document.getElementById("languageSelect").value;
    
    localStorage.setItem("theme", theme);
    localStorage.setItem("language", language);
    
    console.log("Preferences saved!");
}

// Load user preferences
function loadPreferences() {
    let theme = localStorage.getItem("theme") || "light";
    let language = localStorage.getItem("language") || "en";
    
    document.getElementById("themeSelect").value = theme;
    document.getElementById("languageSelect").value = language;
    
    applyTheme(theme);
}

// Apply theme
function applyTheme(theme) {
    if (theme === "dark") {
        document.body.style.backgroundColor = "#333";
        document.body.style.color = "#fff";
    } else {
        document.body.style.backgroundColor = "#fff";
        document.body.style.color = "#000";
    }
}

// Load preferences when page loads
window.addEventListener("load", loadPreferences);
```

---

## 14. Classes

### Creating Classes

```javascript
class Student {
    constructor(name, age, email) {
        this.name = name;
        this.age = age;
        this.email = email;
    }
    
    greet() {
        console.log("Hello, I'm " + this.name);
    }
    
    getInfo() {
        return this.name + " is " + this.age + " years old";
    }
}

// Create instance
let student1 = new Student("John", 20, "john@school.com");
student1.greet();  // Hello, I'm John
console.log(student1.getInfo());  // John is 20 years old
```

### Real-Life Example: Bank Account Class

```javascript
class BankAccount {
    constructor(accountNumber, accountHolder, balance) {
        this.accountNumber = accountNumber;
        this.accountHolder = accountHolder;
        this.balance = balance;
    }
    
    deposit(amount) {
        this.balance = this.balance + amount;
        console.log("Deposited: $" + amount);
        return this.balance;
    }
    
    withdraw(amount) {
        if (amount > this.balance) {
            console.log("Insufficient funds");
            return null;
        }
        this.balance = this.balance - amount;
        console.log("Withdrawn: $" + amount);
        return this.balance;
    }
    
    getBalance() {
        return this.balance;
    }
}

// Create account
let account = new BankAccount("123456", "John", 5000);
account.deposit(1000);    // Deposited: $1000
account.withdraw(500);    // Withdrawn: $500
console.log(account.getBalance());  // 5500
```

---

## 15. Common Mistakes to Avoid

### Mistake 1: Not Using Const/Let

```javascript
// WRONG - Creates global variable
function test() {
    x = 10;
}

// RIGHT - Use const or let
function test() {
    const x = 10;
}
```

### Mistake 2: Forgetting Return Statement

```javascript
// WRONG
function add(a, b) {
    a + b;  // No return!
}

// RIGHT
function add(a, b) {
    return a + b;
}
```

### Mistake 3: Not Handling Errors

```javascript
// WRONG
let data = JSON.parse(userInput);

// RIGHT
try {
    let data = JSON.parse(userInput);
} catch (error) {
    console.log("Error parsing JSON: " + error);
}
```

### Mistake 4: Modifying Array While Looping

```javascript
// WRONG
let arr = [1, 2, 3, 4, 5];
for (let i = 0; i < arr.length; i++) {
    arr.splice(i, 1);  // Modifying while looping
}

// RIGHT
let arr = [1, 2, 3, 4, 5];
arr = arr.filter(num => num > 2);
```

---

## 16. Summary

| Concept | What It Is | Example |
|---------|-----------|---------|
| **Variable** | Container for data | `let name = "John"` |
| **Function** | Reusable code block | `function greet() {}` |
| **Array** | List of items | `[1, 2, 3]` |
| **Object** | Collection of properties | `{name: "John"}` |
| **Event** | User interaction | Click, input, submit |
| **DOM** | Web page structure | `document.getElementById()` |
| **Promise** | Async operation | `fetch()` |
| **Class** | Blueprint for objects | `class Student {}` |

---

## 17. Key Takeaways

1. ✅ **JavaScript** = Programming language for web interactivity
2. ✅ **Variables** = Store data (use const by default)
3. ✅ **Functions** = Reusable code blocks
4. ✅ **Arrays** = Lists of items
5. ✅ **Objects** = Collections of properties
6. ✅ **DOM** = Interact with web page
7. ✅ **Events** = Respond to user actions
8. ✅ **Async** = Handle long operations
9. ✅ **Classes** = Create reusable blueprints
10. ✅ **Local Storage** = Save data in browser

