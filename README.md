# Task Manager - React Application

A simple task manager application built with React featuring CRUD operations and local storage persistence.

##  Project Overview

This task manager app demonstrates core React concepts including hooks (useState, useEffect), component-based architecture, and browser localStorage for data persistence.

###  Features

-  **Add Tasks** - Create new tasks
-  **Delete Tasks** - Remove tasks
-  **Edit Tasks** - Update task text
-  **Toggle Complete** - Mark tasks as done
-  **Local Storage** - Data persists on refresh

---

##  Quick Start

```bash
# Install dependencies
npm install

# Start development server
npm start

# Build for production
npm run build
```

Open [http://localhost:3000](http://localhost:3000) to view the app.

---

##  Project Structure

```
src/
├── App.js                  
├── App.css                
├── components/
│   ├── TaskInput.js        
│   ├── TaskItem.js         
│   └── TaskList.js       
public/
└── index.html          

package.json              
README.md                  
```

---

##  React Concepts Used

### State Management (useState)
```javascript
const [tasks, setTasks] = useState([]);
```

### Side Effects (useEffect)
```javascript
// Load from localStorage on mount
useEffect(() => {
  const savedTasks = localStorage.getItem('tasks');
  if (savedTasks) setTasks(JSON.parse(savedTasks));
}, []);

// Save to localStorage when tasks change
useEffect(() => {
  localStorage.setItem('tasks', JSON.stringify(tasks));
}, [tasks]);
```

### Component Props
```javascript
<TaskItem
  task={task}
  onToggle={toggleComplete}
  onDelete={deleteTask}
  onEdit={editTask}
/>
