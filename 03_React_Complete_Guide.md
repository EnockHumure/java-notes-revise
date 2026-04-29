# React - Complete Guide for Beginners

## 1. What is React?

**React** is a **JavaScript library** for building **user interfaces** (UI).

### What is a User Interface (UI)?

A **user interface** is everything you see and interact with on a website or app:
- Buttons
- Text boxes
- Images
- Forms
- Navigation menus
- etc.

### Real-Life Analogy:

Think of React like a **LEGO building system**:
- **Without React:** You build a house brick by brick manually (tedious, error-prone)
- **With React:** You have pre-made LEGO blocks that you can combine and reuse (fast, organized)

### What React Does:

React makes it **easy to**:
- ✅ Build interactive UIs
- ✅ Reuse components
- ✅ Update UI automatically when data changes
- ✅ Manage complex applications

---

## 2. Why Use React?

### Problem Without React:

```javascript
// Without React - Manual DOM manipulation
document.getElementById("button").addEventListener("click", function() {
    document.getElementById("count").innerText = count + 1;
    count = count + 1;
});

// Lots of manual code, hard to maintain
```

### Solution With React:

```javascript
// With React - Automatic UI updates
function Counter() {
    const [count, setCount] = useState(0);
    
    return (
        <div>
            <p>Count: {count}</p>
            <button onClick={() => setCount(count + 1)}>
                Increment
            </button>
        </div>
    );
}

// Clean, simple, automatic
```

### Benefits of React:

- ✅ **Reusable Components** - Write once, use many times
- ✅ **Automatic Updates** - UI updates when data changes
- ✅ **Easy to Maintain** - Clean, organized code
- ✅ **Fast Performance** - Efficient rendering
- ✅ **Large Community** - Lots of resources and libraries

---

## 3. React Basics

### What is JSX?

**JSX** = **JavaScript XML**

JSX lets you write **HTML-like code in JavaScript**.

```javascript
// JSX - Looks like HTML
const element = <h1>Hello, World!</h1>;

// Gets converted to JavaScript
const element = React.createElement('h1', null, 'Hello, World!');
```

### Why JSX?

- ✅ Easier to read and write
- ✅ Looks like HTML
- ✅ Mixes HTML and JavaScript

---

## 4. Components

### What is a Component?

A **component** is a **reusable piece of UI**.

Think of it like a **LEGO block** - you can use it many times in different places.

### Real-Life Example:

```
Website = Collection of Components

┌─────────────────────────────────┐
│ Header Component                │
│ (Logo, Navigation)              │
├─────────────────────────────────┤
│ Main Content Component          │
│ (Article, Images)               │
├─────────────────────────────────┤
│ Sidebar Component               │
│ (Related Posts)                 │
├─────────────────────────────────┤
│ Footer Component                │
│ (Links, Copyright)              │
└─────────────────────────────────┘
```

### Types of Components

#### 1. Functional Components (Modern)

```javascript
// Functional Component - Simple function
function Welcome() {
    return <h1>Hello, World!</h1>;
}

// Or using arrow function
const Welcome = () => {
    return <h1>Hello, World!</h1>;
};

// Usage
<Welcome />
```

#### 2. Class Components (Old)

```javascript
// Class Component - Using class
class Welcome extends React.Component {
    render() {
        return <h1>Hello, World!</h1>;
    }
}

// Usage
<Welcome />
```

**Note:** Functional components are now preferred!

---

## 5. Props (Properties)

### What are Props?

**Props** are **inputs to a component** (like function parameters).

Props let you pass data from parent to child component.

### Real-Life Analogy:

Props = Function parameters

```javascript
// Function with parameters
function greet(name) {
    return "Hello, " + name;
}

// Component with props
function Greeting(props) {
    return <h1>Hello, {props.name}</h1>;
}
```

### Props Example:

```javascript
// Parent Component
function App() {
    return (
        <div>
            <Greeting name="John" />
            <Greeting name="Sarah" />
            <Greeting name="Mike" />
        </div>
    );
}

// Child Component
function Greeting(props) {
    return <h1>Hello, {props.name}!</h1>;
}

// Output:
// Hello, John!
// Hello, Sarah!
// Hello, Mike!
```

### Props are Read-Only

```javascript
// WRONG - Cannot modify props
function Greeting(props) {
    props.name = "Bob";  // ERROR!
    return <h1>Hello, {props.name}</h1>;
}

// RIGHT - Props are read-only
function Greeting(props) {
    return <h1>Hello, {props.name}</h1>;
}
```

---

## 6. State

### What is State?

**State** is **data that can change** inside a component.

When state changes, the component automatically re-renders (updates).

### Real-Life Analogy:

State = A variable that can change

```javascript
// Regular variable (doesn't trigger re-render)
let count = 0;

// State (triggers re-render when changed)
const [count, setCount] = useState(0);
```

### State Example:

```javascript
import { useState } from 'react';

function Counter() {
    // Declare state
    const [count, setCount] = useState(0);
    
    return (
        <div>
            <p>Count: {count}</p>
            <button onClick={() => setCount(count + 1)}>
                Increment
            </button>
        </div>
    );
}

// When button is clicked:
// 1. setCount(count + 1) is called
// 2. count state changes
// 3. Component re-renders
// 4. UI updates automatically
```

### State vs Props

| Aspect | State | Props |
|--------|-------|-------|
| **Can Change** | Yes | No |
| **Triggers Re-render** | Yes | Yes |
| **Passed to Child** | No | Yes |
| **Modified By** | Component itself | Parent component |
| **Example** | Counter value | User name |

---

## 7. Hooks

### What are Hooks?

**Hooks** are **functions that let you use React features** in functional components.

### Common Hooks

#### 1. useState - Manage State

```javascript
import { useState } from 'react';

function Counter() {
    const [count, setCount] = useState(0);
    
    return (
        <div>
            <p>Count: {count}</p>
            <button onClick={() => setCount(count + 1)}>
                Increment
            </button>
        </div>
    );
}
```

#### 2. useEffect - Side Effects

**Side effects** are things that happen outside the component (API calls, timers, etc.)

```javascript
import { useState, useEffect } from 'react';

function App() {
    const [data, setData] = useState(null);
    
    // Run once when component mounts
    useEffect(() => {
        // Fetch data from API
        fetch('https://api.example.com/data')
            .then(response => response.json())
            .then(data => setData(data));
    }, []);  // Empty dependency array = run once
    
    return <div>{data}</div>;
}
```

#### 3. useContext - Share Data

```javascript
import { createContext, useContext } from 'react';

// Create context
const UserContext = createContext();

// Provider component
function App() {
    const user = { name: "John", age: 30 };
    
    return (
        <UserContext.Provider value={user}>
            <Profile />
        </UserContext.Provider>
    );
}

// Consumer component
function Profile() {
    const user = useContext(UserContext);
    return <h1>Hello, {user.name}</h1>;
}
```

---

## 8. Conditional Rendering

### Showing/Hiding Components Based on Conditions

```javascript
function LoginPage() {
    const [isLoggedIn, setIsLoggedIn] = useState(false);
    
    // Method 1: If-else
    if (isLoggedIn) {
        return <h1>Welcome back!</h1>;
    } else {
        return <h1>Please log in</h1>;
    }
}

// Method 2: Ternary operator
function LoginPage() {
    const [isLoggedIn, setIsLoggedIn] = useState(false);
    
    return (
        <div>
            {isLoggedIn ? <h1>Welcome back!</h1> : <h1>Please log in</h1>}
        </div>
    );
}

// Method 3: Logical AND
function LoginPage() {
    const [isLoggedIn, setIsLoggedIn] = useState(false);
    
    return (
        <div>
            {isLoggedIn && <h1>Welcome back!</h1>}
        </div>
    );
}
```

---

## 9. Lists and Keys

### Rendering Lists

```javascript
function StudentList() {
    const students = ["John", "Sarah", "Mike"];
    
    return (
        <ul>
            {students.map((student, index) => (
                <li key={index}>{student}</li>
            ))}
        </ul>
    );
}

// Output:
// - John
// - Sarah
// - Mike
```

### Why Keys?

Keys help React identify which items have changed.

```javascript
// WRONG - Using index as key (can cause bugs)
{students.map((student, index) => (
    <li key={index}>{student}</li>
))}

// RIGHT - Using unique ID as key
{students.map((student) => (
    <li key={student.id}>{student.name}</li>
))}
```

---

## 10. Forms and Input

### Handling Form Input

```javascript
import { useState } from 'react';

function LoginForm() {
    const [email, setEmail] = useState("");
    const [password, setPassword] = useState("");
    
    const handleSubmit = (e) => {
        e.preventDefault();  // Prevent page reload
        console.log("Email:", email);
        console.log("Password:", password);
    };
    
    return (
        <form onSubmit={handleSubmit}>
            <input
                type="email"
                value={email}
                onChange={(e) => setEmail(e.target.value)}
                placeholder="Enter email"
            />
            
            <input
                type="password"
                value={password}
                onChange={(e) => setPassword(e.target.value)}
                placeholder="Enter password"
            />
            
            <button type="submit">Login</button>
        </form>
    );
}
```

---

## 11. Event Handling

### Common Events

```javascript
function EventDemo() {
    const handleClick = () => {
        console.log("Button clicked!");
    };
    
    const handleChange = (e) => {
        console.log("Input value:", e.target.value);
    };
    
    const handleSubmit = (e) => {
        e.preventDefault();
        console.log("Form submitted!");
    };
    
    return (
        <div>
            <button onClick={handleClick}>Click me</button>
            
            <input onChange={handleChange} />
            
            <form onSubmit={handleSubmit}>
                <button type="submit">Submit</button>
            </form>
        </div>
    );
}
```

### Common Events

| Event | Trigger |
|-------|---------|
| **onClick** | When element is clicked |
| **onChange** | When input value changes |
| **onSubmit** | When form is submitted |
| **onFocus** | When element gets focus |
| **onBlur** | When element loses focus |
| **onMouseEnter** | When mouse enters element |
| **onMouseLeave** | When mouse leaves element |

---

## 12. Styling in React

### Method 1: Inline Styles

```javascript
function StyledComponent() {
    const styles = {
        container: {
            backgroundColor: "blue",
            padding: "20px",
            borderRadius: "5px"
        },
        text: {
            color: "white",
            fontSize: "18px"
        }
    };
    
    return (
        <div style={styles.container}>
            <p style={styles.text}>Hello, World!</p>
        </div>
    );
}
```

### Method 2: CSS Classes

```javascript
// App.css
.container {
    background-color: blue;
    padding: 20px;
    border-radius: 5px;
}

.text {
    color: white;
    font-size: 18px;
}

// App.js
import './App.css';

function StyledComponent() {
    return (
        <div className="container">
            <p className="text">Hello, World!</p>
        </div>
    );
}
```

### Method 3: CSS Modules

```javascript
// App.module.css
.container {
    background-color: blue;
    padding: 20px;
}

// App.js
import styles from './App.module.css';

function StyledComponent() {
    return (
        <div className={styles.container}>
            <p>Hello, World!</p>
        </div>
    );
}
```

---

## 13. Component Lifecycle

### Lifecycle Phases

```
┌─────────────────────────────────────────┐
│ 1. MOUNTING (Component is created)      │
│    - Component is created               │
│    - useEffect runs (if dependency = [])│
│    - Component renders                  │
└─────────────────────────────────────────┘
         ↓
┌─────────────────────────────────────────┐
│ 2. UPDATING (Component is updated)      │
│    - State or props change              │
│    - useEffect runs (if dependencies)   │
│    - Component re-renders               │
└─────────────────────────────────────────┘
         ↓
┌─────────────────────────────────────────┐
│ 3. UNMOUNTING (Component is removed)    │
│    - Component is removed from DOM      │
│    - Cleanup function runs              │
└─────────────────────────────────────────┘
```

### useEffect Examples

```javascript
import { useEffect, useState } from 'react';

function LifecycleDemo() {
    const [count, setCount] = useState(0);
    
    // Runs once when component mounts
    useEffect(() => {
        console.log("Component mounted!");
    }, []);
    
    // Runs every time count changes
    useEffect(() => {
        console.log("Count changed:", count);
    }, [count]);
    
    // Runs on every render
    useEffect(() => {
        console.log("Component rendered!");
    });
    
    // Cleanup function (runs when component unmounts)
    useEffect(() => {
        return () => {
            console.log("Component unmounting!");
        };
    }, []);
    
    return (
        <div>
            <p>Count: {count}</p>
            <button onClick={() => setCount(count + 1)}>
                Increment
            </button>
        </div>
    );
}
```

---

## 14. API Calls in React

### Fetching Data from API

```javascript
import { useState, useEffect } from 'react';

function UserList() {
    const [users, setUsers] = useState([]);
    const [loading, setLoading] = useState(true);
    const [error, setError] = useState(null);
    
    useEffect(() => {
        // Fetch data when component mounts
        fetch('https://api.example.com/users')
            .then(response => response.json())
            .then(data => {
                setUsers(data);
                setLoading(false);
            })
            .catch(err => {
                setError(err.message);
                setLoading(false);
            });
    }, []);
    
    if (loading) return <p>Loading...</p>;
    if (error) return <p>Error: {error}</p>;
    
    return (
        <ul>
            {users.map(user => (
                <li key={user.id}>{user.name}</li>
            ))}
        </ul>
    );
}
```

---

## 15. Component Communication

### Parent to Child (Props)

```javascript
// Parent
function App() {
    return <Child message="Hello from parent" />;
}

// Child
function Child(props) {
    return <p>{props.message}</p>;
}
```

### Child to Parent (Callback)

```javascript
// Parent
function App() {
    const handleChildClick = (data) => {
        console.log("Data from child:", data);
    };
    
    return <Child onChildClick={handleChildClick} />;
}

// Child
function Child(props) {
    return (
        <button onClick={() => props.onChildClick("Hello from child")}>
            Click me
        </button>
    );
}
```

### Sibling to Sibling (Shared State)

```javascript
// Parent
function App() {
    const [message, setMessage] = useState("");
    
    return (
        <div>
            <Child1 onSend={setMessage} />
            <Child2 message={message} />
        </div>
    );
}

// Child 1 - Sender
function Child1(props) {
    return (
        <button onClick={() => props.onSend("Hello from Child1")}>
            Send Message
        </button>
    );
}

// Child 2 - Receiver
function Child2(props) {
    return <p>{props.message}</p>;
}
```

---

## 16. State Management (Redux)

### What is Redux?

**Redux** is a library for managing **global state** (data shared across many components).

### Redux Flow

```
┌─────────────────────────────────────────┐
│ Component                               │
│ (Displays UI)                           │
└────────────────┬────────────────────────┘
                 │ Dispatch Action
                 ↓
┌─────────────────────────────────────────┐
│ Reducer                                 │
│ (Updates state based on action)         │
└────────────────┬────────────────────────┘
                 │ Returns new state
                 ↓
┌─────────────────────────────────────────┐
│ Store                                   │
│ (Holds global state)                    │
└────────────────┬────────────────────────┘
                 │ Notifies subscribers
                 ↓
┌─────────────────────────────────────────┐
│ Component                               │
│ (Re-renders with new state)             │
└─────────────────────────────────────────┘
```

### Redux Example

```javascript
// 1. Define actions
const INCREMENT = 'INCREMENT';
const DECREMENT = 'DECREMENT';

// 2. Define reducer
function counterReducer(state = 0, action) {
    switch(action.type) {
        case INCREMENT:
            return state + 1;
        case DECREMENT:
            return state - 1;
        default:
            return state;
    }
}

// 3. Create store
import { createStore } from 'redux';
const store = createStore(counterReducer);

// 4. Use in component
function Counter() {
    const [count, setCount] = useState(store.getState());
    
    useEffect(() => {
        const unsubscribe = store.subscribe(() => {
            setCount(store.getState());
        });
        return unsubscribe;
    }, []);
    
    return (
        <div>
            <p>Count: {count}</p>
            <button onClick={() => store.dispatch({ type: INCREMENT })}>
                Increment
            </button>
            <button onClick={() => store.dispatch({ type: DECREMENT })}>
                Decrement
            </button>
        </div>
    );
}
```

---

## 17. Routing (Navigation)

### What is Routing?

**Routing** is navigating between different pages in a single-page application.

### React Router Example

```javascript
import { BrowserRouter, Routes, Route, Link } from 'react-router-dom';

function App() {
    return (
        <BrowserRouter>
            <nav>
                <Link to="/">Home</Link>
                <Link to="/about">About</Link>
                <Link to="/contact">Contact</Link>
            </nav>
            
            <Routes>
                <Route path="/" element={<Home />} />
                <Route path="/about" element={<About />} />
                <Route path="/contact" element={<Contact />} />
            </Routes>
        </BrowserRouter>
    );
}

function Home() {
    return <h1>Home Page</h1>;
}

function About() {
    return <h1>About Page</h1>;
}

function Contact() {
    return <h1>Contact Page</h1>;
}
```

---

## 18. Complete Example: Todo App

```javascript
import { useState } from 'react';
import './TodoApp.css';

function TodoApp() {
    const [todos, setTodos] = useState([]);
    const [input, setInput] = useState("");
    
    // Add todo
    const addTodo = () => {
        if (input.trim() === "") return;
        
        const newTodo = {
            id: Date.now(),
            text: input,
            completed: false
        };
        
        setTodos([...todos, newTodo]);
        setInput("");
    };
    
    // Toggle todo
    const toggleTodo = (id) => {
        setTodos(todos.map(todo =>
            todo.id === id ? { ...todo, completed: !todo.completed } : todo
        ));
    };
    
    // Delete todo
    const deleteTodo = (id) => {
        setTodos(todos.filter(todo => todo.id !== id));
    };
    
    return (
        <div className="todo-container">
            <h1>My Todo List</h1>
            
            <div className="input-section">
                <input
                    type="text"
                    value={input}
                    onChange={(e) => setInput(e.target.value)}
                    onKeyPress={(e) => e.key === 'Enter' && addTodo()}
                    placeholder="Add a new todo..."
                />
                <button onClick={addTodo}>Add</button>
            </div>
            
            <ul className="todo-list">
                {todos.map(todo => (
                    <li key={todo.id} className={todo.completed ? 'completed' : ''}>
                        <input
                            type="checkbox"
                            checked={todo.completed}
                            onChange={() => toggleTodo(todo.id)}
                        />
                        <span>{todo.text}</span>
                        <button onClick={() => deleteTodo(todo.id)}>Delete</button>
                    </li>
                ))}
            </ul>
            
            <p>Total: {todos.length} | Completed: {todos.filter(t => t.completed).length}</p>
        </div>
    );
}

export default TodoApp;
```

---

## 19. Best Practices

### 1. Keep Components Small

```javascript
// WRONG - Component doing too much
function UserProfile() {
    // Fetches data, renders form, handles validation, etc.
}

// RIGHT - Small, focused components
function UserProfile() {
    return (
        <div>
            <UserHeader />
            <UserForm />
            <UserStats />
        </div>
    );
}
```

### 2. Use Meaningful Names

```javascript
// WRONG
const [d, setD] = useState("");
const [u, setU] = useState([]);

// RIGHT
const [description, setDescription] = useState("");
const [users, setUsers] = useState([]);
```

### 3. Avoid Prop Drilling

```javascript
// WRONG - Passing props through many levels
<GrandParent data={data} />
  <Parent data={data} />
    <Child data={data} />

// RIGHT - Use Context API
<UserProvider>
    <GrandParent />
      <Parent />
        <Child />
</UserProvider>
```

### 4. Use Keys in Lists

```javascript
// WRONG
{items.map((item, index) => (
    <div key={index}>{item}</div>
))}

// RIGHT
{items.map((item) => (
    <div key={item.id}>{item}</div>
))}
```

### 5. Memoize Expensive Computations

```javascript
import { useMemo } from 'react';

function ExpensiveComponent({ data }) {
    const result = useMemo(() => {
        // Expensive calculation
        return data.reduce((sum, item) => sum + item, 0);
    }, [data]);
    
    return <p>Result: {result}</p>;
}
```

---

## 20. Common Mistakes to Avoid

### Mistake 1: Modifying State Directly

```javascript
// WRONG
state.name = "John";

// RIGHT
setState({ ...state, name: "John" });
```

### Mistake 2: Using Index as Key

```javascript
// WRONG
{items.map((item, index) => (
    <div key={index}>{item}</div>
))}

// RIGHT
{items.map((item) => (
    <div key={item.id}>{item}</div>
))}
```

### Mistake 3: Missing Dependencies in useEffect

```javascript
// WRONG - Missing dependency
useEffect(() => {
    console.log(count);
}, []);

// RIGHT - Include dependency
useEffect(() => {
    console.log(count);
}, [count]);
```

### Mistake 4: Calling Hooks Conditionally

```javascript
// WRONG
if (condition) {
    const [state, setState] = useState(0);
}

// RIGHT
const [state, setState] = useState(0);
if (condition) {
    // Use state
}
```

---

## 21. Project Structure

### Recommended Folder Structure

```
my-react-app/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── Header.js
│   │   ├── Footer.js
│   │   └── Card.js
│   ├── pages/
│   │   ├── Home.js
│   │   ├── About.js
│   │   └── Contact.js
│   ├── hooks/
│   │   ├── useAuth.js
│   │   └── useFetch.js
│   ├── utils/
│   │   ├── api.js
│   │   └── helpers.js
│   ├── styles/
│   │   ├── App.css
│   │   └── index.css
│   ├── App.js
│   └── index.js
├── package.json
└── README.md
```

---

## 22. Setting Up React Project

### Using Create React App

```bash
# Create new React project
npx create-react-app my-app

# Navigate to project
cd my-app

# Start development server
npm start

# Build for production
npm run build
```

### Project Files

```
my-app/
├── src/
│   ├── App.js          # Main component
│   ├── App.css         # Styles
│   ├── index.js        # Entry point
│   └── index.css       # Global styles
├── public/
│   └── index.html      # HTML template
├── package.json        # Dependencies
└── README.md           # Documentation
```

---

## 23. Summary

| Concept | What It Is | Example |
|---------|-----------|---------|
| **React** | JavaScript library for UI | Building websites |
| **Component** | Reusable UI piece | Button, Card, Header |
| **Props** | Input to component | `<Button text="Click" />` |
| **State** | Data that can change | Counter value |
| **Hooks** | Functions for features | useState, useEffect |
| **JSX** | HTML-like syntax | `<h1>Hello</h1>` |
| **Event** | User interaction | Click, change, submit |
| **Lifecycle** | Component phases | Mount, update, unmount |
| **Routing** | Navigation | React Router |
| **Redux** | Global state | Shared data |

---

## 24. Key Takeaways

1. ✅ **React** = JavaScript library for building UIs
2. ✅ **Components** = Reusable pieces of UI
3. ✅ **Props** = Pass data from parent to child
4. ✅ **State** = Data that can change
5. ✅ **Hooks** = Functions for React features
6. ✅ **JSX** = HTML-like syntax in JavaScript
7. ✅ **Events** = Handle user interactions
8. ✅ **Lifecycle** = Component phases (mount, update, unmount)
9. ✅ **Routing** = Navigate between pages
10. ✅ **Redux** = Manage global state

---

## 25. Learning Path

### Beginner Level
1. Learn JSX syntax
2. Create functional components
3. Understand props
4. Learn state with useState
5. Handle events

### Intermediate Level
1. Learn useEffect hook
2. Fetch data from APIs
3. Handle forms
4. Conditional rendering
5. Lists and keys

### Advanced Level
1. Learn useContext
2. Learn Redux
3. Learn React Router
4. Custom hooks
5. Performance optimization

---

## 26. Useful Resources

- **Official React Docs:** https://react.dev
- **React Tutorial:** https://react.dev/learn
- **Create React App:** https://create-react-app.dev
- **React Router:** https://reactrouter.com
- **Redux:** https://redux.js.org
- **React Icons:** https://react-icons.github.io/react-icons

---

## 27. Quick Reference

### Create Component
```javascript
function MyComponent() {
    return <h1>Hello</h1>;
}
```

### Use State
```javascript
const [count, setCount] = useState(0);
```

### Use Effect
```javascript
useEffect(() => {
    // Code here
}, []);
```

### Handle Event
```javascript
<button onClick={() => console.log("Clicked")}>Click</button>
```

### Render List
```javascript
{items.map(item => <div key={item.id}>{item.name}</div>)}
```

### Conditional Render
```javascript
{isLoggedIn ? <Dashboard /> : <Login />}
```

### Pass Props
```javascript
<Component name="John" age={30} />
```

### Use Props
```javascript
function Component(props) {
    return <p>{props.name}</p>;
}
```

