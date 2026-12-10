##  What is a Vue component?

A component is a reusable part of our application's user interface.

For example, Let's take an example of Employee Management System ,will have:

Employee Management System

Dashboard

# 120

Total employees

# 105

Active

# 15

Inactive

Employee List

| ID  | Name  | Department |
| --- | ----- | ---------- |
| 101 | Rahul | IT         |
| 102 | Priya | HR         |
| 103 | Arjun | Finance    |


We can divide this screen into reusable components:

- `Dashboard.vue`
- `EmployeeStats.vue`
- `EmployeeTable.vue`
- `EmployeeRow.vue`

Why?

Suppose we need to change the employee table design. We can work on `EmployeeTable.vue` without rewriting the entire application.

This is how professional Vue applications are organized.

##  What does a Vue component look like?
Create App.vue file.

A Vue component usually contains three sections:

```
<template>
  <h1>Hello World</h1>
  <h2>{{ msg }}</h2>
</template>

<script setup>
 const msg="Welcome to vue"
</script>

<style scoped>
 h1 {
  color: blue;
 }
 h2{
  color: green;
 }
</style>
```

Let's understand them.

| Section          | Purpose                    |
| ---------------- | -------------------------- |
| `<template>`     | What appears on the screen |
| `<script setup>` | JavaScript logic           |
| `<style scoped>` | CSS for this component     |

`scoped` means the styles apply to this component rather than accidentally affecting other components.

Here, {{ msg }} connects the JavaScript variable to the HTML output. This is called interpolation.

##  Example: Display employee information

Replace the contents of `App.vue` temporarily with this:

```
<template>
  <div>
    <h1>Employee Management System</h1>

    <h2>{{ employeeName }}</h2>
    <p>Department: {{ department }}</p>
    <p>Salary: ₹{{ salary }}</p>
  </div>
</template>

<script setup>
const employeeName = "Rahul";
const department = "Frontend";
const salary = 35000;
</script>

<style scoped>
h1 {
  color: blue;
}

div {
  padding: 20px;
}
</style>
```

What is happening?

- `employeeName` stores Rahul.
- `department` stores Frontend.
- `salary` stores 35000.
- `{{ employeeName }}` displays the JavaScript value inside the template.

This is called interpolation.

We use interpolation whenever we want to display JavaScript data in our Vue template.

## Where does JavaScript logic get used in real projects?
For example, suppose our Employee Management System has 100 employees.

JavaScript handles:
- Employee data.
- Calculating total employees.
- Filtering employees by department.
- Searching employees.
- Processing API responses.
  
Vue displays the results on the screen.

##  Display multiple employees

Real applications have multiple employees. We don't create separate HTML elements manually for every employee.

We use arrays and Vue's `v-for`.

Example:

```
<template>
  <div>
    <h1>Employee List</h1>

    <div v-for="employee in employees" :key="employee.id">
      <h3>{{ employee.name }}</h3>
      <p>{{ employee.department }}</p>
    </div>
  </div>
</template>

<script setup>
const employees = [
  {
    id: 1,
    name: "Rahul",
    department: "IT"
  },
  {
    id: 2,
    name: "Priya",
    department: "HR"
  },
  {
    id: 3,
    name: "Arjun",
    department: "Finance"
  }
];
</script>
```

Important concepts:

- `employees` is an array.
- Each employee is an object.
- `v-for` repeats the HTML for every employee.
- `employee` represents the current employee.
- `:key="employee.id"` gives Vue a unique identifier for each row.

This pattern appears frequently in company projects.

##  Interview programming practice

Imagine an interviewer gives you this employee data:

```
const employees = [
  { name: "Rahul", department: "IT" },
  { name: "Priya", department: "HR" },
  { name: "Arjun", department: "IT" },
  { name: "Sneha", department: "Finance" }
];
```

Question: Return only employees who belong to the IT department.

Example solution:

```
const itEmployees = employees.filter(
  employee => employee.department === "IT"
);

console.log(itEmployees);
```

Output:

```
[
  { name: "Rahul", department: "IT" },
  { name: "Arjun", department: "IT" }
]
```

Why use `filter()`?

It checks every array element and returns a new array containing only the elements that satisfy the condition.


## Your  tasks

Task 1: Employee information

Create an employee object with:

- Name
- Employee ID
- Department
- Salary

Display all four values in `App.vue`.

Task 2: Employee list

Create an array containing five employees.

Display all five using `v-for`.

Task 3: Department filtering

Display only employees belonging to the IT department using JavaScript `filter()`.

Task 4: Explain the concepts

Tell me in your own words:

1. What is a Vue component?
2. What is the purpose of `<template>`?
3. What is interpolation?
4. Why do we use `v-for`?
5. Why do we use `:key`?
6. What does `filter()` do?


## Your tasks Answers

Task 1: Display employee information

Replace your `App.vue` contents with:

```
<template>
  <div>
    <h1>Employee Management System</h1>

    <h2>Employee Details</h2>

    <p>Name: {{ employee.name }}</p>
    <p>Employee ID: {{ employee.id }}</p>
    <p>Department: {{ employee.department }}</p>
    <p>Salary: ₹{{ employee.salary }}</p>
  </div>
</template>

<script setup>
const employee = {
  name: "Rahul",
  id: 101,
  department: "IT",
  salary: 35000
};
</script>

<style scoped>
div {
  padding: 20px;
}

h1 {
  color: blue;
}
</style>
```

Expected output:

# Employee Management System

Employee Details

- Name: Rahul
- Employee ID: 101
- Department: IT
- Salary: ₹35,000

Explanation:

- `employee` is a JavaScript object.
- It contains four properties.
- `employee.name` accesses the name property.
- `{{ employee.name }}` displays its value in the browser.

Task 2: Display five employees

```
<template>
  <div>
    <h1>Employee List</h1>

    <div
      v-for="employee in employees"
      :key="employee.id"
      class="employee-card"
    >
      <h3>{{ employee.name }}</h3>
      <p>ID: {{ employee.id }}</p>
      <p>Department: {{ employee.department }}</p>
      <p>Salary: ₹{{ employee.salary }}</p>
    </div>
  </div>
</template>

<script setup>
const employees = [
  {
    id: 101,
    name: "Rahul",
    department: "IT",
    salary: 35000
  },
  {
    id: 102,
    name: "Priya",
    department: "HR",
    salary: 40000
  },
  {
    id: 103,
    name: "Arjun",
    department: "Finance",
    salary: 45000
  },
  {
    id: 104,
    name: "Sneha",
    department: "IT",
    salary: 38000
  },
  {
    id: 105,
    name: "Kiran",
    department: "Marketing",
    salary: 30000
  }
];
</script>

<style scoped>
.employee-card {
  border: 1px solid #ccc;
  padding: 15px;
  margin-bottom: 10px;
  border-radius: 8px;
}
</style>
```

Explanation:

`v-for="employee in employees"` repeats the employee card for every item in the array.

`:key="employee.id"` gives every rendered employee a unique key. Vue uses it to track list items efficiently when the list changes.

Task 3: Filter IT department employees

```
<template>
  <div>
    <h1>IT Department Employees</h1>

    <div
      v-for="employee in itEmployees"
      :key="employee.id"
      class="employee-card"
    >
      <h3>{{ employee.name }}</h3>
      <p>Department: {{ employee.department }}</p>
    </div>
  </div>
</template>

<script setup>
const employees = [
  { id: 101, name: "Rahul", department: "IT" },
  { id: 102, name: "Priya", department: "HR" },
  { id: 103, name: "Arjun", department: "IT" },
  { id: 104, name: "Sneha", department: "Finance" }
];

const itEmployees = employees.filter(
  employee => employee.department === "IT"
);
</script>

<style scoped>
.employee-card {
  border: 1px solid #ccc;
  padding: 10px;
  margin-bottom: 10px;
}
</style>
```

Expected output:

IT Department Employees

Rahul

IT

Arjun

IT

How `filter()` works:

1. It checks Rahul. Department is IT. Keep him.
2. It checks Priya. Department is HR. Exclude her.
3. It checks Arjun. Department is IT. Keep him.
4. It checks Sneha. Department is Finance. Exclude her.

The result is a new array containing Rahul and Arjun.

Task 4: Interview answers

| Question                    | Answer                                                            |
| --------------------------- | ----------------------------------------------------------------- |
| 1. What is a Vue component? | A reusable piece of a Vue application's user interface.           |
| 2. Purpose of `<template>`? | Defines the HTML-like structure displayed on the screen.          |
| 3. What is interpolation?   | Displaying JavaScript values inside a template using `{{ }}`.     |
| 4. Why use `v-for`?         | To render lists by repeating elements for array items.            |
| 5. Why use `:key`?          | To give Vue a unique identity for each rendered list item.        |
| 6. What does `filter()` do? | Returns a new array containing elements that satisfy a condition. |

# Additional real-time interview coding questions

These are important variations of what we learned.

## Question 1: Find employees earning more than ₹35,000.

```
const highSalaryEmployees = employees.filter(
  employee => employee.salary > 35000
);

console.log(highSalaryEmployees)
```

## Question 2: Find an employee with ID 103.

```
const employee = employees.find(
  employee => employee.id === 103
);

console.log(employee)
```

Difference:

- `filter()` returns an array.
- `find()` returns the first matching element or `undefined`.

## Question 3: Get only employee names.

```
const employeeNames = employees.map(
  employee => employee.name
);

console.log(employeeNames)
```

Output:

```
["Rahul", "Priya", "Arjun", "Sneha"]
```

Difference:

- `map()` transforms every element.
- `filter()` selects matching elements.
- `find()` returns the first matching element.

These three methods are essential for frontend development and coding interviews.


# Vue 3 Reactivity and `ref()`

Goal: Understand how Vue updates the screen when data changes.

## 1. First, understand the problem

Suppose you have an employee application.

Initially, the employee count is 5.

When you add a new employee, the count should become 6 automatically.

How does Vue know that the data changed?

This is where reactivity comes in.

## 2. Normal JavaScript variable vs Vue `ref()`

First, consider normal JavaScript:

```
let count = 5;

count = 6;

console.log(count);
```

Output:

```
6
```

The variable changes successfully.

But Vue doesn't automatically track this ordinary variable and update the screen when it changes.

Now let's use Vue's `ref()`.

```
<template>
  <h1>Employee Count: {{ count }}</h1>

  <button @click="count++">
    Add Employee
  </button>
</template>

<script setup>
import { ref } from "vue";

const count = ref(5);
</script>
```

When you click the button:

- Initially, count is 5.
- First click, count becomes 6.
- Second click, count becomes 7.
- Vue automatically updates the displayed value.

Try it: Employee counter

Employee count

# 5

Remove   Add employee

This is a demonstration of the expected counter behaviour.

## 3. What exactly is `ref()`?

`ref()` is a Vue function that creates reactive data.

Syntax:

```
import { ref } from "vue";

const variableName = ref(initialValue);
```

Example:

```
const employeeName = ref("Rahul");
const salary = ref(35000);
const isActive = ref(true);
```

Important: In JavaScript, access or modify a ref's value using `.value`.

```
console.log(employeeName.value);

employeeName.value = "Priya";

salary.value = 40000;
```

But inside the Vue template, you don't need `.value`.

```
<template>
  <h2>{{ employeeName }}</h2>
  <p>{{ salary }}</p>
</template>
```

Vue automatically unwraps refs in templates.

## 4. Real company example: Employee status

Imagine your manager asks:

"Add a button to activate or deactivate an employee."

We can implement it using `ref()`.

```
<template>
  <div>
    <h2>Employee: Rahul</h2>

    <p>Status: {{ isActive ? "Active" : "Inactive" }}</p>

    <button @click="toggleStatus">
      Change Status
    </button>
  </div>
</template>

<script setup>
import { ref } from "vue";

const isActive = ref(true);

function toggleStatus() {
  isActive.value = !isActive.value;
}
</script>
```

Understand this line:

```
isActive.value = !isActive.value;
```

- If the value is `true`, it changes to `false`.
- If the value is `false`, it changes to `true`.

This is called toggling.

## 5. Interview questions

Q1. What is reactivity in Vue?

Reactivity means Vue tracks changes in reactive data and updates the relevant parts of the user interface automatically.

Q2. What is `ref()`?

`ref()` creates a reactive reference to a value in Vue 3.

Q3. Why do we use `.value`?

We use `.value` in JavaScript to access or modify the value stored inside a ref.

Q4. Do we need `.value` inside templates?

No. Vue automatically unwraps refs in templates.

Q5. What happens when a ref value changes?

Vue tracks the change and updates the relevant UI.

## 6. JavaScript interview coding

Question: Toggle the employee status.

```
let isActive = true;

isActive = !isActive;

console.log(isActive);
```

Output:

```
false
```

Follow-up: What will happen after executing the same statement again?

Answer: It becomes `true`.

# Assignments

Task 1: Counter application

- Start with count = 0.
- Add button.
- Decrease button.
- Reset button.
- Display the current count.

Task 2: Employee salary

- Create a reactive salary using `ref()`.
- Initial salary: ₹30,000.
- Add ₹5,000 button.
- Deduct ₹2,000 button.
- Display the updated salary.

Task 3: Employee status

- Create an employee named Rahul.
- Initial status: Active.
- Add a button to toggle between Active and Inactive.

Task 4: Interview questions

1. What is reactivity?
2. Difference between normal variable and `ref()`?
3. Why do we use `.value`?
4. Why does Vue update the screen automatically?
5. What does `!isActive.value` mean?

# Try it & Assignments Answers

# Try it: Employee counter

This is the Vue 3 implementation using `ref()`.

Replace your `App.vue` with:

```
<template>
  <div>
    <h1>Employee Counter</h1>

    <h2>Employee Count: {{ count }}</h2>

    <button @click="addEmployee">Add Employee</button>

    <button @click="removeEmployee">Remove Employee</button>

    <button @click="resetCount">Reset</button>
  </div>
</template>

<script setup>
import { ref } from "vue";

const count = ref(5);

function addEmployee() {
  count.value++;
}

function removeEmployee() {
  if (count.value > 0) {
    count.value--;
  }
}

function resetCount() {
  count.value = 5;
}
</script>
```

Explanation:

- `ref(5)` initializes the counter to 5.
- `count.value++` increases the count.
- `count.value--` decreases the count.
- `count.value = 5` resets it.
- Vue automatically updates the displayed count.


## Task 1. Counter application

Requirements:

- Start at 0.
- Add, decrease and reset buttons.

```
<template>
  <div>
    <h1>Counter Application</h1>

    <h2>Count: {{ count }}</h2>

    <button @click="increaseCount">Increase</button>

    <button @click="decreaseCount">Decrease</button>

    <button @click="resetCount">Reset</button>
  </div>
</template>

<script setup>
import { ref } from "vue";

const count = ref(0);

function increaseCount() {
  count.value++;
}

function decreaseCount() {
  count.value--;
}

function resetCount() {
  count.value = 0;
}
</script>
```

Important:

The `@click` directive listens for a button click.

For example:

```
<button @click="increaseCount">Increase</button>
```

When the user clicks the button, Vue executes `increaseCount()`.

## Task 2. Employee salary application

Requirements:

- Initial salary: ₹30,000.
- Increase by ₹5,000.
- Decrease by ₹2,000.

```
<template>
  <div>
    <h1>Employee Salary Management</h1>

    <h2>Employee: Rahul</h2>

    <h2>Salary: ₹{{ salary }}</h2>

    <button @click="increaseSalary">
      Increase Salary
    </button>

    <button @click="decreaseSalary">
      Deduct Salary
    </button>
  </div>
</template>

<script setup>
import { ref } from "vue";

const salary = ref(30000);

function increaseSalary() {
  salary.value += 5000;
}

function decreaseSalary() {
  if (salary.value >= 2000) {
    salary.value -= 2000;
  }
}
</script>
```

Example:

| Action   | Salary  |
| -------- | ------- |
| Initial  | ₹30,000 |
| Increase | ₹35,000 |
| Increase | ₹40,000 |
| Deduct   | ₹38,000 |
| Deduct   | ₹36,000 |

Why did we use this condition?

```
if (salary.value >= 2000)
```

It prevents the salary from becoming negative.

## Task 3. Employee status application

Requirements:

- Employee: Rahul.
- Initial status: Active.
- Toggle between Active and Inactive.

```
<template>
  <div>
    <h1>Employee Status Management</h1>

    <h2>Employee: Rahul</h2>

    <h3>
      Status: {{ isActive ? "Active" : "Inactive" }}
    </h3>

    <button @click="toggleStatus">
      Change Status
    </button>
  </div>
</template>

<script setup>
import { ref } from "vue";

const isActive = ref(true);

function toggleStatus() {
  isActive.value = !isActive.value;
}
</script>
```

Understand this carefully:

```
isActive.value = !isActive.value;
```

| Existing value | New value |
| -------------- | --------- |
| true           | false     |
| false          | true      |

The `!` operator reverses a Boolean value.

## Task 4. Interview answers

1\. What is reactivity?

Reactivity means Vue tracks changes in data and automatically updates the relevant user interface.

2\. Difference between normal variable and `ref()`?

A normal JavaScript variable is not automatically tracked by Vue. A `ref()` creates reactive data that Vue tracks.

3\. Why do we use `.value`?

We use `.value` in JavaScript to read or update the value inside a ref.

4\. Why does Vue update the screen automatically?

Vue tracks reactive dependencies. When a tracked value changes, Vue schedules the necessary UI update.

5\. What does `!isActive.value` mean?

It reverses the Boolean value. True becomes false, and false becomes true.

# Additional interview coding practice

These questions help you understand the concepts beyond the basic examples.

## Question 1: What is the output?

```
let count = 10;

count++;
count += 5;
count--;

console.log(count);
```

Answer: `15`

Calculation: 10 → 11 → 16 → 15.

## Question 2: What is the output?

```
let isActive = true;

isActive = !isActive;
isActive = !isActive;

console.log(isActive);
```

Answer: `true`

## Question 3: Find the mistake

```
<script setup>
import { ref } from "vue";

const count = ref(0);

function increaseCount() {
  count++;
}
</script>
```

Mistake: We used `count++` instead of `count.value++`.

Correct code:

```
function increaseCount() {
  count.value++;
}
```


## The Golden Rule Checklist for <script>

• Was it born from a ref() or computed()?
  Yes? Use .value (e.g., employees.value, selectedDepartment.value).

• Was it born inside a function parenthesis ( ... ) => as a temporary placeholder?
  No? Do NOT use .value (e.g., employee, total).

Inside <<script> use .value AND inside <template> use {{}}


# Understand the code inside computed()

## First, understand the problem

Suppose your Employee Management System has four employees.

```
const employees = [
  { name: "Rahul", salary: 40000 },
  { name: "Priya", salary: 35000 },
  { name: "Arun", salary: 50000 },
  { name: "Sneha", salary: 45000 }
];
```

Your manager asks:

"Calculate the total salary of all employees."

Before writing code, think about what you need to do.

1. Take Rahul's salary, 40000.
2. Add Priya's salary, 35000.
3. Add Arun's salary, 50000.
4. Add Sneha's salary, 45000.

Result: ₹1,70,000.

This is a calculation based on existing employee data.

In Vue, we use `computed()` to create a value based on other reactive values.

## Understand the computed() structure

Look at this code:

```
const totalSalary = computed(() => {
  return 170000;
});
```

Let's break it down.

Part 1

```
const totalSalary =
```

We are creating a variable named `totalSalary`.

Part 2

```
computed(
```

We are telling Vue to create a computed property.

Part 3

```
() =>
```

This is an arrow function. It gives Vue a function containing the calculation.

Part 4

```
{
  return 170000;
}
```

This function returns the calculated value.

Final result

```
});
```

This closes the function and the `computed()` call.

For now, remember this pattern:

```
const variableName = computed(() => {
  return calculatedValue;
});
```

Don't worry about employee arrays yet. First, understand the structure.

## What does return mean?

Consider this normal JavaScript function:

```
function getSalary() {
  return 40000;
}

const salary = getSalary();

console.log(salary);
```

Output:

```
40000
```

What happened?

- `getSalary()` runs the function.
- `return 40000` sends the value back.
- The returned value gets stored in `salary`.

Without `return`:

```
function getSalary() {
  40000;
}

const salary = getSalary();

console.log(salary);
```

Output:

```
undefined
```

Why?

Because the function did not return anything.

A function without an explicit return value returns `undefined`.

This matters inside computed properties because Vue needs the function to return the value you want to calculate.

## What are curly braces `{ }` doing?

Look at:

```
const getSalary = () => {
  return 40000;
};
```

Here:

- `()` holds the function parameters.
- `=>` represents an arrow function.
- `{ }` holds the function body.
- `return` sends the result back.

Compare these two functions:

```
const getSalary = () => {
  return 40000;
};
```

And:

```
const getSalary = () => 40000;
```

Both return `40000`.

When you use curly braces in an arrow function, you need `return` to return a value.

When you omit curly braces and write an expression directly, JavaScript returns that expression automatically.

This difference is important.

## Now put computed() and return together

Let's calculate a fixed value first.

```
import { computed } from "vue";

const totalSalary = computed(() => {
  return 40000 + 35000;
});
```

The calculation is:

```
40000 + 35000 = 75000
```

So `totalSalary` contains the computed result, ₹75,000.

But we don't want to hardcode salary values. We want to calculate them from employee data.

Before doing that, let's understand the array methods.

# Understand filter(), reduce(), and length

These three are different. Don't mix them up.

## What is filter()?

Suppose you have these salaries:

```
const salaries = [40000, 35000, 50000, 45000];
```

Your requirement:

"Find salaries greater than 40000."

Think about the condition:

```
salary > 40000
```

Now use `filter()`:

```
const result = salaries.filter((salary) => {
  return salary > 40000;
});

console.log(result);
```

Output:

```
[50000, 45000]
```

What did `filter()` do?

- It checked each salary.
- It kept the values satisfying the condition.
- It returned a new array containing those values.

How filter() checks each value

## 40,000

Reject

## 35,000

Reject

## 50,000

Keep

## 45,000

Keep

New array: `[50000, 45000]`

The important point:

`filter()` returns an array. It does not return just one matching value.

Now apply it to employees:

```
const employees = [
  { name: "Rahul", department: "IT" },
  { name: "Priya", department: "HR" },
  { name: "Arun", department: "IT" }
];

const itEmployees = employees.filter((employee) => {
  return employee.department === "IT";
});
```

Output:

```
[
  { name: "Rahul", department: "IT" },
  { name: "Arun", department: "IT" }
]
```

Here, `employee` represents one employee at a time.

## What is reduce()?

Now consider the same salary array:

```
const salaries = [40000, 35000, 50000, 45000];
```

Your requirement:

"Calculate the total salary."

We need to add all the numbers.

We could write a loop:

```
let total = 0;

for (let salary of salaries) {
  total = total + salary;
}

console.log(total);
```

Output:

```
170000
```

`reduce()` does the same kind of calculation.

```
const total = salaries.reduce((sum, salary) => {
  return sum + salary;
}, 0);

console.log(total);
```

Output:

```
170000
```

Understand each part:

| Code           | Meaning                               |
| -------------- | ------------------------------------- |
| `reduce()`     | Combines array values into one result |
| `sum`          | Running total                         |
| `salary`       | Current array value                   |
| `sum + salary` | Adds the current salary               |
| `0`            | Starting value of the total           |

Let's follow the calculation:

How reduce() calculates the total

| Starting total    | 0        |
| ----------------- | -------- |
| 0 + 40,000        | 40,000   |
| 40,000 + 35,000   | 75,000   |
| 75,000 + 50,000   | 1,25,000 |
| 1,25,000 + 45,000 | 1,70,000 |

Final total

# ₹1,70,000

The important point:

- `filter()` returns an array.
- `reduce()` returns one final value in this example.

## What is length?

`length` tells you how many items are in an array.

```
const employees = ["Rahul", "Priya", "Arun", "Sneha"];

console.log(employees.length);
```

Output:

```
4
```

You can also use it after `filter()`:

```
const itEmployees = employeesList.filter((employee) => {
  return employee.department === "IT";
});

console.log(itEmployees.length);
```

If two employees belong to IT, the output is `2`.

This is how we counted IT employees earlier.

Remember:

```
employees.length
```

Counts all employees.

```
itEmployees.length
```

Counts only the employees in the filtered array.

## Compare the three methods

| Method     | What it does                 | Result    |
| ---------- | ---------------------------- | --------- |
| `filter()` | Selects matching items       | New array |
| `reduce()` | Combines items into a result | One value |
| `length`   | Counts items                 | Number    |

# Understand includes() and toLowerCase()

## What is includes()?

Suppose the employee's name is Rahul.

```
const name = "Rahul";

console.log(name.includes("Rah"));
```

Output:

```
true
```

Why?

Because `"Rah"` exists inside `"Rahul"`.

Now:

```
console.log(name.includes("Pri"));
```

Output:

```
false
```

Because `"Pri"` does not exist inside `"Rahul"`.

So `includes()` checks whether one piece of text exists inside another.

It returns either:

- `true`, if it finds a match.
- `false`, if it doesn't find a match.

## What is toLowerCase()?

Look at this:

```
const name = "RAHUL";

console.log(name.toLowerCase());
```

Output:

```
rahul
```

It converts all letters to lowercase.

Why do we need this in employee search?

Consider:

```
const name = "Rahul";

console.log(name.includes("rah"));
```

Output:

```
false
```

JavaScript's normal string comparison is case-sensitive.

`"Rah"` and `"rah"` are treated as different text.

We solve this by converting both strings to lowercase:

```
const name = "Rahul";
const searchText = "RAH";

console.log(
  name.toLowerCase().includes(searchText.toLowerCase())
);
```

Output:

```
true
```

Let's break it down:

```
name.toLowerCase()
```

Produces `"rahul"`.

```
searchText.toLowerCase()
```

Produces `"rah"`.

Then:

```
"rahul".includes("rah")
```

Produces `true`.

## Put search methods together with filter()

Here is our employee list:

```
const employees = [
  { name: "Rahul", department: "IT" },
  { name: "Priya", department: "HR" },
  { name: "Arun", department: "IT" },
  { name: "Sneha", department: "Finance" }
];
```

We want to search employees by name.

```
const searchText = "rah";

const result = employees.filter((employee) => {
  return employee.name
    .toLowerCase()
    .includes(searchText.toLowerCase());
});

console.log(result);
```

Output:

```
[
  { name: "Rahul", department: "IT" }
]
```

Understand the process:

1. `filter()` checks each employee.
2. `employee.name` gets the employee's name.
3. `toLowerCase()` converts the name to lowercase.
4. `includes()` checks whether the search text exists.
5. `filter()` keeps employees who match.


# How ref(), computed(), v-model, and template work together

Let's understand it through one real requirement.

Requirement:

"Add a search box. When the user types an employee name, display matching employees automatically."

There are four pieces involved.

## First, ref() stores the data

```
const searchText = ref("");
```

This creates a reactive variable.

Initially, its value is an empty string.

When the user types `rah`, its value becomes `"rah"`.

## Second, v-model connects the input to ref()

```
<input v-model="searchText" placeholder="Search employee" />
```

What does `v-model` do?

It connects the input field to `searchText`.

- When the user types, `searchText` changes.
- When `searchText` changes programmatically, the input reflects the new value.

For a text input, `v-model` handles both directions of this connection.

## Third, computed() filters the employees

```
const searchedEmployees = computed(() => {
  return employees.value.filter((employee) => {
    return employee.name
      .toLowerCase()
      .includes(searchText.value.toLowerCase());
  });
});
```

Notice two reactive values here:

- `employees.value`
- `searchText.value`

Vue tracks these dependencies.

When the search text changes, Vue knows the computed result needs to be updated.

## Fourth, the template displays the result

```
<div v-for="employee in searchedEmployees" :key="employee.id">
  {{ employee.name }}
</div>
```

`v-for` loops through the filtered employee array.

It displays each matching employee.

## Follow the complete flow

User types "rah"

Search input

v-model

Updates searchText in ref()

computed()

Filters employees using the new search text

v-for in the template

Displays the matching employee

One key distinction:

- `ref()` stores the input value.
- `v-model` connects the input and the reactive variable.
- `computed()` derives the filtered list.
- The template displays the result.


# Understand .value

You might have noticed this difference in our examples.

Normal JavaScript array:

```
const employees = [];

employees.filter(...);
```

Vue reactive array using `ref()`:

```
const employees = ref([]);

employees.value.filter(...);
```

Why `.value`?

Because `ref()` wraps your original value inside a Vue ref object.

For example:

```
const salary = ref(40000);
```

To access its value inside JavaScript:

```
console.log(salary.value);
```

Output:

```
40000
```

The same applies to arrays:

```
const employees = ref([
  { name: "Rahul", salary: 40000 }
]);
```

To access the array in JavaScript:

```
employees.value
```

To filter it:

```
employees.value.filter(...)
```

But inside the Vue template, Vue automatically unwraps refs in common template expressions.

So this works:

```
<p>{{ salary }}</p>
```

You don't need `salary.value` in the template.


## What is a computed property?

Suppose our Employee Management System has these employees:

```
const employees = ref([
  { id: 1, name: "Rahul", department: "IT", salary: 40000 },
  { id: 2, name: "Priya", department: "HR", salary: 35000 },
  { id: 3, name: "Arun", department: "IT", salary: 50000 },
  { id: 4, name: "Sneha", department: "Finance", salary: 45000 }
]);
```

Your manager asks you:

"Display the total salary of all employees."

We need to calculate:

```
40000 + 35000 + 50000 + 45000
```

Result:

```
170000
```

We might write:

```
let totalSalary = 0;

for (let employee of employees.value) {
  totalSalary += employee.salary;
}
```

This works, but there is a problem.

What happens when an employee's salary changes or a new employee joins?

We need to calculate the total again manually.

Vue provides `computed()` to solve this problem.

## Understanding computed()

A computed property automatically recalculates its result when one of its reactive dependencies changes.

Syntax:

```
import { ref, computed } from "vue";

const result = computed(() => {
  // Calculation
});
```

Let's calculate total salary.

```
const totalSalary = computed(() => {
  return employees.value.reduce((total, employee) => {
    return total + employee.salary;
  }, 0);
});
```

Let's understand this code.

| Code              | Meaning                                  |
| ----------------- | ---------------------------------------- |
| `computed()`      | Creates a computed property              |
| `employees.value` | Accesses the employee array              |
| `reduce()`        | Calculates one final value from an array |
| `total`           | Running total                            |
| `employee.salary` | Current employee's salary                |
| `0`               | Initial total                            |

Result:

```
Total Salary: ₹170000
```

If an employee's salary changes, Vue automatically recalculates the total.

You do not need to manually calculate it again.

## Your first complete Vue example

Open your project's `src/App.vue`.

Replace its contents with this:

```

<script setup>
import { ref, computed } from "vue";

const employees = ref([
  { id: 1, name: "Rahul", department: "IT", salary: 40000 },
  { id: 2, name: "Priya", department: "HR", salary: 35000 },
  { id: 3, name: "Arun", department: "IT", salary: 50000 },
  { id: 4, name: "Sneha", department: "Finance", salary: 45000 }
]);

const totalSalary = computed(() => {
  return employees.value.reduce((total, employee) => {
    return total + employee.salary;
  }, 0);
});
</script>

<template>
  <h2>Employee Management System</h2>

  <h3>Total Employees: {{ employees.length }}</h3>
  <h3>Total Salary: ₹{{ totalSalary }}</h3>

  <div v-for="employee in employees" :key="employee.id">
    <p>
      {{ employee.name }} |
      {{ employee.department }} |
      ₹{{ employee.salary }}
    </p>
  </div>
</template>

```

Expected output:

## Employee Management System

# ₹1,70,000

Total salary · 4 employees

| Employee | Department | Salary  |
| -------- | ---------- | ------- |
| Rahul    | IT         | ₹40,000 |
| Priya    | HR         | ₹35,000 |
| Arun     | IT         | ₹50,000 |
| Sneha    | Finance    | ₹45,000 |

Important: In JavaScript, use `totalSalary.value` if you need to access the computed result. In the Vue template, Vue automatically unwraps it, so `{{ totalSalary }}` works.

## Difference between ref() and computed()

This is an important interview question.

| ref()                          | computed()                  |
| ------------------------------ | --------------------------- |
| Stores a reactive value        | Calculates a reactive value |
| You assign or update its value | Vue calculates its value    |
| Used for original data         | Used for derived data       |
| Example: employee salary       | Example: total salary       |

Example:

```
const salary = ref(40000);

const annualSalary = computed(() => {
  return salary.value * 12;
});
```

Here:

- `salary` stores ₹40,000.
- `annualSalary` calculates ₹4,80,000.
- If `salary` changes to ₹50,000, `annualSalary` automatically becomes ₹6,00,000.

You should use `ref()` for data you want to store and update.

Use `computed()` for values you want to derive from other reactive data.

## Dynamic employee filtering

Now let's use computed properties in a real company requirement.

Imagine your manager gives you this ticket:

"Add a department filter to the employee dashboard. When the user selects IT, display only IT employees."

First, create a reactive filter:

```
const selectedDepartment = ref("All");
```

Then create a computed property:

```
const filteredEmployees = computed(() => {
  if (selectedDepartment.value === "All") {
    return employees.value;
  }

  return employees.value.filter((employee) => {
    return employee.department === selectedDepartment.value;
  });
});
```

What happens here?

- If the selected department is `All`, return every employee.
- If the selected department is `IT`, return only IT employees.
- If the selected department is `HR`, return only HR employees.

Now add this to your template:

```
<select v-model="selectedDepartment">
  <option value="All">All Departments</option>
  <option value="IT">IT</option>
  <option value="HR">HR</option>
  <option value="Finance">Finance</option>
</select>

<div v-for="employee in filteredEmployees" :key="employee.id">
  {{ employee.name }} - {{ employee.department }}
</div>
```

Notice something important:

`v-model` updates `selectedDepartment`.

`computed()` detects the change and recalculates `filteredEmployees`.

Vue updates the displayed list automatically.

## Complete working example

```

<script setup>
import { ref, computed } from "vue";

const employees = ref([
  { id: 1, name: "Rahul", department: "IT", salary: 40000 },
  { id: 2, name: "Priya", department: "HR", salary: 35000 },
  { id: 3, name: "Arun", department: "IT", salary: 50000 },
  { id: 4, name: "Sneha", department: "Finance", salary: 45000 }
]);

const selectedDepartment = ref("All");

const filteredEmployees = computed(() => {
  if (selectedDepartment.value === "All") {
    return employees.value;
  }

  return employees.value.filter((employee) => {
    return employee.department === selectedDepartment.value;
  });
});

const totalSalary = computed(() => {
  return employees.value.reduce((total, employee) => {
    return total + employee.salary;
  }, 0);
});
</script>

<template>
  <h2>Employee Management System</h2>

  <h3>Total Salary: ₹{{ totalSalary }}</h3>

  <label>Filter by Department:</label>

  <select v-model="selectedDepartment">
    <option value="All">All Departments</option>
    <option value="IT">IT</option>
    <option value="HR">HR</option>
    <option value="Finance">Finance</option>
  </select>

  <h3>Employee List</h3>

  <p v-if="filteredEmployees.length === 0">
    No employees found.
  </p>

  <div
    v-for="employee in filteredEmployees"
    :key="employee.id"
  >
    {{ employee.name }} |
    {{ employee.department }} |
    ₹{{ employee.salary }}
  </div>
</template>

```

## Try the department filter

Employee dashboard

Choose a department to see how computed filtering behaves.

All Departments

Employees shown

# 4

Rahul

IT · ₹40,000

Priya

HR · ₹35,000

Arun

IT · ₹50,000

Sneha

Finance · ₹45,000

## Interview questions

1. What is a computed property in Vue?

Answer: A computed property derives a value from reactive data. Vue automatically recalculates it when its dependencies change.

2. Why do we use computed()?

Answer: To calculate derived values efficiently and avoid repeating the same calculation in templates or methods.

3. What is the difference between computed() and methods?

Answer:

- Computed properties cache their results until their reactive dependencies change.
- Methods execute whenever they are called.

4. Does computed() automatically update the UI?

Answer: Yes. When a dependency changes, Vue recalculates the computed value and updates the UI where it is used.

5. Can we modify a computed property directly?

Answer: A computed property created with the getter-only syntax is read-only. Vue also supports writable computed properties with a getter and setter.

## Practice tasks

Complete these using your Employee Management System.

Task 1: Calculate the number of employees in the IT department using `computed()`.

Task 2: Calculate the average salary of all employees.

Task 3: Add a salary filter. Display only employees whose salary is greater than ₹40,000.

Task 4: Add a search box. Search employees by name. The list should update as the user types.

Task 5: Create a dashboard with:

- Total employees
- Total salary
- Average salary
- IT department employee count

## JavaScript interview practice

Understand this array method because we used it in today's lesson.

```
const salaries = [40000, 35000, 50000, 45000];

const total = salaries.reduce((sum, salary) => {
  return sum + salary;
}, 0);

console.log(total);
```

Output:

```
170000
```

Question: Why does `reduce()` return one value while `filter()` returns an array?

Answer:

- `reduce()` combines array elements into one final result.
- `filter()` returns a new array containing elements that satisfy a condition.

# Practice Task Answers

## Task 1. Count IT department employees

Requirement: Display the number of employees working in the IT department.

```
const itEmployeeCount = computed(() => {
  return employees.value.filter((employee) => {
    return employee.department === "IT";
  }).length;
});
```

Explanation:

- `filter()` selects employees whose department is IT.
- `.length` counts the selected employees.
- `computed()` recalculates the count when employee data changes.

Expected result: 2 IT employees.

## Task 2. Calculate average salary

Requirement: Calculate the average salary of all employees.

```
const averageSalary = computed(() => {
  if (employees.value.length === 0) {
    return 0;
  }

  const total = employees.value.reduce((sum, employee) => {
    return sum + employee.salary;
  }, 0);

  return total / employees.value.length;
});
```

Explanation:

- `reduce()` calculates total salary.
- `employees.value.length` gives the employee count.
- Divide total salary by employee count.
- The `if` condition prevents division by zero.

Expected calculation:

```
Total salary = 170000
Employees = 4

Average salary = 170000 / 4
               = 42500
```

## Task 3. Filter employees earning above ₹40,000

Requirement: Display only employees whose salary is greater than ₹40,000.

```
const highSalaryEmployees = computed(() => {
  return employees.value.filter((employee) => {
    return employee.salary > 40000;
  });
});
```

Expected result:

| Employee | Salary  |
| -------- | ------- |
| Arun     | ₹50,000 |
| Sneha    | ₹45,000 |

Notice that Rahul earns exactly ₹40,000. He is excluded because the condition uses `>` and not `>=`.

## Task 4. Search employees by name

Requirement: Add a search box. Update the employee list as the user types.

First, create a reactive search variable:

```
const searchText = ref("");
```

Next, create a computed property:

```
const searchedEmployees = computed(() => {
  return employees.value.filter((employee) => {
    return employee.name
      .toLowerCase()
      .includes(searchText.value.toLowerCase());
  });
});
```

Explanation:

- `toLowerCase()` makes the search case-insensitive.
- `includes()` checks whether the employee name contains the search text.
- `filter()` returns matching employees.
- `computed()` updates the result when the search text changes.

Example:

| Search input | Result             |
| ------------ | ------------------ |
| rah          | Rahul              |
| PRI          | Priya              |
| ar           | Arun               |
| xyz          | No employees found |

## Task 5. Create an employee dashboard

Requirement: Display four dashboard values:

1. Total employees.
2. Total salary.
3. Average salary.
4. IT department employee count.

Here is the complete implementation.

## Complete App.vue

```

<script setup>
import { ref, computed } from "vue";

// Employee data
const employees = ref([
  { id: 1, name: "Rahul", department: "IT", salary: 40000 },
  { id: 2, name: "Priya", department: "HR", salary: 35000 },
  { id: 3, name: "Arun", department: "IT", salary: 50000 },
  { id: 4, name: "Sneha", department: "Finance", salary: 45000 }
]);

// Search input
const searchText = ref("");

// Task 1: IT employee count
const itEmployeeCount = computed(() => {
  return employees.value.filter((employee) => {
    return employee.department === "IT";
  }).length;
});

// Task 2: Total salary
const totalSalary = computed(() => {
  return employees.value.reduce((sum, employee) => {
    return sum + employee.salary;
  }, 0);
});

// Task 2: Average salary
const averageSalary = computed(() => {
  if (employees.value.length === 0) {
    return 0;
  }

  return totalSalary.value / employees.value.length;
});

// Task 3: Employees earning above 40000
const highSalaryEmployees = computed(() => {
  return employees.value.filter((employee) => {
    return employee.salary > 40000;
  });
});

// Task 4: Search employees by name
const searchedEmployees = computed(() => {
  return employees.value.filter((employee) => {
    return employee.name
      .toLowerCase()
      .includes(searchText.value.toLowerCase());
  });
});
</script>

<template>
  <div class="container">
    <h1>Employee Management System</h1>

    <!-- Dashboard -->
    <div class="dashboard">
      <div class="card">
        <h3>Total Employees</h3>
        <h2>{{ employees.length }}</h2>
      </div>

      <div class="card">
        <h3>Total Salary</h3>
        <h2>₹{{ totalSalary.toLocaleString("en-IN") }}</h2>
      </div>

      <div class="card">
        <h3>Average Salary</h3>
        <h2>₹{{ averageSalary.toLocaleString("en-IN") }}</h2>
      </div>

      <div class="card">
        <h3>IT Employees</h3>
        <h2>{{ itEmployeeCount }}</h2>
      </div>
    </div>

    <!-- Search -->
    <h2>Search Employees</h2>

    <input
      type="text"
      v-model="searchText"
      placeholder="Search by employee name"
    />

    <p v-if="searchedEmployees.length === 0">
      No employees found.
    </p>

    <table v-else>
      <thead>
        <tr>
          <th>Name</th>
          <th>Department</th>
          <th>Salary</th>
        </tr>
      </thead>

      <tbody>
        <tr
          v-for="employee in searchedEmployees"
          :key="employee.id"
        >
          <td>{{ employee.name }}</td>
          <td>{{ employee.department }}</td>
          <td>₹{{ employee.salary.toLocaleString("en-IN") }}</td>
        </tr>
      </tbody>
    </table>

    <!-- High Salary Employees -->
    <h2>Employees Earning Above ₹40,000</h2>

    <p v-if="highSalaryEmployees.length === 0">
      No employees found.
    </p>

    <ul v-else>
      <li
        v-for="employee in highSalaryEmployees"
        :key="employee.id"
      >
        {{ employee.name }} - ₹{{ employee.salary }}
      </li>
    </ul>
  </div>
</template>

<style scoped>
.container {
  padding: 20px;
  font-family: Arial, sans-serif;
}

.dashboard {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 15px;
  margin-bottom: 25px;
}

.card {
  padding: 15px;
  background: #f0f0f0;
  border-radius: 8px;
}

input {
  padding: 10px;
  width: 100%;
  max-width: 350px;
  margin-bottom: 15px;
}

table {
  width: 100%;
  border-collapse: collapse;
}

th, td {
  border: 1px solid #ccc;
  padding: 10px;
  text-align: left;
}

@media (max-width: 500px) {
  .dashboard {
    grid-template-columns: 1fr;
  }
}
</style>

```

## Expected dashboard output

## Employee Management System

Total Employees

# 4

Total Salary

# ₹1,70,000

Average Salary

# ₹42,500

IT Employees

# 2

## Important interview concepts

| Concept         | Remember this                                   |
| --------------- | ----------------------------------------------- |
| `computed()`    | Calculates values from reactive data            |
| `filter()`      | Returns matching array elements                 |
| `reduce()`      | Combines array elements into one result         |
| `includes()`    | Checks whether a string contains another string |
| `toLowerCase()` | Converts text to lowercase                      |
| `v-model`       | Creates two-way binding between input and state |
| `.length`       | Returns the number of array elements            |


# Watchers in Vue 3
## What is a watcher?

First, remember what we learned in the earlier sessions

You created a search box:

```
const searchText = ref("");
```

When the user types a name, the employee list updates.

Now imagine your manager gives you another requirement:

"When the user searches for an employee, display a message showing what they searched for."

For example:

- User types `Rahul`.
- Display: `You searched for Rahul`.
- User changes it to `Priya`.
- Display: `You searched for Priya`.

How do we detect changes to `searchText`?

This is where `watch()` comes in.

A watcher observes a reactive value and runs a function when that value changes.

Think of it this way:

- `ref()` stores data.
- `computed()` calculates a value.
- `watch()` performs an action when data changes.

## Understanding watch()

Syntax:

```
import { ref, watch } from "vue";

const searchText = ref("");

watch(searchText, (newValue, oldValue) => {
  console.log("New value:", newValue);
  console.log("Old value:", oldValue);
});
```

Let's understand each part.

| Code              | Meaning                             |
| ----------------- | ----------------------------------- |
| `watch()`         | Starts watching a reactive value    |
| `searchText`      | The value being watched             |
| `newValue`        | The updated value                   |
| `oldValue`        | The previous value                  |
| Callback function | Runs when the watched value changes |

Example:

Initially:

```
const searchText = ref("");
```

The user types `Rahul`.

Output:

```
New value: Rahul
Old value:
```

Then the user changes it to `Priya`.

Output:

```
New value: Priya
Old value: Rahul
```

Important: By default, `watch()` does not run immediately when it is created. It runs when the watched value changes.

## Your first complete watch() example

Open `src/App.vue` and try this:

```

<script setup>
import { ref, watch } from "vue";

const searchText = ref("");

const message = ref("Start typing an employee name");

watch(searchText, (newValue, oldValue) => {
  if (newValue.trim() === "") {
    message.value = "Search field is empty";
  } else {
    message.value = `You searched for ${newValue}`;
  }

  console.log("New value:", newValue);
  console.log("Old value:", oldValue);
});
</script>

<template>
  <h2>Employee Search</h2>

  <input
    v-model="searchText"
    placeholder="Enter employee name"
  />

  <p>{{ message }}</p>
</template>

```

Try typing `Rahul`, then change it to `Priya`.

The message changes whenever the search value changes.

What happened?

1. `v-model` updates `searchText`.
2. `watch()` detects the change.
3. The callback executes.
4. `message.value` updates.
5. Vue refreshes the displayed message.

## Practical company example: API calls

Imagine you are working on an employee dashboard.

Your manager gives you this ticket:

"When the user selects a department, fetch employees belonging to that department from the backend."

For example:

- User selects IT.
- Frontend requests IT employees from the backend.
- Backend returns IT employee records.
- Frontend displays the result.

You can use `watch()` to detect the department change and trigger the API request.

Example:

```
import { ref, watch } from "vue";

const selectedDepartment = ref("All");

watch(selectedDepartment, async (newDepartment) => {
  const response = await fetch(
    `/api/employees?department=${newDepartment}`
  );

  const data = await response.json();

  console.log(data);
});
```

Explanation:

- `selectedDepartment` stores the selected department.
- `watch()` detects changes.
- `async` allows the callback to wait for an API response.
- `fetch()` sends an HTTP request.
- `response.json()` converts the response into JavaScript data.

Note: This is an example of the frontend logic. The `/api/employees` endpoint must exist on your backend for the request to work.

This pattern is common in real projects.

##  Watch with immediate option

Remember, `watch()` normally runs only after a change.

But sometimes you need it to run immediately when the component starts.

Example:

```
watch(
  searchText,
  (newValue, oldValue) => {
    console.log("Search value:", newValue);
  },
  { immediate: true }
);
```

What does `immediate: true` do?

It executes the watcher once immediately when it is registered.

This is useful when you need an initial action, such as loading data when a component opens.

##  Watch with deep option

Consider this employee object:

```
const employee = ref({
  name: "Rahul",
  salary: 40000
});
```

Now you change only the salary:

```
employee.value.salary = 50000;
```

What if you want to watch changes inside the employee object?

Use the `deep` option:

```
watch(
  employee,
  (newValue, oldValue) => {
    console.log("Employee details changed");
  },
  { deep: true }
);
```

`deep: true` tells Vue to watch nested changes inside the object.

Important: With deep watching, `newValue` and `oldValue` often refer to the same object when only a nested property changes. Do not expect two separate snapshots.

## What is watchEffect()?

Now let's learn the second type of watcher.

With `watch()`, you explicitly tell Vue which value to observe.

With `watchEffect()`, Vue automatically detects the reactive values used inside the function.

Syntax:

```
import { ref, watchEffect } from "vue";

const employeeName = ref("Rahul");

watchEffect(() => {
  console.log("Employee:", employeeName.value);
});
```

What happens?

1. `watchEffect()` runs immediately.
2. It reads `employeeName.value`.
3. Vue tracks that reactive dependency.
4. When `employeeName` changes, the function runs again.

You do not need to specify `employeeName` separately.

## Complete watchEffect() example

```

<script setup>
import { ref, watchEffect } from "vue";

const employeeName = ref("Rahul");
const salary = ref(40000);

watchEffect(() => {
  console.log("Employee:", employeeName.value);
  console.log("Salary:", salary.value);
});
</script>

<template>
  <h2>Employee Details</h2>

  <label>Employee Name</label>
  <input v-model="employeeName" />

  <label>Salary</label>
  <input v-model.number="salary" type="number" />

  <p>Name: {{ employeeName }}</p>
  <p>Salary: ₹{{ salary }}</p>
</template>

```

When you change either field, `watchEffect()` runs again because it uses both reactive values.

## Difference between watch() and watchEffect()

This is a common Vue interview question.

| `watch()`                      | `watchEffect()`                               |
| ------------------------------ | --------------------------------------------- |
| You specify what to watch      | Vue detects dependencies automatically        |
| Runs after a change by default | Runs immediately                              |
| Provides new and old values    | Does not provide them as callback arguments   |
| Useful for specific changes    | Useful when several dependencies are involved |

Example:

```
// watch()
watch(employeeName, (newValue, oldValue) => {
  console.log(newValue, oldValue);
});

// watchEffect()
watchEffect(() => {
  console.log(employeeName.value);
});
```

## Difference between computed() and watch()

Another important interview question.

| `computed()`                   | `watch()`                            |
| ------------------------------ | ------------------------------------ |
| Calculates and returns a value | Performs an action when data changes |
| Returns a computed ref         | Does not return a derived value      |
| Caches its result              | Runs its callback when triggered     |
| Used for derived data          | Used for side effects                |

Example:

```
// Computed: calculate annual salary
const annualSalary = computed(() => {
  return salary.value * 12;
});

// Watch: perform an action when salary changes
watch(salary, (newSalary) => {
  console.log("Salary updated:", newSalary);
});
```

Use `computed()` to calculate.

Use `watch()` to react with an action.


## Interview questions

Try answering these before looking at the answers.

1. What is a watcher in Vue?
2. What is the difference between `watch()` and `watchEffect()`?
3. Does `watch()` execute immediately by default?
4. What is the purpose of `immediate: true`?
5. What is the purpose of `deep: true`?
6. When should you use `computed()` instead of `watch()`?
7. How do you trigger an API call when a department changes?

Answers:

1. A watcher observes reactive data and executes a callback when the watched data changes.
2. `watch()` tracks explicitly specified sources. `watchEffect()` automatically tracks reactive values accessed inside its function.
3. No. It waits for a change by default.
4. It executes the watcher immediately after registration.
5. It tracks nested changes inside objects.
6. Use `computed()` to derive values. Use `watch()` for side effects such as API requests.
7. Watch the department ref and call the API inside the watcher callback.

## Practice tasks

Use your existing Employee Management System.

Task 1: Watch employee search input.

- When the user types a name, print the new and old values in the console.

Task 2: Watch salary changes.

- Create `salary = ref(30000)`.
- Display the salary.
- Whenever salary changes, display a message: `Salary was updated`.

Task 3: Use `immediate: true`.

- Watch the selected department.
- Display a message when the component starts.
- Display another message whenever the department changes.

Task 4: Use `watchEffect()`.

- Create employee name and salary refs.
- Display both values in the console using `watchEffect()`.

Task 5: Practical company requirement.

- Create a department dropdown.
- Watch the selected department.
- Whenever the user changes the department, display the selected department in the console.


# Practice Tasks Answers

Let's solve each task using your Employee Management System.

## Task 1: Watch employee search input

Requirement:

- Create a search input.
- Watch the search value.
- Print the new and old values in the console.

Solution:

```
<script setup>
import { ref, watch } from "vue";

const searchText = ref("");

watch(searchText, (newValue, oldValue) => {
  console.log("New search:", newValue);
  console.log("Previous search:", oldValue);
});
</script>

<template>
  <h2>Employee Search</h2>

  <input
    v-model="searchText"
    placeholder="Search employee"
  />
</template>
```

Example console output:

When you type Rahul:

```
New search: Rahul
Previous search:
```

When you change Rahul to Priya:

```
New search: Priya
Previous search: Rahul
```

Why does this work?

1. `v-model` updates `searchText`.
2. `watch()` detects the change.
3. Vue passes the updated value as `newValue`.
4. Vue passes the previous value as `oldValue`.

## Task 2: Watch salary changes

Requirement:

- Create salary with an initial value of ₹30,000.
- Display the salary.
- Display a message whenever salary changes.

Solution:

```
<script setup>
import { ref, watch } from "vue";

const salary = ref(30000);
const message = ref("Salary not changed yet");

watch(salary, (newSalary, oldSalary) => {
  message.value = "Salary was updated";

  console.log("Old salary:", oldSalary);
  console.log("New salary:", newSalary);
});
</script>

<template>
  <h2>Employee Salary</h2>

  <h3>Salary: ₹{{ salary }}</h3>

  <button @click="salary += 5000">
    Increase Salary
  </button>

  <button @click="salary -= 2000">
    Decrease Salary
  </button>

  <p>{{ message }}</p>
</template>
```

Example:

Initial salary: ₹30,000

Click Increase Salary:

- New salary: ₹35,000
- Message: Salary was updated.

Click Decrease Salary:

- New salary: ₹33,000
- Message: Salary was updated.

Important:

`salary` is a ref. In the template, Vue automatically unwraps it. Inside JavaScript, use `salary.value` when reading or updating it.

## Task 3: Use immediate: true

Requirement:

- Watch the selected department.
- Display a message when the component starts.
- Display another message whenever the department changes.

Solution:

```
<script setup>
import { ref, watch } from "vue";

const selectedDepartment = ref("IT");

const message = ref("");

watch(
  selectedDepartment,
  (newDepartment, oldDepartment) => {
    if (oldDepartment === undefined) {
      message.value = `Initial department: ${newDepartment}`;
    } else {
      message.value =
        `Department changed from ${oldDepartment} to ${newDepartment}`;
    }
  },
  { immediate: true }
);
</script>

<template>
  <h2>Department Selection</h2>

  <select v-model="selectedDepartment">
    <option value="IT">IT</option>
    <option value="HR">HR</option>
    <option value="Finance">Finance</option>
  </select>

  <p>{{ message }}</p>
</template>
```

Expected behavior:

When the component loads:

```
Initial department: IT
```

When you select HR:

```
Department changed from IT to HR
```

When you select Finance:

```
Department changed from HR to Finance
```

Why use `immediate: true`?

Normally, a watcher waits for a change before running.

With `immediate: true`, Vue runs the watcher once during setup, then runs it again whenever the watched value changes.

## Task 4: Use watchEffect()

Requirement:

- Create employee name and salary refs.
- Display both values in the console using `watchEffect()`.

Solution:

```
<script setup>
import { ref, watchEffect } from "vue";

const employeeName = ref("Rahul");
const salary = ref(30000);

watchEffect(() => {
  console.log("Employee Name:", employeeName.value);
  console.log("Employee Salary:", salary.value);
});
</script>

<template>
  <h2>Employee Details</h2>

  <label>Employee Name:</label>
  <input v-model="employeeName" />

  <label>Salary:</label>
  <input v-model.number="salary" type="number" />

  <p>Name: {{ employeeName }}</p>
  <p>Salary: ₹{{ salary }}</p>
</template>
```

Expected console output when the component starts:

```
Employee Name: Rahul
Employee Salary: 30000
```

When you change the name to Priya:

```
Employee Name: Priya
Employee Salary: 30000
```

When you change salary to ₹40,000:

```
Employee Name: Priya
Employee Salary: 40000
```

Why does it execute automatically?

Vue detects the reactive values accessed inside `watchEffect()`.

Here it tracks:

- `employeeName.value`
- `salary.value`

When either changes, the effect runs again.

## Task 5: Watch department selection

Requirement:

Create a department dropdown. Whenever the user changes the department, display the selected department in the console.

Solution:

```
<script setup>
import { ref, watch } from "vue";

const selectedDepartment = ref("All");

watch(selectedDepartment, (newDepartment, oldDepartment) => {
  console.log("Previous department:", oldDepartment);
  console.log("Selected department:", newDepartment);
});
</script>

<template>
  <h2>Employee Department Filter</h2>

  <select v-model="selectedDepartment">
    <option value="All">All Departments</option>
    <option value="IT">IT</option>
    <option value="HR">HR</option>
    <option value="Finance">Finance</option>
  </select>

  <p>Selected Department: {{ selectedDepartment }}</p>
</template>
```

Example console output:

```
Previous department: All
Selected department: IT

Previous department: IT
Selected department: HR

Previous department: HR
Selected department: Finance
```

This is a common real-world pattern. You can use the same watcher to fetch department-specific employees from an API.

## Important: Compare all three concepts

You have now learned `ref()`, `computed()`, and `watch()`.

| Vue feature     | Purpose                                            | Example              |
| --------------- | -------------------------------------------------- | -------------------- |
| `ref()`         | Store reactive data                                | Employee salary      |
| `computed()`    | Calculate derived data                             | Average salary       |
| `watch()`       | Perform an action when data changes                | Log salary changes   |
| `watchEffect()` | Automatically track dependencies and run an effect | Log employee details |

## Interview coding practice

Try understanding these three scenarios:

1. You need to calculate the total salary whenever employee salaries change. Which feature should you use?

   Answer: `computed()`.
2. You need to call an API whenever the selected department changes. Which feature should you use?

   Answer: `watch()`.
3. You need to run an effect immediately and automatically track every reactive value accessed inside it. Which feature should you use?

   Answer: `watchEffect()`.

# **Conditional Rendering and List Rendering in Vue 3**

## **What is conditional rendering?**

Conditional rendering means displaying something on the screen only when a particular condition is true.

Consider an employee management application.

Your employee list contains:

| Employee | Status   |
| -------- | -------- |
| Rahul    | Active   |
| Priya    | Inactive |
| Arun     | Active   |

Your manager gives you this requirement:

"Display Active for active employees and Inactive for inactive employees."

You don't want to display the same status for everyone.

You need conditions.

Vue provides `v-if`, `v-else-if`, and `v-else` for this purpose.

## **Understanding v-if**

`v-if` displays an element only when its condition is true.

Syntax:

```
<p v-if="condition">
  Content
</p>
```

Example:

```
<script setup>
import { ref } from "vue";

const isEmployeeActive = ref(true);
</script>

<template>
  <p v-if="isEmployeeActive">
    Employee is Active
  </p>
</template>
```

Output:

```
Employee is Active
```

Now change:

```
const isEmployeeActive = ref(false);
```

The paragraph will not appear.

Why?

Because the condition is false.

Vue removes the element from the DOM when `v-if` is false.

DOM means Document Object Model. It represents the elements displayed on your webpage.

## **Understanding v-else**

`v-else` displays content when the preceding `v-if` condition is false.

Example:

```
<script setup>
import { ref } from "vue";

const isEmployeeActive = ref(false);
</script>

<template>
  <p v-if="isEmployeeActive">
    Employee is Active
  </p>

  <p v-else>
    Employee is Inactive
  </p>
</template>
```

Output:

```
Employee is Inactive
```

If you change `isEmployeeActive` to `true`, the output becomes:

```
Employee is Active
```

Important rule:

`v-else` must immediately follow an element with `v-if` or `v-else-if`.

Correct:

```
<p v-if="isActive">Active</p>
<p v-else>Inactive</p>
```

Incorrect:

```
<p v-if="isActive">Active</p>
<h3>Employee Status</h3>
<p v-else>Inactive</p>
```

The second example is incorrect because another element separates `v-if` and `v-else`.

## **Understanding v-else-if**

Sometimes you need more than two conditions.

Consider employee performance:

- Score 90 or above: Excellent
- Score 70 or above: Good
- Score 50 or above: Average
- Below 50: Needs Improvement

Use `v-else-if`.

```
<script setup>
import { ref } from "vue";

const employeeScore = ref(85);
</script>

<template>
  <p v-if="employeeScore >= 90">
    Excellent
  </p>

  <p v-else-if="employeeScore >= 70">
    Good
  </p>

  <p v-else-if="employeeScore >= 50">
    Average
  </p>

  <p v-else>
    Needs Improvement
  </p>
</template>
```

Output:

```
Good
```

Why?

The score is 85.

- Is 85 greater than or equal to 90? No.
- Is 85 greater than or equal to 70? Yes.

So Vue displays `Good` and skips the remaining conditions.

## **Practical employee status example**

Let's display employees with different statuses.

```
<script setup>
import { ref } from "vue";

const employees = ref([
  { id: 1, name: "Rahul", status: "Active" },
  { id: 2, name: "Priya", status: "Inactive" },
  { id: 3, name: "Arun", status: "On Leave" }
]);
</script>

<template>
  <h2>Employee Status</h2>

  <div v-for="employee in employees" :key="employee.id">
    <h3>{{ employee.name }}</h3>

    <p v-if="employee.status === 'Active'">
      Employee is Active
    </p>

    <p v-else-if="employee.status === 'Inactive'">
      Employee is Inactive
    </p>

    <p v-else>
      Employee is On Leave
    </p>
  </div>
</template>
```

Here, Vue checks each employee's status and displays the correct message.

This is useful for:

- Employee status.
- Order status.
- Payment status.
- Approval status.
- User account status.

## **Understanding v-show**

Now let's learn another directive.

`v-show` also displays or hides an element based on a condition.

Example:

```
<script setup>
import { ref } from "vue";

const showMessage = ref(true);
</script>

<template>
  <p v-show="showMessage">
    Welcome to the Employee Dashboard
  </p>
</template>
```

When `showMessage` is true, the paragraph appears.

When it is false, Vue hides the paragraph using CSS `display: none`.

Unlike `v-if`, `v-show` keeps the element in the DOM.

## **Difference between v-if and v-show**

This is an important Vue interview question.

**When v-if is false**

Element removed

The element is not present in the DOM.

DOM

Other page elements

**When v-show is false**

Element remains

The element stays in the DOM but is hidden with CSS.

DOM

Other page elements

Hidden element, display: none

| `v-if`                                         | `v-show`                                |
| ---------------------------------------------- | --------------------------------------- |
| Adds or removes elements from DOM              | Keeps elements in DOM                   |
| Creates and destroys elements as needed        | Toggles CSS display                     |
| Suitable for conditions that change less often | Suitable for frequent show/hide changes |
| Supports `v-else-if` and `v-else`              | Does not support `v-else`               |

Practical examples:

Use `v-if`:

- User has no access to a page.
- Employee record does not exist.
- API returns no data.

Use `v-show`:

- Frequently opening and closing a panel.
- Showing and hiding a help section.
- Toggling a frequently used dashboard section.

## **Understanding v-for**

You already used `v-for` in earlier lessons.

Let's revise it properly.

`v-for` renders a list of elements by iterating through an array.

Example:

```
const employees = ref([
  { id: 1, name: "Rahul" },
  { id: 2, name: "Priya" },
  { id: 3, name: "Arun" }
]);
```

Template:

```
<div v-for="employee in employees" :key="employee.id">
  {{ employee.name }}
</div>
```

Output:

```
Rahul
Priya
Arun
```

Let's understand the syntax:

```
v-for="employee in employees"
```

- `employees` is the array.
- `employee` represents the current item.
- Vue repeats the element for every item in the array.

## **Why is :key important?**

You may remember that we always write:

```
<div v-for="employee in employees" :key="employee.id">
```

Why do we need `:key`?

Imagine your employee list contains:

```
Rahul
Priya
Arun
```

Now you delete Priya.

The list becomes:

```
Rahul
Arun
```

Vue needs a reliable way to identify each employee when updating the list.

The `key` provides a unique identity for each rendered item.

Correct:

```
<div v-for="employee in employees" :key="employee.id">
```

Avoid using the array index as a key when the list can change through insertion, deletion, or reordering.

For example:

```
<div v-for="(employee, index) in employees" :key="index">
```

This might create rendering problems when list items move or get deleted.

Use a stable, unique employee ID instead.

## **Using v-if with v-for**

Suppose your manager asks:

"Display only active employees."

One approach is:

```
<div
  v-for="employee in employees"
  :key="employee.id"
>
  <p v-if="employee.status === 'Active'">
    {{ employee.name }}
  </p>
</div>
```

This works, but Vue still creates the outer container for every employee.

A better approach is to filter the list using `computed()`.

```
const activeEmployees = computed(() => {
  return employees.value.filter((employee) => {
    return employee.status === "Active";
  });
});
```

Then:

```
<div
  v-for="employee in activeEmployees"
  :key="employee.id"
>
  {{ employee.name }}
</div>
```

This is cleaner.

Important interview point: Avoid putting `v-if` and `v-for` on the same element. In Vue 3, `v-if` takes precedence, so the loop variable is not available to the condition on that same element.

## **Complete Employee Management System example**

Let's combine today's concepts.

Requirements:

- Display all employees.
- Show employee status.
- Display an Active Employees section.
- Show a message when no employees exist.
- Add a button to show or hide employee details.

```

<script setup>
import { ref, computed } from "vue";

const employees = ref([
  { id: 1, name: "Rahul", department: "IT", status: "Active" },
  { id: 2, name: "Priya", department: "HR", status: "Inactive" },
  { id: 3, name: "Arun", department: "IT", status: "Active" },
  { id: 4, name: "Sneha", department: "Finance", status: "On Leave" }
]);

const showEmployees = ref(true);

const activeEmployees = computed(() => {
  return employees.value.filter((employee) => {
    return employee.status === "Active";
  });
});
</script>

<template>
  <div>
    <h1>Employee Management System</h1>

    <button @click="showEmployees = !showEmployees">
      {{ showEmployees ? "Hide Employees" : "Show Employees" }}
    </button>

    <section v-show="showEmployees">
      <h2>All Employees</h2>

      <p v-if="employees.length === 0">
        No employees found.
      </p>

      <div
        v-for="employee in employees"
        :key="employee.id"
      >
        <h3>{{ employee.name }}</h3>

        <p>Department: {{ employee.department }}</p>

        <p v-if="employee.status === 'Active'">
          Status: Active
        </p>

        <p v-else-if="employee.status === 'Inactive'">
          Status: Inactive
        </p>

        <p v-else>
          Status: On Leave
        </p>

        <hr />
      </div>
    </section>

    <h2>Active Employees</h2>

    <p v-if="activeEmployees.length === 0">
      No active employees found.
    </p>

    <ul v-else>
      <li
        v-for="employee in activeEmployees"
        :key="employee.id"
      >
        {{ employee.name }} - {{ employee.department }}
      </li>
    </ul>
  </div>
</template>

```

## **Try this interactive employee dashboard**

**Employee dashboard**

Employee details

Hide employees

All statuses

**Rahul**

IT

Active

**Priya**

HR

Inactive

**Arun**

IT

Active

**Sneha**

Finance

On Leave

Showing 4 of 4 employees when the section is visible.

## **Interview questions**

Question: What is conditional rendering?

Answer: Displaying elements based on whether a condition is true or false.

Question: What is the difference between `v-if` and `v-show`?

Answer: `v-if` creates or removes elements from the DOM. `v-show` keeps elements in the DOM and changes their CSS display property.

Question: What is `v-else-if`?

Answer: It checks another condition when the preceding `v-if` or `v-else-if` condition is false.

Question: Why do we use `:key` with `v-for`?

Answer: It gives each rendered item a stable identity so Vue can update the list efficiently and correctly.

Question: Can we use `v-if` and `v-for` on the same element?

Answer: Vue 3 gives `v-if` higher priority. The loop variable is not available to that condition on the same element. Use a computed filtered array or place the condition inside the loop.

Question: What happens when `v-if` is false?

Answer: Vue removes the element from the DOM.

Question: What happens when `v-show` is false?

Answer: Vue keeps the element in the DOM but hides it with `display: none`.

## **Practice tasks**

Use your existing Employee Management System.

Task 1: Employee status

- Display Active if an employee's status is Active.
- Display Inactive if the status is Inactive.
- Display On Leave for employees on leave.
- Use `v-if`, `v-else-if`, and `v-else`.

Task 2: Show and hide employees

- Create a button.
- When clicked, hide the employee list.
- When clicked again, show it.
- Use `v-show`.

Task 3: Empty employee list

- Create an empty employees array.
- Display `No employees found` when the array is empty.
- Use `v-if` and `v-else`.

Task 4: Active employee list

- Display only active employees.
- Use `computed()` and `filter()`.
- Render the result using `v-for`.

Task 5: Employee department list

- Display all employees with their departments.
- Use `v-for`.
- Use each employee's unique ID as the `:key`.

# ** Practice Tasks Answers**

Let's solve all five tasks using your Employee Management System.

## **Task 1: Display employee status**

Requirement:

- Display Active for active employees.
- Display Inactive for inactive employees.
- Display On Leave for employees on leave.
- Use `v-if`, `v-else-if`, and `v-else`.

Solution:

```
<script setup>
import { ref } from "vue";

const employees = ref([
  { id: 1, name: "Rahul", status: "Active" },
  { id: 2, name: "Priya", status: "Inactive" },
  { id: 3, name: "Arun", status: "On Leave" }
]);
</script>

<template>
  <h2>Employee Status</h2>

  <div v-for="employee in employees" :key="employee.id">
    <h3>{{ employee.name }}</h3>

    <p v-if="employee.status === 'Active'">
      Active
    </p>

    <p v-else-if="employee.status === 'Inactive'">
      Inactive
    </p>

    <p v-else>
      On Leave
    </p>
  </div>
</template>
```

Explanation:

Vue checks each employee's status.

- If status is Active, it displays Active.
- Otherwise, if status is Inactive, it displays Inactive.
- If neither condition matches, it displays On Leave.

Expected output:

```
Rahul
Active

Priya
Inactive

Arun
On Leave
```

## **Task 2: Show and hide employees**

Requirement:

- Create a button.
- Hide the employee list when clicked.
- Show the employee list when clicked again.
- Use `v-show`.

Solution:

```
<script setup>
import { ref } from "vue";

const showEmployees = ref(true);

const employees = ref([
  { id: 1, name: "Rahul" },
  { id: 2, name: "Priya" },
  { id: 3, name: "Arun" }
]);
</script>

<template>
  <h2>Employee Management System</h2>

  <button @click="showEmployees = !showEmployees">
    {{ showEmployees ? "Hide Employees" : "Show Employees" }}
  </button>

  <div v-show="showEmployees">
    <h3>Employee List</h3>

    <p v-for="employee in employees" :key="employee.id">
      {{ employee.name }}
    </p>
  </div>
</template>
```

Explanation:

```
const showEmployees = ref(true);
```

Initially, the employee list is visible.

```
v-show="showEmployees"
```

Vue displays the list when the value is true.

```
@click="showEmployees = !showEmployees"
```

The `!` operator reverses the Boolean value.

| Current value | After clicking |
| ------------- | -------------- |
| `true`        | `false`        |
| `false`       | `true`         |

The button text also changes automatically.

## **Task 3: Display a message when the employee list is empty**

Requirement:

- Create an empty employee array.
- Display `No employees found`.
- Use `v-if` and `v-else`.

Solution:

```
<script setup>
import { ref } from "vue";

const employees = ref([]);
</script>

<template>
  <h2>Employee Management System</h2>

  <p v-if="employees.length === 0">
    No employees found.
  </p>

  <div v-else>
    <h3>Employee List</h3>

    <p v-for="employee in employees" :key="employee.id">
      {{ employee.name }}
    </p>
  </div>
</template>
```

Explanation:

```
const employees = ref([]);
```

The array is empty.

```
<p v-if="employees.length === 0">
```

Checks whether the array has zero elements.

If true, Vue displays:

```
No employees found.
```

If you add employees to the array, Vue displays the employee list instead.

## **Task 4: Display only active employees**

Requirement:

- Display only active employees.
- Use `computed()` and `filter()`.
- Render the result using `v-for`.

Solution:

```
<script setup>
import { ref, computed } from "vue";

const employees = ref([
  { id: 1, name: "Rahul", status: "Active" },
  { id: 2, name: "Priya", status: "Inactive" },
  { id: 3, name: "Arun", status: "Active" },
  { id: 4, name: "Sneha", status: "On Leave" }
]);

const activeEmployees = computed(() => {
  return employees.value.filter((employee) => {
    return employee.status === "Active";
  });
});
</script>

<template>
  <h2>Active Employees</h2>

  <p v-if="activeEmployees.length === 0">
    No active employees found.
  </p>

  <div v-else>
    <p
      v-for="employee in activeEmployees"
      :key="employee.id"
    >
      {{ employee.name }}
    </p>
  </div>
</template>
```

Explanation:

This is an important combination of concepts from previous days.

```
employees.value.filter((employee) => {
  return employee.status === "Active";
});
```

`filter()` checks every employee.

It returns only employees whose status is Active.

`computed()` automatically recalculates the filtered list when the reactive employee data changes.

`v-for` displays the resulting array.

Expected output:

```
Active Employees

Rahul
Arun
```

## **Task 5: Display employees with their departments**

Requirement:

- Display all employees.
- Show their department.
- Use `v-for`.
- Use unique employee IDs as keys.

Solution:

```
<script setup>
import { ref } from "vue";

const employees = ref([
  { id: 101, name: "Rahul", department: "IT" },
  { id: 102, name: "Priya", department: "HR" },
  { id: 103, name: "Arun", department: "Finance" },
  { id: 104, name: "Sneha", department: "IT" }
]);
</script>

<template>
  <h2>Employee Department List</h2>

  <div
    v-for="employee in employees"
    :key="employee.id"
  >
    <p>
      ID: {{ employee.id }} |
      Name: {{ employee.name }} |
      Department: {{ employee.department }}
    </p>
  </div>
</template>
```

Expected output:

```
Employee Department List

ID: 101 | Name: Rahul | Department: IT

ID: 102 | Name: Priya | Department: HR

ID: 103 | Name: Arun | Department: Finance

ID: 104 | Name: Sneha | Department: IT
```

Why use `:key="employee.id"`?

Every employee has a unique ID.

Vue uses this key to identify list items when employees are added, deleted, or reordered.

## **Revision**

| Task                 | Vue concepts used                 |
| -------------------- | --------------------------------- |
| Employee status      | `v-if`, `v-else-if`, `v-else`     |
| Show/hide employees  | `v-show`, `@click`                |
| Empty employee list  | `v-if`, `v-else`, `.length`       |
| Active employee list | `computed()`, `filter()`, `v-for` |
| Department list      | `v-for`, `:key`                   |

## **Additional interview questions**

What is the difference between `v-if` and `v-show`?

Answer: `v-if` adds or removes an element from the DOM. `v-show` keeps the element in the DOM and changes its CSS display property.

Why should you avoid using array indexes as keys?

Answer: When items are inserted, deleted, or reordered, indexes change. This can cause Vue to reuse the wrong DOM elements. Stable unique IDs are better.

How do you display a message when an array is empty?

Answer:

```
<p v-if="employees.length === 0">
  No employees found.
</p>
```

How do you display only active employees?

Answer: Use `computed()` with `filter()` to create an array of active employees, then display it with `v-for`.

# **Event Handling in Vue 3**

Event handling lets your application respond to user actions.

In your Employee Management System, you need events for:

- Adding an employee.
- Deleting an employee.
- Updating employee details.
- Changing employee status.
- Submitting forms.
- Searching and filtering employees.

Let's learn each concept with practical examples.

## **Handling click events with&#x20;**`@click`

Vue uses `@click` to listen for click events.

`@click` is shorthand for `v-on:click`.

Example:

```
<script setup>
import { ref } from 'vue'

const count = ref(0)

function increaseCount() {
  count.value++
}
</script>

<template>
  <h2>{{ count }}</h2>
  <button @click="increaseCount">Increase</button>
</template>
```

**How it works:**

- `ref(0)` creates a reactive variable.
- `@click="increaseCount"` tells Vue to call the function when someone clicks the button.
- `count.value++` increases the count by one.
- Vue updates the displayed value automatically.

You do not write `increaseCount()` in the template. Vue calls the function when the click happens.

## **Passing arguments to event handlers**

You often need to pass an employee ID to a function.

```
<script setup>
import { ref } from 'vue'

const employees = ref([
  { id: 1, name: 'Rahul', status: 'Active' },
  { id: 2, name: 'Priya', status: 'Inactive' },
  { id: 3, name: 'Arun', status: 'Active' }
])

function deleteEmployee(employeeId) {
  employees.value = employees.value.filter(
    employee => employee.id !== employeeId
  )
}
</script>

<template>
  <div v-for="employee in employees" :key="employee.id">
    <span>{{ employee.name }}</span>

    <button @click="deleteEmployee(employee.id)">
      Delete
    </button>
  </div>
</template>
```

**Understand this line:**

```
@click="deleteEmployee(employee.id)"
```

- Vue passes the current employee's ID.
- The function receives that ID as `employeeId`.
- `filter()` keeps every employee except the one with the matching ID.
- The employee list updates automatically.

## **Accessing the event object**

Sometimes you need information about the event itself.

For example, you might want to know which keyboard key the user pressed or which element triggered an event.

Vue provides the event object.

```
<script setup>
function showEvent(event) {
  console.log(event)
  console.log(event.target)
}
</script>

<template>
  <button @click="showEvent">
    Click Me
  </button>
</template>
```

Here:

- `event` contains information about the click.
- `event.target` refers to the element that triggered the event.
- `console.log()` displays the information in the browser console.

You can also pass your own arguments along with the event.

```
<script setup>
function greetEmployee(name, event) {
  console.log('Hello', name)
  console.log(event.target)
}
</script>

<template>
  <button @click="greetEmployee('Rahul', $event)">
    Greet Rahul
  </button>
</template>
```

`$event` is Vue's special variable for passing the event object.

## **Event modifiers**

Event modifiers let you control how events behave.

Vue provides modifiers such as:

| Modifier   | Purpose                                                         |
| ---------- | --------------------------------------------------------------- |
| `.prevent` | Prevents the browser's default action                           |
| `.stop`    | Stops event propagation                                         |
| `.once`    | Runs the handler only once                                      |
| `.self`    | Runs the handler only when the event originates on that element |

**Preventing form submission**

By default, submitting an HTML form reloads the page.

Use `.prevent` to stop this.

```
<script setup>
function submitForm() {
  console.log('Form submitted')
}
</script>

<template>
  <form @submit.prevent="submitForm">
    <input type="text" placeholder="Employee name">

    <button type="submit">Submit</button>
  </form>
</template>
```

**Stopping event propagation**

Consider a button inside a clickable container.

```
<script setup>
function parentClicked() {
  console.log('Parent clicked')
}

function buttonClicked() {
  console.log('Button clicked')
}
</script>

<template>
  <div @click="parentClicked">
    <button @click.stop="buttonClicked">
      Click Me
    </button>
  </div>
</template>
```

Without `.stop`, clicking the button triggers both functions.

With `.stop`, only `buttonClicked()` runs.

**Run a handler only once**

```
<button @click.once="showMessage">
  Show Message
</button>
```

After the first click, Vue stops listening for this event.

## **Keyboard events**

You often need keyboard events for search boxes and forms.

Vue supports `@keyup` and `@keydown`.

- `@keyup` runs when the user releases a key.
- `@keydown` runs when the user presses a key.

Example:

```
<script setup>
function handleEnter() {
  console.log('Enter key pressed')
}
</script>

<template>
  <input
    type="text"
    placeholder="Enter employee name"
    @keyup.enter="handleEnter"
  >
</template>
```

Common keyboard modifiers:

| Modifier  | Key                 |
| --------- | ------------------- |
| `.enter`  | Enter               |
| `.esc`    | Escape              |
| `.tab`    | Tab                 |
| `.delete` | Delete or Backspace |
| `.space`  | Space               |
| `.up`     | Arrow Up            |
| `.down`   | Arrow Down          |

Example using Escape:

```
<input @keyup.esc="clearSearch">
```

## **Handling form submission**

Let's build a small employee form.

```
<script setup>
import { ref } from 'vue'

const employeeName = ref('')
const department = ref('')

function addEmployee() {
  console.log('Employee:', employeeName.value)
  console.log('Department:', department.value)

  employeeName.value = ''
  department.value = ''
}
</script>

<template>
  <form @submit.prevent="addEmployee">
    <input
      v-model="employeeName"
      placeholder="Employee name"
    >

    <input
      v-model="department"
      placeholder="Department"
    >

    <button type="submit">Add Employee</button>
  </form>
</template>
```

Understand the flow:

- `v-model` connects each input to a reactive variable.
- When you type, Vue updates the variable.
- When you submit, `@submit.prevent` calls `addEmployee()`.
- The function reads the entered values.
- The inputs become empty after submission.

Notice the difference:

- `v-model` handles input values.
- `@submit` handles the form submission event.

## **Practical Employee Management System example**

Now combine event handling concepts.

```
<script setup>
import { ref } from 'vue'

const employees = ref([
  { id: 1, name: 'Rahul', status: 'Active' },
  { id: 2, name: 'Priya', status: 'Inactive' }
])

const employeeName = ref('')

function addEmployee() {
  if (employeeName.value.trim() === '') {
    return
  }

  employees.value.push({
    id: Date.now(),
    name: employeeName.value,
    status: 'Active'
  })

  employeeName.value = ''
}

function deleteEmployee(id) {
  employees.value = employees.value.filter(
    employee => employee.id !== id
  )
}

function toggleStatus(id) {
  const employee = employees.value.find(
    employee => employee.id === id
  )

  if (employee) {
    employee.status =
      employee.status === 'Active' ? 'Inactive' : 'Active'
  }
}
</script>

<template>
  <h2>Employee Management</h2>

  <form @submit.prevent="addEmployee">
    <input
      v-model="employeeName"
      placeholder="Enter employee name"
    >

    <button type="submit">Add Employee</button>
  </form>

  <div v-for="employee in employees" :key="employee.id">
    <span>{{ employee.name }} - {{ employee.status }}</span>

    <button @click="toggleStatus(employee.id)">
      Toggle Status
    </button>

    <button @click="deleteEmployee(employee.id)">
      Delete
    </button>
  </div>
</template>
```

This example uses:

- `ref()` for reactive state.
- `v-model` for form inputs.
- `@submit.prevent` for form submission.
- `@click` for button actions.
- `find()` to locate an employee.
- `filter()` to delete an employee.
- `push()` to add an employee.

## **Common interview questions**

**What is event handling in Vue?**

Event handling allows Vue components to respond to user actions such as clicks, key presses, and form submissions.

**What is the difference between&#x20;**`v-on`**&#x20;and&#x20;**`@`**?**

There is no functional difference.

```
<button v-on:click="saveEmployee">Save</button>
<button @click="saveEmployee">Save</button>
```

Both handle click events. `@` is shorthand.

**What is the difference between&#x20;**`@click="saveEmployee"`**&#x20;and&#x20;**`@click="saveEmployee()"`**?**

Both invoke the function when clicked.

- `@click="saveEmployee"` passes the event object automatically when the handler accepts it.
- `@click="saveEmployee()"` explicitly calls the function. You can also pass arguments.

**What is&#x20;**`$event`**?**

It is Vue's special variable for accessing the original event object when calling a handler with arguments.

**What is the difference between&#x20;**`.prevent`**&#x20;and&#x20;**`.stop`**?**

- `.prevent` prevents the browser's default action.
- `.stop` prevents the event from bubbling to parent elements.

**What is the difference between&#x20;**`@keyup`**&#x20;and&#x20;**`@keydown`**?**

- `@keydown` runs when a key is pressed.
- `@keyup` runs when a key is released.

## **Practice tasks**

Create a button that increases an employee counter when clicked.

Create a Delete button for each employee. Delete the employee using their ID.

Create a button to toggle an employee between Active and Inactive.

Create an employee form with name and department fields. Submit it without reloading the page.

Create a search input that clears its contents when the user presses Escape.

Create a button that displays a message only on its first click.

# **Complete task answers**

Here are all six solutions with explanations.

## **Task: Create a button that increases an employee counter**

```

<script setup>
import { ref } from 'vue'

const employeeCount = ref(0)

function increaseCount() {
  employeeCount.value++
}
</script>

<template>
  <h2>Total Employees: {{ employeeCount }}</h2>

  <button @click="increaseCount">
    Add Employee
  </button>
</template>

```

Explanation:

- `ref(0)` creates a reactive counter.
- `@click` calls `increaseCount()` when clicked.
- `employeeCount.value++` increases the counter.
- Vue updates the displayed count automatically.

## **Task: Delete an employee using their ID**

```

<script setup>
import { ref } from 'vue'

const employees = ref([
  { id: 1, name: 'Rahul', department: 'IT' },
  { id: 2, name: 'Priya', department: 'HR' },
  { id: 3, name: 'Arun', department: 'Finance' }
])

function deleteEmployee(id) {
  employees.value = employees.value.filter(
    employee => employee.id !== id
  )
}
</script>

<template>
  <h2>Employee List</h2>

  <div v-for="employee in employees" :key="employee.id">
    <span>{{ employee.name }} - {{ employee.department }}</span>

    <button @click="deleteEmployee(employee.id)">
      Delete
    </button>
  </div>
</template>

```

Explanation:

- `employee.id` passes the selected employee's ID.
- `filter()` creates a new array.
- `!==` keeps employees whose IDs do not match.
- The deleted employee disappears from the screen.

Example: Clicking Delete for Priya removes employee ID `2`.

## **Task: Toggle employee status**

```

<script setup>
import { ref } from 'vue'

const employees = ref([
  { id: 1, name: 'Rahul', status: 'Active' },
  { id: 2, name: 'Priya', status: 'Inactive' },
  { id: 3, name: 'Arun', status: 'Active' }
])

function toggleStatus(id) {
  const employee = employees.value.find(
    employee => employee.id === id
  )

  if (employee) {
    employee.status =
      employee.status === 'Active' ? 'Inactive' : 'Active'
  }
}
</script>

<template>
  <h2>Employee Status</h2>

  <div v-for="employee in employees" :key="employee.id">
    <span>{{ employee.name }} - {{ employee.status }}</span>

    <button @click="toggleStatus(employee.id)">
      Toggle Status
    </button>
  </div>
</template>

```

Explanation:

- `find()` locates the employee with the matching ID.
- `if (employee)` checks whether the employee exists.
- The ternary operator switches between Active and Inactive.
- Vue detects the reactive object change and updates the screen.

## **Task: Create an employee form**

The form must contain employee name and department. It must submit without reloading the page.

```

<script setup>
import { ref } from 'vue'

const employees = ref([])

const employeeName = ref('')
const department = ref('')

function addEmployee() {
  if (
    employeeName.value.trim() === '' ||
    department.value.trim() === ''
  ) {
    return
  }

  employees.value.push({
    id: Date.now(),
    name: employeeName.value,
    department: department.value
  })

  employeeName.value = ''
  department.value = ''
}
</script>

<template>
  <h2>Add Employee</h2>

  <form @submit.prevent="addEmployee">
    <input
      v-model="employeeName"
      placeholder="Employee Name"
    >

    <input
      v-model="department"
      placeholder="Department"
    >

    <button type="submit">Add Employee</button>
  </form>

  <h3>Employee List</h3>

  <div v-for="employee in employees" :key="employee.id">
    {{ employee.name }} - {{ employee.department }}
  </div>
</template>

```

Explanation:

- `v-model` connects the input fields to reactive variables.
- `.trim()` removes leading and trailing spaces.
- `return` stops submission if either field is empty.
- `push()` adds the new employee.
- `Date.now()` generates an ID for this example.
- Setting both variables to `''` clears the inputs.
- `@submit.prevent` prevents the browser's default form submission.

In a production application, IDs usually come from the backend database. `Date.now()` is suitable for this local demonstration.

## **Task: Clear search when the user presses Escape**

```

<script setup>
import { ref } from 'vue'

const searchText = ref('')

function clearSearch() {
  searchText.value = ''
}
</script>

<template>
  <h2>Search Employees</h2>

  <input
    v-model="searchText"
    placeholder="Search employee"
    @keyup.esc="clearSearch"
  >

  <p>Search value: {{ searchText }}</p>
</template>

```

Explanation:

- `v-model` stores the search input.
- `@keyup.esc` listens for the Escape key.
- `clearSearch()` resets the search value.
- The input becomes empty automatically.

## **Task: Display a message only on the first click**

```

<script setup>
import { ref } from 'vue'

const message = ref('')

function showMessage() {
  message.value = 'Welcome to Employee Management!'
}
</script>

<template>
  <button @click.once="showMessage">
    Show Message
  </button>

  <p>{{ message }}</p>
</template>

```

Explanation:

- `@click.once` executes the handler only once for that rendered element.
- The first click displays the message.
- Later clicks do not execute the handler again.

## **Revision**

| Concept            | What you learned                      |
| ------------------ | ------------------------------------- |
| `@click`           | Handle button clicks                  |
| Function arguments | Pass employee IDs                     |
| `$event`           | Access event information              |
| `.prevent`         | Prevent default browser behavior      |
| `.stop`            | Stop event propagation                |
| `.once`            | Handle an event only once             |
| `@keyup.enter`     | Handle Enter key                      |
| `@keyup.esc`       | Handle Escape key                     |
| `@submit.prevent`  | Handle form submission                |
| `v-model`          | Connect form inputs to reactive state |

# **Form Handling and Validation in Vue 3**

Forms are a core part of business applications.

In your Employee Management System, you need forms to:

- Add employees.
- Edit employee details.
- Validate required fields.
- Check email formats.
- Validate salary values.
- Display error messages.
- Submit valid data.

Let's build these skills step by step.

## **Understanding form input types**

HTML provides different input types for different kinds of data.

| Input type | Purpose       |
| ---------- | ------------- |
| `text`     | Employee name |
| `email`    | Email address |
| `number`   | Salary or age |
| `password` | Password      |
| `date`     | Joining date  |
| `tel`      | Phone number  |

Example:

```
<template>
  <input type="text" placeholder="Employee Name">
  <input type="email" placeholder="Email">
  <input type="number" placeholder="Salary">
  <input type="date">
</template>
```

These are standard HTML inputs. Vue connects them to your application using `v-model`.

## **Understanding&#x20;**`v-model`**&#x20;modifiers**

Vue provides modifiers to control how input values are handled.

### `.trim`

Removes whitespace from the beginning and end of the input.

```
<script setup>
import { ref } from 'vue'

const employeeName = ref('')
</script>

<template>
  <input v-model.trim="employeeName">

  <p>{{ employeeName }}</p>
</template>
```

If the user enters:

```
   Rahul
```

The stored value becomes:

```
Rahul
```

### `.number`

Converts the input value to a number when possible.

```
<script setup>
import { ref } from 'vue'

const salary = ref(0)
</script>

<template>
  <input type="number" v-model.number="salary">

  <p>{{ salary }}</p>
</template>
```

Without `.number`, an input value is generally a string.

With `.number`, Vue attempts to convert it to a number.

This matters when performing calculations.

### `.lazy`

Updates the model when the `change` event occurs instead of on every input event.

```
<script setup>
import { ref } from 'vue'

const employeeName = ref('')
</script>

<template>
  <input v-model.lazy="employeeName">

  <p>{{ employeeName }}</p>
</template>
```

For a text input, the value generally updates when the user leaves the field or confirms the change.

Use normal `v-model` for most live input scenarios.

## **Required field validation**

Validation checks whether the user entered acceptable data.

For example, an employee name should not be empty.

```
<script setup>
import { ref } from 'vue'

const employeeName = ref('')
const errorMessage = ref('')

function validateName() {
  if (employeeName.value.trim() === '') {
    errorMessage.value = 'Employee name is required'
  } else {
    errorMessage.value = ''
  }
}
</script>

<template>
  <input
    v-model.trim="employeeName"
    placeholder="Employee Name"
  >

  <button @click="validateName">
    Validate
  </button>

  <p v-if="errorMessage">
    {{ errorMessage }}
  </p>
</template>
```

How it works:

- The user enters a name.
- Clicking Validate calls `validateName()`.
- The function checks whether the name is empty.
- If empty, Vue displays an error.
- If valid, the error message disappears.

## **Validating email addresses**

An email should follow a valid email format.

For example:

- `rahul@gmail.com` is valid.
- `rahulgmail.com` is invalid.
- `rahul@` is invalid.

You can use a regular expression for basic format validation.

```
<script setup>
import { ref } from 'vue'

const email = ref('')
const emailError = ref('')

function validateEmail() {
  const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/

  if (!email.value.trim()) {
    emailError.value = 'Email is required'
  } else if (!emailPattern.test(email.value)) {
    emailError.value = 'Enter a valid email address'
  } else {
    emailError.value = ''
  }
}
</script>

<template>
  <input
    v-model.trim="email"
    type="email"
    placeholder="Email Address"
  >

  <button @click="validateEmail">
    Validate Email
  </button>

  <p v-if="emailError">{{ emailError }}</p>
</template>
```

Understand this expression:

```
/^[^\s@]+@[^\s@]+\.[^\s@]+$/
```

It checks for:

- Text before `@`.
- An `@` symbol.
- Text after `@`.
- A dot followed by more text.
- No whitespace.

This is a basic format check. It does not confirm that the email address exists.

## **Validating number fields**

Suppose an employee's salary must be greater than zero.

```
<script setup>
import { ref } from 'vue'

const salary = ref('')
const salaryError = ref('')

function validateSalary() {
  if (salary.value === '') {
    salaryError.value = 'Salary is required'
  } else if (salary.value <= 0) {
    salaryError.value = 'Salary must be greater than zero'
  } else {
    salaryError.value = ''
  }
}
</script>

<template>
  <input
    v-model.number="salary"
    type="number"
    placeholder="Monthly Salary"
  >

  <button @click="validateSalary">
    Validate Salary
  </button>

  <p v-if="salaryError">{{ salaryError }}</p>
</template>
```

Important:

- `v-model.number` attempts to convert the input into a number.
- The empty field is checked separately.
- The salary must be greater than zero.

For real applications, also validate the value on the backend. Frontend validation alone is not secure.

## **Validating multiple fields together**

In a real employee form, you usually validate several fields during one submission.

Let's combine name, email, and salary validation.

```
<script setup>
import { ref } from 'vue'

const employeeName = ref('')
const email = ref('')
const salary = ref('')

const errors = ref({})

function validateForm() {
  errors.value = {}

  if (!employeeName.value.trim()) {
    errors.value.employeeName = 'Name is required'
  }

  const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/

  if (!email.value.trim()) {
    errors.value.email = 'Email is required'
  } else if (!emailPattern.test(email.value)) {
    errors.value.email = 'Enter a valid email'
  }

  if (salary.value === '') {
    errors.value.salary = 'Salary is required'
  } else if (salary.value <= 0) {
    errors.value.salary = 'Salary must be greater than zero'
  }

  return Object.keys(errors.value).length === 0
}

function submitForm() {
  if (!validateForm()) {
    return
  }

  console.log('Employee details:', {
    name: employeeName.value,
    email: email.value,
    salary: salary.value
  })

  employeeName.value = ''
  email.value = ''
  salary.value = ''
}
</script>

<template>
  <form @submit.prevent="submitForm">
    <div>
      <label>Employee Name</label>
      <input v-model.trim="employeeName">

      <p v-if="errors.employeeName">
        {{ errors.employeeName }}
      </p>
    </div>

    <div>
      <label>Email</label>
      <input v-model.trim="email" type="email">

      <p v-if="errors.email">
        {{ errors.email }}
      </p>
    </div>

    <div>
      <label>Salary</label>
      <input v-model.number="salary" type="number">

      <p v-if="errors.salary">
        {{ errors.salary }}
      </p>
    </div>

    <button type="submit">Add Employee</button>
  </form>
</template>
```

### **Understand the validation flow**

**User fills employee form**

**User clicks Add Employee**

**validateForm() checks all fields**

**Invalid**

Display error messages. Stop submission.

**Valid**

Continue submission and process employee data.

Key line:

```
return Object.keys(errors.value).length === 0
```

Breaking it down:

- `Object.keys()` gets the property names from an object.
- `errors.value` contains the validation errors.
- `.length` counts the errors.
- `=== 0` checks whether there are no errors.

If there are no errors, `validateForm()` returns `true`.

Otherwise, it returns `false`.

## **HTML validation attributes**

HTML also provides built-in validation.

```
<template>
  <form @submit.prevent="submitForm">
    <input
      type="text"
      required
      minlength="3"
      maxlength="30"
      placeholder="Employee Name"
    >

    <input
      type="email"
      required
      placeholder="Email"
    >

    <input
      type="number"
      min="1"
      max="1000000"
      required
      placeholder="Salary"
    >

    <button type="submit">Submit</button>
  </form>
</template>
```

| Attribute   | Purpose                      |
| ----------- | ---------------------------- |
| `required`  | Field must not be empty      |
| `minlength` | Minimum text length          |
| `maxlength` | Maximum text length          |
| `min`       | Minimum number               |
| `max`       | Maximum number               |
| `pattern`   | Matches a regular expression |

HTML validation is useful, but business rules still need proper validation in JavaScript and on the backend.

## **Displaying errors professionally**

Instead of displaying plain error text, you can style it.

```
<template>
  <input
    v-model.trim="employeeName"
    :class="{ 'input-error': errors.employeeName }"
    placeholder="Employee Name"
  >

  <p v-if="errors.employeeName" class="error-message">
    {{ errors.employeeName }}
  </p>
</template>

<style scoped>
.input-error {
  border: 1px solid red;
}

.error-message {
  color: red;
  font-size: 13px;
}
</style>
```

Here:

- `:class` dynamically applies a CSS class.
- If `errors.employeeName` contains a message, `input-error` is applied.
- `v-if` displays the corresponding error message.

## **Common interview questions**

**What is&#x20;**`v-model`**&#x20;in Vue?**

`v-model` creates two-way data binding between a form input and a reactive variable.

**What are&#x20;**`v-model`**&#x20;modifiers?**

They change how Vue handles input values.

- `.trim` removes surrounding whitespace.
- `.number` attempts number conversion.
- `.lazy` updates on the change event instead of every input event.

**What is form validation?**

Form validation checks whether user-entered data follows the application's requirements before submission.

**What is the difference between frontend and backend validation?**

- Frontend validation gives users immediate feedback.
- Backend validation protects application data and enforces rules on the server.

You need both.

**How do you prevent a page reload during form submission?**

Use:

```
<form @submit.prevent="submitForm">
```

**How do you display validation errors dynamically?**

Store errors in a reactive object and display them using `v-if`.

**Why do we use&#x20;**`Object.keys(errors).length === 0`**?**

It checks whether the errors object contains any validation errors.

## **Practice tasks**

Try these in your Employee Management System.

Create a form with employee name, email, department, and salary fields.

Use v-model.trim for employee name and email.

Use v-model.number for salary.

Validate that employee name contains at least 3 characters.

Validate email format and show an error message for invalid input.

Validate that salary is greater than zero.

Submit the form only when every field is valid.

Clear all form fields and errors after successful submission.

# **Complete task answers**

We'll build one complete Employee Registration Form with all eight requirements.

It includes:

- Employee name
- Email
- Department
- Salary
- Field validation
- Error messages
- Successful submission
- Form reset

## **Complete Vue 3 code**

Create or update `App.vue` with this code.

```

<script setup>
import { ref } from 'vue'

const employeeName = ref('')
const email = ref('')
const department = ref('')
const salary = ref('')

const errors = ref({})

const employees = ref([])

function validateForm() {
  errors.value = {}

  // Validate employee name
  if (!employeeName.value.trim()) {
    errors.value.employeeName = 'Employee name is required'
  } else if (employeeName.value.trim().length < 3) {
    errors.value.employeeName = 'Name must contain at least 3 characters'
  }

  // Validate email
  const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/

  if (!email.value.trim()) {
    errors.value.email = 'Email is required'
  } else if (!emailPattern.test(email.value)) {
    errors.value.email = 'Enter a valid email address'
  }

  // Validate department
  if (!department.value) {
    errors.value.department = 'Please select a department'
  }

  // Validate salary
  if (salary.value === '') {
    errors.value.salary = 'Salary is required'
  } else if (!Number.isFinite(salary.value) || salary.value <= 0) {
    errors.value.salary = 'Salary must be greater than zero'
  }

  return Object.keys(errors.value).length === 0
}

function submitForm() {
  const isValid = validateForm()

  if (!isValid) {
    return
  }

  const newEmployee = {
    id: Date.now(),
    name: employeeName.value.trim(),
    email: email.value.trim(),
    department: department.value,
    salary: salary.value
  }

  employees.value.push(newEmployee)

  console.log('Employee added:', newEmployee)

  resetForm()
}

function resetForm() {
  employeeName.value = ''
  email.value = ''
  department.value = ''
  salary.value = ''

  errors.value = {}
}
</script>

<template>
  <div class="container">
    <h2>Employee Registration</h2>

    <form @submit.prevent="submitForm">

      <!-- Employee Name -->
      <div class="form-group">
        <label>Employee Name</label>

        <input
          v-model.trim="employeeName"
          type="text"
          placeholder="Enter employee name"
          :class="{ 'input-error': errors.employeeName }"
        >

        <p v-if="errors.employeeName" class="error">
          {{ errors.employeeName }}
        </p>
      </div>

      <!-- Email -->
      <div class="form-group">
        <label>Email</label>

        <input
          v-model.trim="email"
          type="email"
          placeholder="Enter email address"
          :class="{ 'input-error': errors.email }"
        >

        <p v-if="errors.email" class="error">
          {{ errors.email }}
        </p>
      </div>

      <!-- Department -->
      <div class="form-group">
        <label>Department</label>

        <select
          v-model="department"
          :class="{ 'input-error': errors.department }"
        >
          <option value="">Select Department</option>
          <option value="IT">IT</option>
          <option value="HR">HR</option>
          <option value="Finance">Finance</option>
          <option value="Sales">Sales</option>
        </select>

        <p v-if="errors.department" class="error">
          {{ errors.department }}
        </p>
      </div>

      <!-- Salary -->
      <div class="form-group">
        <label>Salary</label>

        <input
          v-model.number="salary"
          type="number"
          min="1"
          placeholder="Enter salary"
          :class="{ 'input-error': errors.salary }"
        >

        <p v-if="errors.salary" class="error">
          {{ errors.salary }}
        </p>
      </div>

      <button type="submit">Add Employee</button>

    </form>

    <!-- Employee List -->
    <h3>Employee List</h3>

    <p v-if="employees.length === 0">
      No employees added yet.
    </p>

    <div
      v-for="employee in employees"
      :key="employee.id"
      class="employee-card"
    >
      <p><strong>Name:</strong> {{ employee.name }}</p>
      <p><strong>Email:</strong> {{ employee.email }}</p>
      <p><strong>Department:</strong> {{ employee.department }}</p>
      <p><strong>Salary:</strong> {{ employee.salary }}</p>
    </div>

  </div>
</template>

<style scoped>
.container {
  max-width: 500px;
  margin: 30px auto;
  padding: 20px;
}

.form-group {
  margin-bottom: 18px;
}

label {
  display: block;
  margin-bottom: 6px;
  font-weight: bold;
}

input,
select {
  width: 100%;
  padding: 10px;
  box-sizing: border-box;
  border: 1px solid #ccc;
  border-radius: 5px;
}

.input-error {
  border-color: red;
}

.error {
  color: red;
  font-size: 13px;
  margin-top: 5px;
}

button {
  padding: 10px 18px;
  background: #2563eb;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}

.employee-card {
  border: 1px solid #ccc;
  padding: 12px;
  margin-top: 12px;
  border-radius: 5px;
}
</style>

```

## **Understand the important parts**

### **Reactive form variables**

```
const employeeName = ref('')
const email = ref('')
const department = ref('')
const salary = ref('')
```

Each variable stores one form field.

When the user enters information, `v-model` updates the corresponding variable.

### **Validation object**

```
const errors = ref({})
```

This object stores validation messages.

For example:

```
errors.value = {
  employeeName: 'Name must contain at least 3 characters',
  email: 'Enter a valid email address'
}
```

Vue displays the messages using:

```
<p v-if="errors.email">
  {{ errors.email }}
</p>
```

### **Checking the employee name**

```
if (!employeeName.value.trim()) {
  errors.value.employeeName = 'Employee name is required'
} else if (employeeName.value.trim().length < 3) {
  errors.value.employeeName = 'Name must contain at least 3 characters'
}
```

Two checks happen:

- Is the name empty?
- Does the name contain fewer than three characters?

### **Checking the email**

```
const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/

if (!emailPattern.test(email.value)) {
  errors.value.email = 'Enter a valid email address'
}
```

The regular expression checks the basic email format.

### **Checking the salary**

```
if (salary.value === '') {
  errors.value.salary = 'Salary is required'
} else if (!Number.isFinite(salary.value) || salary.value <= 0) {
  errors.value.salary = 'Salary must be greater than zero'
}
```

`Number.isFinite()` checks whether the value is a valid finite number.

This prevents invalid numeric values from passing validation.

### **Checking whether the form is valid**

```
return Object.keys(errors.value).length === 0
```

- Zero errors means valid.
- One or more errors means invalid.

### **Submitting the form**

```
function submitForm() {
  const isValid = validateForm()

  if (!isValid) {
    return
  }

  employees.value.push(newEmployee)

  resetForm()
}
```

The form is submitted only when validation succeeds.

### **Resetting the form**

```
function resetForm() {
  employeeName.value = ''
  email.value = ''
  department.value = ''
  salary.value = ''

  errors.value = {}
}
```

This clears all fields and validation messages after successful submission.

## **Expected application behavior**

**Example: Invalid submission**

Employee Name

Ra

Name must contain at least 3 characters

Email

rahulgmail.com

Enter a valid email address

Salary

-500

Salary must be greater than zero

Submission blocked

**Example: Valid submission**

Employee added successfully

The employee appears in the list and the form resets.

## **Interview revision**

| Question                          | Answer                                                    |
| --------------------------------- | --------------------------------------------------------- |
| What is `v-model.trim`?           | Removes surrounding whitespace.                           |
| What is `v-model.number`?         | Attempts to convert input into a number.                  |
| What is `v-model.lazy`?           | Updates on the change event instead of every input event. |
| Why use `errors = ref({})`?       | To store reactive validation errors.                      |
| What does `.test()` do?           | Checks whether a string matches a regular expression.     |
| What does `Object.keys()` return? | An array of an object's property names.                   |
| Why use `@submit.prevent`?        | To prevent the browser's default form submission.         |
| Why validate on the backend too?  | Frontend validation can be bypassed.                      |

# **Component Basics in Vue 3**

Components are one of the most important concepts in Vue.

In a real company application, developers do not write the entire application inside one `App.vue` file.

They divide the application into smaller, reusable components.

For your Employee Management System, we can create:

- `App.vue` for the main application.
- `EmployeeForm.vue` for adding employees.
- `EmployeeList.vue` for displaying employees.
- `EmployeeCard.vue` for displaying one employee.

## **What is a component?**

A component is an independent, reusable part of a Vue application.

For example, consider an employee dashboard.

## **Employee Management System**

**App.vue**

Main parent component

**EmployeeForm.vue**

Add employee

**EmployeeList.vue**

Display employees

**EmployeeCard.vue**

Display individual employee details

Each component has its own responsibility.

Benefits:

- Reuse code.
- Organize large applications.
- Simplify debugging.
- Make maintenance easier.
- Allow multiple developers to work on different components.

## **Creating your first component**

Inside your project's `src` folder, create a folder named `components`.

Your structure should look like this:

```
src/
│
├── components/
│   └── EmployeeCard.vue
│
├── App.vue
└── main.js
```

Open `EmployeeCard.vue` and write:

```
<template>
  <div>
    <h3>Rahul</h3>
    <p>Department: IT</p>
    <p>Status: Active</p>
  </div>
</template>
```

This is your first component.

Now open `App.vue`.

```
<script setup>
import EmployeeCard from './components/EmployeeCard.vue'
</script>

<template>
  <h1>Employee Management System</h1>

  <EmployeeCard />
</template>
```

What happened?

- `import EmployeeCard` imports the component.
- `./components/EmployeeCard.vue` specifies its file location.
- `<EmployeeCard />` displays the component inside `App.vue`.

This is called component usage or component registration.

With `<script setup>`, imported components are automatically available in the template. You do not need a separate `components` registration option.

## **Understanding parent and child components**

When one component uses another component, they form a parent-child relationship.

In our example:

- `App.vue` is the parent.
- `EmployeeCard.vue` is the child.

**App.vue**

Parent

Passes employee data

**EmployeeCard.vue**

Child

Displays employee details

The parent often manages the data. The child displays or works with the data it receives.

## **Passing data using props**

Props allow a parent component to pass data to a child component.

Suppose `App.vue` contains employee information.

**App.vue**

```
<script setup>
import EmployeeCard from './components/EmployeeCard.vue'

const employee = {
  name: 'Rahul',
  department: 'IT',
  salary: 45000
}
</script>

<template>
  <h1>Employee Management System</h1>

  <EmployeeCard :employee="employee" />
</template>
```

Now update `EmployeeCard.vue`.

**EmployeeCard.vue**

```
<script setup>
defineProps({
  employee: Object
})
</script>

<template>
  <div>
    <h3>{{ employee.name }}</h3>
    <p>Department: {{ employee.department }}</p>
    <p>Salary: {{ employee.salary }}</p>
  </div>
</template>
```

Understand the important line:

```
defineProps({
  employee: Object
})
```

- `defineProps()` declares the props accepted by the child.
- `employee` is the prop name.
- `Object` specifies its expected data type.

In the parent:

```
<EmployeeCard :employee="employee" />
```

- `:employee` binds a JavaScript value to the prop.
- `"employee"` refers to the parent variable.
- The child receives the object through its `employee` prop.

The child can now display the parent's employee data.

### **Passing individual values**

You do not always need to pass an entire object.

**App.vue**

```
<script setup>
import EmployeeCard from './components/EmployeeCard.vue'

const employeeName = 'Rahul'
const department = 'IT'
</script>

<template>
  <EmployeeCard
    :name="employeeName"
    :department="department"
  />
</template>
```

**EmployeeCard.vue**

```
<script setup>
defineProps({
  name: String,
  department: String
})
</script>

<template>
  <h3>{{ name }}</h3>
  <p>{{ department }}</p>
</template>
```

You can pass strings, numbers, arrays, objects, and other supported JavaScript values.

### **Important:&#x20;**`:`**&#x20;versus no&#x20;**`:`

Compare these examples:

```
<EmployeeCard name="Rahul" />
```

This passes the literal string `"Rahul"`.

```
<EmployeeCard :name="employeeName" />
```

This passes the value stored in the JavaScript variable `employeeName`.

Remember this distinction. It is common in Vue development and interviews.

## **Props are one-way data flow**

Props flow from parent to child.

The child should not directly modify a prop.

For example, this is incorrect:

```
const props = defineProps({
  employee: Object
})

props.employee.name = 'Priya'
```

This directly modifies an object received from the parent.

Vue's props are shallow readonly. Avoid changing the received data in a child. Instead, ask the parent to make the change through an event.

We'll learn that next.

## **Passing multiple employees using&#x20;**`v-for`

In your Employee Management System, you will usually display several employees.

**App.vue**

```
<script setup>
import EmployeeCard from './components/EmployeeCard.vue'

const employees = [
  { id: 1, name: 'Rahul', department: 'IT' },
  { id: 2, name: 'Priya', department: 'HR' },
  { id: 3, name: 'Arun', department: 'Finance' }
]
</script>

<template>
  <h1>Employee List</h1>

  <EmployeeCard
    v-for="employee in employees"
    :key="employee.id"
    :employee="employee"
  />
</template>
```

**EmployeeCard.vue**

```
<script setup>
defineProps({
  employee: Object
})
</script>

<template>
  <div>
    <h3>{{ employee.name }}</h3>
    <p>Department: {{ employee.department }}</p>
  </div>
</template>
```

What happens?

- `v-for` loops through the employees array.
- Each employee is passed to `EmployeeCard`.
- `:key` uniquely identifies each rendered component.
- Vue displays three employee cards.

This is a common pattern in real Vue applications.

## **Communicating from child to parent using emits**

Props send data from parent to child.

But what if the child needs to notify the parent about an action?

Example:

- The employee card displays a Delete button.
- The user clicks Delete.
- The child notifies the parent.
- The parent removes the employee from its array.

Vue uses custom events for this communication.

The child emits an event. The parent listens for it.

**EmployeeCard.vue**

User clicks Delete

Emits delete event with employee ID

**App.vue**

Receives event and deletes employee

### **Child component: EmployeeCard.vue**

```
<script setup>
defineProps({
  employee: Object
})

const emit = defineEmits(['delete'])

function deleteEmployee() {
  emit('delete', employee.id)
}
</script>

<template>
  <div>
    <h3>{{ employee.name }}</h3>
    <p>{{ employee.department }}</p>

    <button @click="deleteEmployee">
      Delete
    </button>
  </div>
</template>
```

Understand these lines:

```
const emit = defineEmits(['delete'])
```

- `defineEmits()` declares the events the child is allowed to emit.
- `delete` is the custom event name.
- `emit` is the function used to send the event.

Next:

```
emit('delete', employee.id)
```

This sends two things:

- Event name: `delete`
- Event data: `employee.id`

### **Parent component: App.vue**

```
<script setup>
import { ref } from 'vue'
import EmployeeCard from './components/EmployeeCard.vue'

const employees = ref([
  { id: 1, name: 'Rahul', department: 'IT' },
  { id: 2, name: 'Priya', department: 'HR' },
  { id: 3, name: 'Arun', department: 'Finance' }
])

function deleteEmployee(id) {
  employees.value = employees.value.filter(
    employee => employee.id !== id
  )
}
</script>

<template>
  <h1>Employee Management System</h1>

  <EmployeeCard
    v-for="employee in employees"
    :key="employee.id"
    :employee="employee"
    @delete="deleteEmployee"
  />
</template>
```

Understand this line:

```
@delete="deleteEmployee"
```

- The parent listens for the child's `delete` event.
- When the child emits it, the parent calls `deleteEmployee()`.
- Vue passes the emitted employee ID to the function.
- The parent removes that employee from the array.

This is the usual parent-child communication pattern:

| Direction      | Vue feature | Purpose                     |
| -------------- | ----------- | --------------------------- |
| Parent → Child | Props       | Pass data                   |
| Child → Parent | Emits       | Notify parent about actions |

## **Complete component communication example**

Let's combine props, emits, `v-for`, and deletion.

Your folder structure:

```
src/
│
├── components/
│   └── EmployeeCard.vue
│
├── App.vue
└── main.js
```

**EmployeeCard.vue**

```
<script setup>
defineProps({
  employee: {
    type: Object,
    required: true
  }
})

const emit = defineEmits(['delete'])
</script>

<template>
  <div class="employee-card">
    <h3>{{ employee.name }}</h3>

    <p>Department: {{ employee.department }}</p>

    <button @click="emit('delete', employee.id)">
      Delete
    </button>
  </div>
</template>

<style scoped>
.employee-card {
  border: 1px solid #ccc;
  padding: 15px;
  margin: 10px 0;
  border-radius: 6px;
}
</style>
```

**App.vue**

```
<script setup>
import { ref } from 'vue'
import EmployeeCard from './components/EmployeeCard.vue'

const employees = ref([
  { id: 1, name: 'Rahul', department: 'IT' },
  { id: 2, name: 'Priya', department: 'HR' },
  { id: 3, name: 'Arun', department: 'Finance' }
])

function deleteEmployee(id) {
  employees.value = employees.value.filter(
    employee => employee.id !== id
  )
}
</script>

<template>
  <h1>Employee Management System</h1>

  <EmployeeCard
    v-for="employee in employees"
    :key="employee.id"
    :employee="employee"
    @delete="deleteEmployee"
  />
</template>
```

Now the parent owns the employee data, while each child displays one employee and reports deletion requests.

This structure is easier to maintain than putting all employee-related code in one large component.

## **Common interview questions**

**What is a component in Vue?**

A component is a reusable and independent part of a Vue application. It has its own template, logic, and styles.

**Why do we use components?**

- Code reusability.
- Better organization.
- Easier debugging.
- Easier maintenance.
- Separation of responsibilities.

**What are props in Vue?**

Props allow a parent component to pass data to a child component.

**What is&#x20;**`defineProps()`**?**

It is a compiler macro used inside `<script setup>` to declare the props a component accepts.

**What is&#x20;**`defineEmits()`**?**

It declares the custom events a child component emits to communicate with its parent.

**What is the difference between props and emits?**

- Props pass data from parent to child.
- Emits send event notifications from child to parent.

**Can a child directly modify props?**

No. Props are readonly at the top level. The child should request changes through events.

**Why do we use&#x20;**`:key`**&#x20;with&#x20;**`v-for`**?**

It gives Vue a stable identity for each rendered item. This helps Vue track additions, removals, and reordering efficiently.

**What is&#x20;**`<script setup>`**?**

It is a compiler syntax that simplifies the Composition API inside Single File Components. Imported components and top-level declarations are directly available in the template.

## **Day 9 practice tasks**

Use your existing Employee Management System.

Create an EmployeeCard.vue component and display one employee.

Pass employee name and department from App.vue using props.

Pass an employee object instead of individual properties.

Display multiple EmployeeCard components using v-for and :key.

Add a Delete button inside EmployeeCard.vue.

Use defineEmits() to emit a delete event with the employee ID.

Listen for the delete event in App.vue and remove the employee.

Create an EmployeeForm.vue component and pass submitted employee data to App.vue using an emit.

## **Revision**

| Concept          | What you learned              |
| ---------------- | ----------------------------- |
| Components       | Reusable application sections |
| Parent component | Uses child components         |
| Child component  | Receives data and displays UI |
| `defineProps()`  | Receives parent data          |
| `defineEmits()`  | Sends events to parent        |
| `v-for`          | Renders multiple components   |
| `:key`           | Identifies rendered items     |
| `<script setup>` | Simplifies component setup    |

# **Complete task answers**

We'll complete all eight tasks using two reusable components:

- `EmployeeCard.vue` displays employee information and handles deletion.
- `EmployeeForm.vue` collects employee information and sends it to the parent.
- `App.vue` manages the employee data.

## **Project folder structure**

Create these files inside your `src` folder.

```
src/
│
├── components/
│   ├── EmployeeCard.vue
│   └── EmployeeForm.vue
│
├── App.vue
└── main.js
```

## **Task: Create EmployeeCard.vue**

This component displays one employee.

```

<script setup>
defineProps({
  employee: Object
})
</script>

<template>
  <div>
    <h3>{{ employee.name }}</h3>
    <p>Department: {{ employee.department }}</p>
  </div>
</template>

```

Explanation:

- `defineProps()` declares the data received from the parent.
- `employee` is the prop name.
- `Object` specifies the expected data type.
- The template displays the employee's name and department.

## **Task: Pass employee name and department using props**

In `App.vue`:

```

<script setup>
import EmployeeCard from './components/EmployeeCard.vue'

const employeeName = 'Rahul'
const department = 'IT'
</script>

<template>
  <h2>Employee Details</h2>

  <EmployeeCard
    :name="employeeName"
    :department="department"
  />
</template>

```

Update `EmployeeCard.vue`:

```

<script setup>
defineProps({
  name: String,
  department: String
})
</script>

<template>
  <h3>{{ name }}</h3>
  <p>Department: {{ department }}</p>
</template>

```

Explanation:

- `:name` passes the value of `employeeName`.
- `:department` passes the value of `department`.
- The child receives both values through props.

## **Task: Pass an employee object instead of individual properties**

Update `App.vue`:

```

<script setup>
import EmployeeCard from './components/EmployeeCard.vue'

const employee = {
  id: 1,
  name: 'Rahul',
  department: 'IT',
  salary: 45000
}
</script>

<template>
  <EmployeeCard :employee="employee" />
</template>

```

Update `EmployeeCard.vue`:

```

<script setup>
defineProps({
  employee: Object
})
</script>

<template>
  <div>
    <h3>{{ employee.name }}</h3>
    <p>Department: {{ employee.department }}</p>
    <p>Salary: {{ employee.salary }}</p>
  </div>
</template>

```

Explanation:

Instead of passing three separate props, we pass one employee object.

This approach is useful when an employee has many properties.

## **Task: Display multiple employees using&#x20;**`v-for`

Update `App.vue`:

```

<script setup>
import EmployeeCard from './components/EmployeeCard.vue'

const employees = [
  { id: 1, name: 'Rahul', department: 'IT' },
  { id: 2, name: 'Priya', department: 'HR' },
  { id: 3, name: 'Arun', department: 'Finance' }
]
</script>

<template>
  <h2>Employee List</h2>

  <EmployeeCard
    v-for="employee in employees"
    :key="employee.id"
    :employee="employee"
  />
</template>

```

Explanation:

- `v-for` loops through the employees array.
- Each employee is passed to `EmployeeCard`.
- `:key="employee.id"` uniquely identifies each component instance.

You now have three reusable employee cards.

## **Task: Add a Delete button inside EmployeeCard.vue**

Update `EmployeeCard.vue`:

```

<script setup>
defineProps({
  employee: Object
})
</script>

<template>
  <div>
    <h3>{{ employee.name }}</h3>
    <p>Department: {{ employee.department }}</p>

    <button>Delete</button>
  </div>
</template>

```

This creates the button, but it does not delete anything yet.

The child needs to notify the parent when someone clicks Delete.

We'll use `defineEmits()` for that.

## **Task: Emit a delete event with the employee ID**

Update `EmployeeCard.vue`:

```

<script setup>
const props = defineProps({
  employee: Object
})

const emit = defineEmits(['delete'])

function deleteEmployee() {
  emit('delete', props.employee.id)
}
</script>

<template>
  <div>
    <h3>{{ employee.name }}</h3>
    <p>Department: {{ employee.department }}</p>

    <button @click="deleteEmployee">
      Delete
    </button>
  </div>
</template>

```

Understand these lines:

```
const emit = defineEmits(['delete'])
```

Declares the custom event named `delete`.

```
emit('delete', props.employee.id)
```

Sends the event and employee ID to the parent.

Why do we use `props.employee.id`?

Because we declared the props using:

```
const props = defineProps({
  employee: Object
})
```

We can access the received employee through `props.employee`.

## **Task: Listen for delete event and remove employee in App.vue**

Update `App.vue`:

```

<script setup>
import { ref } from 'vue'
import EmployeeCard from './components/EmployeeCard.vue'

const employees = ref([
  { id: 1, name: 'Rahul', department: 'IT' },
  { id: 2, name: 'Priya', department: 'HR' },
  { id: 3, name: 'Arun', department: 'Finance' }
])

function deleteEmployee(id) {
  employees.value = employees.value.filter(
    employee => employee.id !== id
  )
}
</script>

<template>
  <h2>Employee Management System</h2>

  <EmployeeCard
    v-for="employee in employees"
    :key="employee.id"
    :employee="employee"
    @delete="deleteEmployee"
  />
</template>

```

Understand the communication:

1. The user clicks Delete inside `EmployeeCard.vue`.
2. The child emits the `delete` event with the employee ID.
3. `App.vue` listens using `@delete`.
4. The parent's `deleteEmployee()` function receives the ID.
5. `filter()` removes the matching employee.
6. Vue updates the employee list.

This is one of the most important patterns in real Vue development.

## **Task: Create EmployeeForm.vue and emit submitted employee data**

Now let's create a reusable form component.

**EmployeeForm.vue**

```

<script setup>
import { ref } from 'vue'

const employeeName = ref('')
const department = ref('')

const emit = defineEmits(['add-employee'])

function submitForm() {
  if (
    employeeName.value.trim() === '' ||
    department.value === ''
  ) {
    return
  }

  const newEmployee = {
    id: Date.now(),
    name: employeeName.value.trim(),
    department: department.value
  }

  emit('add-employee', newEmployee)

  employeeName.value = ''
  department.value = ''
}
</script>

<template>
  <form @submit.prevent="submitForm">
    <input
      v-model.trim="employeeName"
      placeholder="Employee Name"
    >

    <select v-model="department">
      <option value="">Select Department</option>
      <option value="IT">IT</option>
      <option value="HR">HR</option>
      <option value="Finance">Finance</option>
    </select>

    <button type="submit">Add Employee</button>
  </form>
</template>

```

Explanation:

- `ref()` stores the input values.
- `v-model` connects inputs to reactive variables.
- `submitForm()` checks whether both fields have values.
- `newEmployee` creates an employee object.
- `emit('add-employee', newEmployee)` sends the object to the parent.
- The form fields reset after submission.

**Update App.vue**

```

<script setup>
import { ref } from 'vue'

import EmployeeForm from './components/EmployeeForm.vue'
import EmployeeCard from './components/EmployeeCard.vue'

const employees = ref([
  { id: 1, name: 'Rahul', department: 'IT' },
  { id: 2, name: 'Priya', department: 'HR' },
  { id: 3, name: 'Arun', department: 'Finance' }
])

function addEmployee(employee) {
  employees.value.push(employee)
}

function deleteEmployee(id) {
  employees.value = employees.value.filter(
    employee => employee.id !== id
  )
}
</script>

<template>
  <h1>Employee Management System</h1>

  <h2>Add Employee</h2>

  <EmployeeForm @add-employee="addEmployee" />

  <h2>Employee List</h2>

  <EmployeeCard
    v-for="employee in employees"
    :key="employee.id"
    :employee="employee"
    @delete="deleteEmployee"
  />
</template>

```

Now your application supports:

- Adding employees through a child component.
- Passing employee information from parent to child.
- Deleting employees through child-to-parent communication.
- Reusing the same employee card for every employee.

## **Understand the complete communication flow**

## **Employee Management System**

**App.vue**

Stores and manages employee data

**EmployeeForm.vue**

Child

Emits `add-employee` with employee data

**EmployeeCard.vue**

Child

Receives props and emits `delete` with employee ID

Both children communicate with the parent using custom events. The parent passes employee data to each card through props.

## **Interview revision**

| Interview question         | Answer                                        |
| -------------------------- | --------------------------------------------- |
| What are props?            | Data passed from parent to child.             |
| What are emits?            | Events sent from child to parent.             |
| What is `defineProps()`?   | Declares accepted props.                      |
| What is `defineEmits()`?   | Declares emitted events.                      |
| Why use components?        | Reusability and maintainability.              |
| Can a child modify props?  | It should not directly modify received props. |
| What is one-way data flow? | Parent passes data down to child.             |
| Why use `:key`?            | Helps Vue track rendered items.               |

# **Component Communication and Advanced Props in Vue 3**

In Day 9, you learned:

- Creating reusable components.
- Passing data using props.
- Sending events using `defineEmits()`.
- Parent-to-child communication.
- Child-to-parent communication.

Today, we'll go deeper into how companies structure and communicate between Vue components.

We'll continue using your Employee Management System.

## **Advanced props**

Props allow a parent component to pass data to a child.

In Day 9, you used:

```
defineProps({
  employee: Object
})
```

This works, but real applications often need stricter prop definitions.

For example:

- Employee name must be a string.
- Salary must be a number.
- Employee ID must be a number.
- Department must be provided.
- Status should have a default value.

Vue supports prop validation.

## **Defining prop types**

You can define the expected data type for each prop.

```
<script setup>
defineProps({
  name: String,
  age: Number,
  isActive: Boolean,
  employee: Object,
  skills: Array
})
</script>
```

Supported prop types include:

| Type     | Example                 |
| -------- | ----------------------- |
| String   | `'Rahul'`               |
| Number   | `45000`                 |
| Boolean  | `true`                  |
| Array    | `['Vue', 'JavaScript']` |
| Object   | `{ name: 'Rahul' }`     |
| Function | `() => {}`              |
| Date     | `new Date()`            |

Example parent component:

```
<EmployeeCard
  name="Rahul"
  :age="25"
  :isActive="true"
  :skills="['Vue', 'JavaScript']"
/>
```

Notice:

- `name="Rahul"` passes a string.
- `:age="25"` passes a number.
- `:isActive="true"` passes a Boolean.
- `:skills="['Vue', 'JavaScript']"` passes an array.

Without `:`, the attribute value is a string.

## **Required props**

Sometimes a child component must receive a particular prop.

For example, every employee card must receive employee details.

Use `required: true`.

```
<script setup>
defineProps({
  employee: {
    type: Object,
    required: true
  }
})
</script>

<template>
  <h3>{{ employee.name }}</h3>
  <p>{{ employee.department }}</p>
</template>
```

Here:

- `type: Object` expects an object.
- `required: true` means the parent must provide this prop.

Parent usage:

```
<EmployeeCard :employee="employee" />
```

If the parent does not provide the required prop, Vue displays a development warning.

## **Default prop values**

What happens when the parent does not pass a prop?

You can define a default value.

Example:

```
<script setup>
defineProps({
  status: {
    type: String,
    default: 'Active'
  }
})
</script>

<template>
  <p>Status: {{ status }}</p>
</template>
```

If the parent does not pass `status`, the child displays:

```
Status: Active
```

Parent usage:

```
<EmployeeCard />
```

### **Default values for arrays and objects**

For arrays and objects, use a factory function that returns a new value.

```
defineProps({
  skills: {
    type: Array,
    default: () => []
  },

  employee: {
    type: Object,
    default: () => ({
      name: 'Unknown',
      department: 'Not Assigned'
    })
  }
})
```

Why use `() => []` instead of `[]`?

Each component instance should receive its own array. The factory function creates a fresh array for each instance.

## **Custom prop validation**

You can define rules beyond the basic data type.

Suppose an employee's status must be either `Active` or `Inactive`.

```
<script setup>
defineProps({
  status: {
    type: String,
    validator(value) {
      return ['Active', 'Inactive'].includes(value)
    }
  }
})
</script>

<template>
  <p>{{ status }}</p>
</template>
```

Understand this:

```
validator(value) {
  return ['Active', 'Inactive'].includes(value)
}
```

- `value` is the value passed by the parent.
- `includes()` checks whether the array contains that value.
- The validator returns `true` for accepted values.
- It returns `false` for other values.

Example:

```
<EmployeeCard status="Active" />
```

This passes validation.

```
<EmployeeCard status="Pending" />
```

This produces a development warning.

Important: Prop validation provides warnings during development. It does not automatically prevent invalid data from reaching the component.

## **Combining prop validation rules**

Let's create a more realistic employee card.

**EmployeeCard.vue**

```
<script setup>
defineProps({
  employee: {
    type: Object,
    required: true
  },

  status: {
    type: String,
    default: 'Active',
    validator(value) {
      return ['Active', 'Inactive'].includes(value)
    }
  },

  skills: {
    type: Array,
    default: () => []
  }
})
</script>

<template>
  <div>
    <h3>{{ employee.name }}</h3>

    <p>Department: {{ employee.department }}</p>

    <p>Status: {{ status }}</p>

    <p>Skills: {{ skills.join(', ') }}</p>
  </div>
</template>
```

Parent component:

```
<script setup>
import EmployeeCard from './components/EmployeeCard.vue'

const employee = {
  name: 'Rahul',
  department: 'IT'
}
</script>

<template>
  <EmployeeCard
    :employee="employee"
    status="Active"
    :skills="['Vue', 'JavaScript', 'HTML']"
  />
</template>
```

This component now checks its expected inputs and provides default values where needed.

## **Understanding event payloads**

In Day 9, you emitted an employee ID:

```
emit('delete', props.employee.id)
```

You can also emit multiple pieces of information by passing an object.

For example, suppose a child component needs to notify the parent about an employee status change.

**EmployeeCard.vue**

```
<script setup>
const props = defineProps({
  employee: {
    type: Object,
    required: true
  }
})

const emit = defineEmits(['status-change'])

function changeStatus() {
  const newStatus =
    props.employee.status === 'Active' ? 'Inactive' : 'Active'

  emit('status-change', {
    id: props.employee.id,
    status: newStatus
  })
}
</script>

<template>
  <div>
    <h3>{{ employee.name }}</h3>
    <p>Status: {{ employee.status }}</p>

    <button @click="changeStatus">
      Change Status
    </button>
  </div>
</template>
```

The child emits an object:

```
{
  id: 1,
  status: 'Inactive'
}
```

The parent receives the entire object.

**App.vue**

```
<script setup>
import { ref } from 'vue'
import EmployeeCard from './components/EmployeeCard.vue'

const employees = ref([
  { id: 1, name: 'Rahul', status: 'Active' },
  { id: 2, name: 'Priya', status: 'Inactive' }
])

function updateStatus(payload) {
  const employee = employees.value.find(
    employee => employee.id === payload.id
  )

  if (employee) {
    employee.status = payload.status
  }
}
</script>

<template>
  <EmployeeCard
    v-for="employee in employees"
    :key="employee.id"
    :employee="employee"
    @status-change="updateStatus"
  />
</template>
```

The communication flow:

- Child calculates the new status.
- Child emits `status-change` with an object.
- Parent receives the object as `payload`.
- Parent finds the employee using the ID.
- Parent updates the employee's status.

This is a common pattern in component-based applications.

## **Validating emitted events**

Just as props can have validation, emitted events can also have validation.

Example:

```
<script setup>
const emit = defineEmits({
  delete: (employeeId) => {
    return typeof employeeId === 'number'
  }
})

function deleteEmployee() {
  emit('delete', 101)
}
</script>

<template>
  <button @click="deleteEmployee">
    Delete
  </button>
</template>
```

Here:

- `delete` is the event name.
- The function receives the emitted payload.
- `typeof employeeId === 'number'` checks its type.
- If the validation returns `false`, Vue displays a development warning.

This validation does not block the event.

## **Communication between sibling components**

Suppose your application has two components:

- `EmployeeForm.vue` adds employees.
- `EmployeeList.vue` displays employees.

These components are siblings because they share the same parent.

**App.vue**

Shared parent, owns employee data

**EmployeeForm.vue**

Emits new employee

**EmployeeList.vue**

Receives employee list

The form does not directly modify the list. Both communicate through their shared parent.

The recommended approach is to keep shared data in the parent.

**App.vue**

```
<script setup>
import { ref } from 'vue'

import EmployeeForm from './components/EmployeeForm.vue'
import EmployeeList from './components/EmployeeList.vue'

const employees = ref([
  { id: 1, name: 'Rahul', department: 'IT' },
  { id: 2, name: 'Priya', department: 'HR' }
])

function addEmployee(employee) {
  employees.value.push(employee)
}
</script>

<template>
  <h1>Employee Management System</h1>

  <EmployeeForm @add-employee="addEmployee" />

  <EmployeeList :employees="employees" />
</template>
```

**EmployeeForm.vue**

```
<script setup>
import { ref } from 'vue'

const name = ref('')
const department = ref('')

const emit = defineEmits(['add-employee'])

function submitForm() {
  if (!name.value.trim() || !department.value) {
    return
  }

  emit('add-employee', {
    id: Date.now(),
    name: name.value.trim(),
    department: department.value
  })

  name.value = ''
  department.value = ''
}
</script>

<template>
  <form @submit.prevent="submitForm">
    <input v-model.trim="name" placeholder="Employee Name">

    <select v-model="department">
      <option value="">Select Department</option>
      <option value="IT">IT</option>
      <option value="HR">HR</option>
      <option value="Finance">Finance</option>
    </select>

    <button type="submit">Add Employee</button>
  </form>
</template>
```

**EmployeeList.vue**

```
<script setup>
defineProps({
  employees: {
    type: Array,
    required: true
  }
})
</script>

<template>
  <div>
    <h2>Employee List</h2>

    <p v-if="employees.length === 0">
      No employees found.
    </p>

    <div
      v-for="employee in employees"
      :key="employee.id"
    >
      {{ employee.name }} - {{ employee.department }}
    </div>
  </div>
</template>
```

Understand the flow:

- The form emits a new employee object.
- The parent receives it.
- The parent adds it to the reactive array.
- The parent passes the updated array to the list component.
- The list automatically displays the new employee.

This is called lifting shared state to the common parent.

## **Understanding&#x20;**`$attrs`**&#x20;and fallthrough attributes**

Suppose you create a reusable button component.

You want to use it like this:

```
<CustomButton
  class="save-button"
  disabled
  @click="saveEmployee"
>
  Save Employee
</CustomButton>
```

Where should the `class`, `disabled`, and `@click` go?

Vue supports fallthrough attributes. Attributes that are not declared as props or emitted events are generally passed to a component's root element automatically.

**CustomButton.vue**

```
<template>
  <button class="custom-button">
    <slot />
  </button>
</template>

<style scoped>
.custom-button {
  padding: 10px 16px;
  border-radius: 5px;
}
</style>
```

The parent can use:

```
<CustomButton
  class="save-button"
  disabled
  @click="saveEmployee"
>
  Save Employee
</CustomButton>
```

With a single root element, Vue automatically applies these fallthrough attributes to the root button.

The result:

- The `save-button` class is applied.
- The button becomes disabled.
- The click listener is attached to the button.

`$attrs` gives you access to these attributes when you need to control where they are applied.

For example:

```
<script setup>
defineOptions({
  inheritAttrs: false
})
</script>

<template>
  <div class="button-wrapper">
    <button v-bind="$attrs">
      Save Employee
    </button>
  </div>
</template>
```

Here:

- `inheritAttrs: false` disables automatic attribute inheritance.
- `$attrs` contains the undeclared attributes.
- `v-bind="$attrs"` applies them to the button instead of the root `div`.

This is useful when building reusable UI components.

## **Interview questions**

**What is prop validation?**

Prop validation checks whether a component receives data in the expected format and type.

**What is a required prop?**

A prop that the parent must provide.

```
employee: {
  type: Object,
  required: true
}
```

**What is a default prop value?**

A fallback value used when the parent does not provide that prop.

```
status: {
  type: String,
  default: 'Active'
}
```

**Why do we use a factory function for object and array defaults?**

To create a separate object or array for each component instance.

**What is a custom prop validator?**

A function that checks whether a prop value follows a specific rule.

**Can we emit an object from a child component?**

Yes. You can send an object as the event payload.

```
emit('status-change', {
  id: 1,
  status: 'Inactive'
})
```

**How do sibling components communicate?**

They communicate through their common parent. One child emits an event, the parent updates shared data, and passes the updated data to the other child through props.

**What is&#x20;**`$attrs`**?**

It contains attributes and listeners that were not declared as props or emitted events.

**What are fallthrough attributes?**

Attributes automatically passed to a component's root element when they are not declared as props or emitted events.

**What is the difference between props and&#x20;**`$attrs`**?**

- Props are explicitly declared inputs.
- `$attrs` contains undeclared attributes and listeners.

## **Practice tasks**

Use your Employee Management System.

Create an employee prop with Object type and required: true.

Create a status prop with default value Active.

Create a skills prop with an empty array as its default value.

Create a custom validator allowing only Active and Inactive statuses.

Emit a status-change event with employee ID and new status.

Validate the emitted event payload to check whether the employee ID is a number.

Create EmployeeForm.vue and EmployeeList.vue as sibling components.

Communicate between the sibling components through App.vue.

Create a CustomButton.vue component that accepts fallthrough attributes.

## **Revision**

| Concept                | Purpose                             |
| ---------------------- | ----------------------------------- |
| Prop types             | Define expected data types          |
| `required`             | Make a prop mandatory               |
| `default`              | Provide a fallback value            |
| `validator`            | Check custom prop rules             |
| `defineEmits()`        | Declare component events            |
| Event payload          | Send data with an event             |
| Sibling communication  | Communicate through a common parent |
| `$attrs`               | Access undeclared attributes        |
| Fallthrough attributes | Pass attributes to the root element |

# **Complete solutions**

Here are the solutions for all nine practice tasks. They cover prop validation, default values, custom validators, emitted events, sibling communication, and `$attrs`.

## **Task: Define props with types**

`EmployeeCard.vue`

```
<script setup>
defineProps({
  name: String,
  age: Number,
  isActive: Boolean,
  employee: Object,
  skills: Array
})
</script>

<template>
  <div>
    <h3>{{ name }}</h3>
    <p>Age: {{ age }}</p>
    <p>Active: {{ isActive }}</p>
    <p>Department: {{ employee.department }}</p>

    <ul>
      <li v-for="skill in skills" :key="skill">
        {{ skill }}
      </li>
    </ul>
  </div>
</template>
```

Parent usage:

```
<EmployeeCard
  name="Rahul"
  :age="25"
  :is-active="true"
  :employee="{ department: 'IT' }"
  :skills="['Vue', 'JavaScript']"
/>
```

Use `:` when passing JavaScript values such as numbers, booleans, objects, and arrays.

## **Task: Make a prop required**

```
<script setup>
defineProps({
  employeeName: {
    type: String,
    required: true
  }
})
</script>

<template>
  <h2>{{ employeeName }}</h2>
</template>
```

The parent must provide `employeeName`.

```
<EmployeeCard employee-name="Rahul" />
```

If the parent does not provide it, Vue displays a development warning.

## **Task: Set default prop values**

```
<script setup>
defineProps({
  department: {
    type: String,
    default: 'General'
  },

  salary: {
    type: Number,
    default: 25000
  },

  skills: {
    type: Array,
    default: () => []
  }
})
</script>

<template>
  <div>
    <p>Department: {{ department }}</p>
    <p>Salary: {{ salary }}</p>

    <ul>
      <li v-for="skill in skills" :key="skill">
        {{ skill }}
      </li>
    </ul>
  </div>
</template>
```

Important:

- String and Number defaults can be direct values.
- Object and Array defaults should use factory functions such as `() => []`.
- Each component instance gets its own array.

## **Task: Validate a prop using a custom validator**

```
<script setup>
defineProps({
  status: {
    type: String,
    required: true,

    validator(value) {
      return ['Active', 'Inactive', 'On Leave'].includes(value)
    }
  }
})
</script>

<template>
  <p>Status: {{ status }}</p>
</template>
```

Valid values:

```
'Active'
'Inactive'
'On Leave'
```

An unsupported value triggers a development warning.

## **Task: Combine multiple prop validation rules**

`EmployeeCard.vue`

```
<script setup>
defineProps({
  employee: {
    type: Object,
    required: true
  },

  salary: {
    type: Number,
    required: true,
    default: 30000,
    validator(value) {
      return value >= 10000
    }
  },

  department: {
    type: String,
    default: 'IT',
    validator(value) {
      return ['IT', 'HR', 'Finance', 'Sales'].includes(value)
    }
  }
})
</script>

<template>
  <div>
    <h3>{{ employee.name }}</h3>
    <p>Salary: {{ salary }}</p>
    <p>Department: {{ department }}</p>
  </div>
</template>
```

Note: `required: true` and `default` are usually alternatives. A required prop should be supplied by the parent, so the default is unnecessary here. In real code, remove either `required` or `default` according to the intended behavior.

## **Task: Emit an event with an object payload**

`EmployeeCard.vue`

```
<script setup>
const emit = defineEmits(['update-status'])

const props = defineProps({
  employee: {
    type: Object,
    required: true
  }
})

function toggleStatus() {
  emit('update-status', {
    id: props.employee.id,
    status: !props.employee.isActive
  })
}
</script>

<template>
  <div>
    <h3>{{ employee.name }}</h3>

    <p>
      Status: {{ employee.isActive ? 'Active' : 'Inactive' }}
    </p>

    <button @click="toggleStatus">
      Toggle Status
    </button>
  </div>
</template>
```

Parent component:

```
<script setup>
import { ref } from 'vue'
import EmployeeCard from './components/EmployeeCard.vue'

const employees = ref([
  { id: 1, name: 'Rahul', isActive: true },
  { id: 2, name: 'Priya', isActive: false }
])

function updateEmployeeStatus(data) {
  const employee = employees.value.find(emp => emp.id === data.id)

  if (employee) {
    employee.isActive = data.status
  }
}
</script>

<template>
  <EmployeeCard
    v-for="employee in employees"
    :key="employee.id"
    :employee="employee"
    @update-status="updateEmployeeStatus"
  />
</template>
```

The child sends the employee ID and new status. The parent updates the employee data.

## **Task: Validate emitted events**

```
<script setup>
const emit = defineEmits({
  delete: (employeeId) => {
    return typeof employeeId === 'number'
  }
})

function deleteEmployee(id) {
  emit('delete', id)
}
</script>

<template>
  <button @click="deleteEmployee(101)">
    Delete Employee
  </button>
</template>
```

The validator checks whether the emitted ID is a number.

If the value is invalid, Vue displays a development warning. It does not automatically block the event.

## **Task: Communicate between sibling components**

The correct approach is to communicate through their common parent.

PROJECT STRUCTURE

```
src/
├── components/
│   ├── EmployeeForm.vue
│   └── EmployeeList.vue
└── App.vue
```

`EmployeeForm.vue`

```
<script setup>
import { ref } from 'vue'

const name = ref('')
const department = ref('IT')

const emit = defineEmits(['add-employee'])

function addEmployee() {
  if (!name.value.trim()) {
    return
  }

  const newEmployee = {
    id: Date.now(),
    name: name.value,
    department: department.value
  }

  emit('add-employee', newEmployee)

  name.value = ''
  department.value = 'IT'
}
</script>

<template>
  <form @submit.prevent="addEmployee">
    <input
      v-model="name"
      placeholder="Employee name"
    />

    <select v-model="department">
      <option>IT</option>
      <option>HR</option>
      <option>Finance</option>
    </select>

    <button type="submit">Add Employee</button>
  </form>
</template>
```

`EmployeeList.vue`

```
<script setup>
defineProps({
  employees: {
    type: Array,
    required: true
  }
})
</script>

<template>
  <div>
    <h2>Employee List</h2>

    <p v-if="employees.length === 0">
      No employees found.
    </p>

    <ul>
      <li
        v-for="employee in employees"
        :key="employee.id"
      >
        {{ employee.name }} - {{ employee.department }}
      </li>
    </ul>
  </div>
</template>
```

`App.vue`

```
<script setup>
import { ref } from 'vue'

import EmployeeForm from './components/EmployeeForm.vue'
import EmployeeList from './components/EmployeeList.vue'

const employees = ref([
  {
    id: 1,
    name: 'Rahul',
    department: 'IT'
  },
  {
    id: 2,
    name: 'Priya',
    department: 'HR'
  }
])

function addEmployee(employee) {
  employees.value.push(employee)
}
</script>

<template>
  <div>
    <h1>Employee Management System</h1>

    <EmployeeForm @add-employee="addEmployee" />

    <EmployeeList :employees="employees" />
  </div>
</template>
```

**Understand the data flow:**

1. EmployeeForm emits the new employee.
2. App.vue receives the event.
3. App.vue updates the employees array.
4. EmployeeList receives the updated array through props.
5. Vue updates the displayed list.

This is the standard parent-mediated communication pattern.

## **Task: Use&#x20;**`$attrs`**&#x20;to pass attributes to a child element**

`CustomInput.vue`

```
<script setup>
defineOptions({
  inheritAttrs: false
})
</script>

<template>
  <div class="input-wrapper">
    <label>Employee Name</label>

    <input
      type="text"
      v-bind="$attrs"
    />
  </div>
</template>

<style scoped>
.input-wrapper {
  display: flex;
  flex-direction: column;
  gap: 8px;
}
</style>
```

Parent component:

```
<script setup>
import CustomInput from './components/CustomInput.vue'
</script>

<template>
  <CustomInput
    placeholder="Enter employee name"
    required
    maxlength="30"
    class="employee-input"
  />
</template>
```

Explanation:

- `$attrs` contains attributes and listeners that were passed to the component but were not declared as props or emitted events.
- `inheritAttrs: false` prevents Vue from automatically placing those attributes on the component's root element.
- `v-bind="$attrs"` forwards them to the actual input element.

This is useful when building reusable form components.

# **Slots in Vue 3**

Today you'll learn how to pass HTML content from a parent component into a child component.

Slots help you build reusable components without hardcoding all their content.

## **Why do we need slots?**

Suppose you have an Employee Management System.

You want to display different types of cards:

- Employee details card.
- Department card.
- Salary summary card.

All three cards share the same outer design, but their inner content differs.

Instead of creating three separate card components, you can create one reusable component using slots.

## **Default slot**

A default slot allows the parent to pass content into a child component.

**Create&#x20;**`BaseCard.vue`

```
<template>
  <div class="card">
    <slot></slot>
  </div>
</template>

<style scoped>
.card {
  padding: 20px;
  border: 1px solid #ccc;
  border-radius: 8px;
  margin-bottom: 15px;
}
</style>
```

Understand this:

```
<slot></slot>
```

This tells Vue:

"Display the content provided by the parent at this location."

**Use it in&#x20;**`App.vue`

```
<script setup>
import BaseCard from './components/BaseCard.vue'
</script>

<template>
  <BaseCard>
    <h2>Employee Details</h2>
    <p>Name: Rahul</p>
    <p>Department: IT</p>
  </BaseCard>

  <BaseCard>
    <h2>Salary Details</h2>
    <p>Monthly Salary: ₹45,000</p>
  </BaseCard>
</template>
```

Both cards use the same `BaseCard.vue` component.

But their content differs.

**Rendered result**

**Employee Details**\
Name: Rahul

Department: IT

**Salary Details**\
Monthly Salary: ₹45,000

## **Fallback content in slots**

What happens when the parent does not provide any content?

You can define default content inside the slot.

```
<template>
  <div class="card">
    <slot>
      <p>No content provided.</p>
    </slot>
  </div>
</template>
```

Parent usage:

```
<BaseCard>
  <h2>Employee Details</h2>
</BaseCard>

<BaseCard></BaseCard>
```

The first card displays `Employee Details`.

The second card displays `No content provided.`

Fallback content appears only when the parent does not provide slot content.

## **Named slots**

A component sometimes needs multiple content areas.

For example, an employee card might have:

- Header
- Main content
- Footer

A default slot alone does not identify these separate areas.

Named slots solve this problem.

**Create&#x20;**`EmployeeCard.vue`

```
<template>
  <div class="employee-card">

    <div class="card-header">
      <slot name="header"></slot>
    </div>

    <div class="card-body">
      <slot></slot>
    </div>

    <div class="card-footer">
      <slot name="footer"></slot>
    </div>

  </div>
</template>
```

Here:

- `name="header"` defines the header slot.
- `<slot></slot>` defines the default slot.
- `name="footer"` defines the footer slot.

**Use it in&#x20;**`App.vue`

```
<script setup>
import EmployeeCard from './components/EmployeeCard.vue'
</script>

<template>
  <EmployeeCard>

    <template #header>
      <h2>Rahul</h2>
    </template>

    <p>Department: IT</p>
    <p>Salary: ₹45,000</p>

    <template #footer>
      <button>View Profile</button>
    </template>

  </EmployeeCard>
</template>
```

`#header` is shorthand for `v-slot:header`.

`#footer` is shorthand for `v-slot:footer`.

The content without a named template goes into the default slot.

**Rendered result**

## **Rahul**

Department: IT

Salary: ₹45,000

View Profile

## **Scoped slots**

This is one of the most important slot concepts.

Suppose `EmployeeCard.vue` owns the employee data.

```
<script setup>
const employee = {
  name: 'Rahul',
  department: 'IT',
  salary: 45000
}
</script>

<template>
  <div class="employee-card">
    <slot :employee="employee"></slot>
  </div>
</template>
```

Notice this line:

```
<slot :employee="employee"></slot>
```

The child component sends its employee data through the slot.

The parent receives it using `v-slot`.

**Parent component**

```
<template>
  <EmployeeCard>
    <template #default="slotProps">

      <h2>{{ slotProps.employee.name }}</h2>

      <p>
        Department: {{ slotProps.employee.department }}
      </p>

      <p>
        Salary: ₹{{ slotProps.employee.salary }}
      </p>

    </template>
  </EmployeeCard>
</template>
```

Understand the data flow:

1. EmployeeCard.vue owns the employee object.
2. The child exposes it using `:employee="employee"`.
3. The parent receives it through `#default="slotProps"`.
4. The parent displays the employee information.

The parent controls how the data looks. The child provides the data.

You can also destructure the slot props:

```
<EmployeeCard>
  <template #default="{ employee }">
    <h2>{{ employee.name }}</h2>
    <p>{{ employee.department }}</p>
  </template>
</EmployeeCard>
```

This is called a scoped slot.

## **Real workplace example: reusable button**

You might need buttons throughout your application.

Instead of repeating the same button styling, create one reusable component.

**Create&#x20;**`BaseButton.vue`

```
<template>
  <button class="base-button">
    <slot>Click Me</slot>
  </button>
</template>

<style scoped>
.base-button {
  padding: 10px 16px;
  background-color: #2563eb;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}
</style>
```

Use it:

```
<script setup>
import BaseButton from './components/BaseButton.vue'
</script>

<template>
  <BaseButton>Add Employee</BaseButton>

  <BaseButton>Delete Employee</BaseButton>

  <BaseButton>Update Employee</BaseButton>

  <BaseButton></BaseButton>
</template>
```

All four buttons share the same styling.

The last button displays the fallback text `Click Me`.

## **Slot types revision**

| Slot type    | Purpose                             |
| ------------ | ----------------------------------- |
| Default slot | Pass general content                |
| Named slot   | Pass content into specific sections |
| Scoped slot  | Receive data exposed by the child   |

## **Interview questions and answers**

**What is a slot in Vue?**

A slot allows a parent component to pass content into a child component.

**What is a named slot?**

A named slot allows a component to define multiple content areas using names such as `header`, `body`, and `footer`.

**What is a scoped slot?**

A scoped slot allows a child component to expose its data to the parent through slot props.

**What is fallback content?**

Fallback content is the default content displayed when the parent does not provide slot content.

**What is the difference between props and slots?**

- Props pass data from parent to child.
- Slots pass content from parent to child.
- Scoped slots allow the child to expose data through the slot to the parent.

## **Practice tasks**

Use your Employee Management System project.

**Task: Default slot**

Create `BaseCard.vue` with a default slot. Use it to display employee details.

**Task: Fallback content**

Add fallback content saying `No employee information available` when the parent provides no content.

**Task: Named slots**

Create an employee card with three named areas:

- Header: Employee name.
- Body: Department and salary.
- Footer: View Profile button.

**Task: Multiple cards**

Use the same `BaseCard.vue` component to display employee information and department information.

**Task: Scoped slot**

Create `EmployeeCard.vue` with an employee object. Expose that object through a slot prop and display its name and department in the parent.

**Task: Scoped slot destructuring**

Rewrite the previous task using:

```
<template #default="{ employee }">
```

**Task: Reusable button**

Create `BaseButton.vue` with a default slot and fallback text. Use it for Add, Update, and Delete buttons.

**Task: Real workplace component**

Create a reusable `DashboardCard.vue` with:

- A named header slot.
- A default body slot.
- A named footer slot.

Use it to display Total Employees and Total Salary.

# **Complete solutions**

Here are all eight solutions for the Vue 3 slot exercises.

## **Default slot**

Create `BaseCard.vue`.

```
<template>
  <div class="card">
    <slot></slot>
  </div>
</template>

<style scoped>
.card {
  padding: 20px;
  border: 1px solid #ccc;
  border-radius: 8px;
  margin-bottom: 15px;
}
</style>
```

Use it in `App.vue`.

```
<script setup>
import BaseCard from './components/BaseCard.vue'
</script>

<template>
  <BaseCard>
    <h2>Rahul</h2>
    <p>Department: IT</p>
    <p>Salary: ₹45,000</p>
  </BaseCard>
</template>
```

The parent provides the content. The child decides where to display it.

## **Fallback content**

Update `BaseCard.vue`.

```
<template>
  <div class="card">
    <slot>
      <p>No employee information available.</p>
    </slot>
  </div>
</template>
```

Use it in `App.vue`.

```
<template>
  <BaseCard>
    <h2>Rahul</h2>
    <p>Department: IT</p>
  </BaseCard>

  <BaseCard></BaseCard>
</template>
```

The first card displays Rahul's information.

The second card displays the fallback message because the parent provides no content.

## **Named slots**

Create `EmployeeCard.vue`.

```
<template>
  <div class="employee-card">

    <div class="card-header">
      <slot name="header"></slot>
    </div>

    <div class="card-body">
      <slot name="body"></slot>
    </div>

    <div class="card-footer">
      <slot name="footer"></slot>
    </div>

  </div>
</template>

<style scoped>
.employee-card {
  border: 1px solid #ccc;
  border-radius: 8px;
  padding: 16px;
}

.card-header {
  border-bottom: 1px solid #ddd;
  padding-bottom: 10px;
}

.card-body {
  padding: 15px 0;
}

.card-footer {
  border-top: 1px solid #ddd;
  padding-top: 10px;
}
</style>
```

Use it in `App.vue`.

```
<script setup>
import EmployeeCard from './components/EmployeeCard.vue'
</script>

<template>
  <EmployeeCard>

    <template #header>
      <h2>Rahul</h2>
    </template>

    <template #body>
      <p>Department: IT</p>
      <p>Salary: ₹45,000</p>
    </template>

    <template #footer>
      <button>View Profile</button>
    </template>

  </EmployeeCard>
</template>
```

Remember:

- `#header` targets the header slot.
- `#body` targets the body slot.
- `#footer` targets the footer slot.

## **Multiple cards using one component**

Use the same `BaseCard.vue` for different types of content.

`App.vue`

```
<script setup>
import BaseCard from './components/BaseCard.vue'
</script>

<template>
  <BaseCard>
    <h2>Employee Information</h2>
    <p>Name: Rahul</p>
    <p>Department: IT</p>
  </BaseCard>

  <BaseCard>
    <h2>Department Information</h2>
    <p>Department: Finance</p>
    <p>Total Employees: 12</p>
  </BaseCard>
</template>
```

You don't need separate components for employee and department cards because their outer structure is the same.

## **Scoped slot**

Create `EmployeeCard.vue`.

```
<script setup>
const employee = {
  id: 101,
  name: 'Rahul',
  department: 'IT',
  salary: 45000
}
</script>

<template>
  <div class="employee-card">
    <slot :employee="employee"></slot>
  </div>
</template>
```

Use it in `App.vue`.

```
<script setup>
import EmployeeCard from './components/EmployeeCard.vue'
</script>

<template>
  <EmployeeCard>
    <template #default="slotProps">

      <h2>{{ slotProps.employee.name }}</h2>

      <p>
        Department: {{ slotProps.employee.department }}
      </p>

      <p>
        Salary: ₹{{ slotProps.employee.salary }}
      </p>

    </template>
  </EmployeeCard>
</template>
```

Understand the important line:

```
<slot :employee="employee"></slot>
```

The child exposes its employee object.

The parent receives it through `slotProps`.

The parent controls how the employee information appears.

## **Scoped slot with destructuring**

You can simplify the previous solution.

```
<script setup>
const employee = {
  id: 101,
  name: 'Rahul',
  department: 'IT',
  salary: 45000
}
</script>

<template>
  <div>
    <slot :employee="employee"></slot>
  </div>
</template>
```

Parent:

```
<template>
  <EmployeeCard>

    <template #default="{ employee }">

      <h2>{{ employee.name }}</h2>

      <p>Department: {{ employee.department }}</p>

      <p>Salary: ₹{{ employee.salary }}</p>

    </template>

  </EmployeeCard>
</template>
```

Instead of writing `slotProps.employee`, you directly access `employee`.

Both approaches work.

## **Reusable button**

Create `BaseButton.vue`.

```
<template>
  <button class="base-button">
    <slot>Click Me</slot>
  </button>
</template>

<style scoped>
.base-button {
  padding: 10px 16px;
  background-color: #2563eb;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  margin-right: 8px;
}
</style>
```

Use it in `App.vue`.

```
<script setup>
import BaseButton from './components/BaseButton.vue'
</script>

<template>
  <BaseButton>Add Employee</BaseButton>

  <BaseButton>Update Employee</BaseButton>

  <BaseButton>Delete Employee</BaseButton>

  <BaseButton></BaseButton>
</template>
```

All buttons share the same styling.

The last button displays `Click Me`.

In a real application, you would also pass click events and button attributes to this reusable component.

## **Real workplace component: DashboardCard**

Create `DashboardCard.vue`.

```
<template>
  <div class="dashboard-card">

    <div class="card-header">
      <slot name="header"></slot>
    </div>

    <div class="card-body">
      <slot></slot>
    </div>

    <div class="card-footer">
      <slot name="footer"></slot>
    </div>

  </div>
</template>

<style scoped>
.dashboard-card {
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 20px;
  margin-bottom: 15px;
}

.card-header {
  font-size: 18px;
  font-weight: bold;
}

.card-body {
  font-size: 28px;
  padding: 12px 0;
}

.card-footer {
  color: #666;
  font-size: 13px;
}
</style>
```

Use it in `App.vue`.

```
<script setup>
import DashboardCard from './components/DashboardCard.vue'

const totalEmployees = 25
const totalSalary = 1250000
</script>

<template>
  <h1>Employee Dashboard</h1>

  <DashboardCard>

    <template #header>
      Total Employees
    </template>

    <h2>{{ totalEmployees }}</h2>

    <template #footer>
      Employees currently registered
    </template>

  </DashboardCard>

  <DashboardCard>

    <template #header>
      Total Salary
    </template>

    <h2>₹{{ totalSalary }}</h2>

    <template #footer>
      Combined monthly salary
    </template>

  </DashboardCard>

</template>
```

Both dashboard cards use the same component.

Only their content changes.

# **Vue Router in Vue 3**

Today you'll learn how to create multiple pages in your Employee Management System.

Until now, most of our examples displayed everything inside `App.vue`.

Real applications have separate pages, such as:

- Dashboard
- Employee List
- Add Employee
- Employee Details
- Settings

Vue Router manages navigation between these pages.

## **What is routing?**

Routing means displaying different components based on the URL.

For example:

| URL              | Page             |
| ---------------- | ---------------- |
| `/`              | Dashboard        |
| `/employees`     | Employee List    |
| `/employees/add` | Add Employee     |
| `/employees/101` | Employee Details |
| `/settings`      | Settings         |

When you visit `/employees`, Vue Router displays the Employee List component.

When you visit `/settings`, it displays the Settings component.

The browser does not need to reload the entire application for each navigation.

## **Install Vue Router**

Open your project terminal in VS Code.

Run:

```
npm install vue-router
```

This installs Vue Router into your project.

You can verify it in `package.json`.

```
{
  "dependencies": {
    "vue": "...",
    "vue-router": "..."
  }
}
```

## **Understand the project structure**

Create the following folders and files.

```
src/
├── components/
│   └── Navbar.vue
│
├── views/
│   ├── Dashboard.vue
│   ├── EmployeeList.vue
│   ├── AddEmployee.vue
│   ├── EmployeeDetails.vue
│   └── Settings.vue
│
├── router/
│   └── index.js
│
├── App.vue
└── main.js
```

Understand the difference:

- `components/` contains reusable UI components.
- `views/` contains page-level components.
- `router/index.js` defines application routes.
- `main.js` initializes the Vue application.

## **Create your first page components**

`Dashboard.vue`

```
<template>
  <div>
    <h1>Dashboard</h1>
    <p>Welcome to Employee Management System.</p>
  </div>
</template>
```

`EmployeeList.vue`

```
<template>
  <div>
    <h1>Employee List</h1>
    <p>Display all employees here.</p>
  </div>
</template>
```

`AddEmployee.vue`

```
<template>
  <div>
    <h1>Add Employee</h1>
    <p>Add a new employee here.</p>
  </div>
</template>
```

`EmployeeDetails.vue`

```
<template>
  <div>
    <h1>Employee Details</h1>
    <p>Display employee information here.</p>
  </div>
</template>
```

`Settings.vue`

```
<template>
  <div>
    <h1>Settings</h1>
    <p>Manage application settings here.</p>
  </div>
</template>
```

These are simple page components for now.

## **Configure Vue Router**

Open `src/router/index.js`.

```
import { createRouter, createWebHistory } from 'vue-router'

import Dashboard from '../views/Dashboard.vue'
import EmployeeList from '../views/EmployeeList.vue'
import AddEmployee from '../views/AddEmployee.vue'
import EmployeeDetails from '../views/EmployeeDetails.vue'
import Settings from '../views/Settings.vue'

const routes = [
  {
    path: '/',
    component: Dashboard
  },
  {
    path: '/employees',
    component: EmployeeList
  },
  {
    path: '/employees/add',
    component: AddEmployee
  },
  {
    path: '/employees/:id',
    component: EmployeeDetails
  },
  {
    path: '/settings',
    component: Settings
  }
]

const router = createRouter({
  history: createWebHistory(),
  routes
})

export default router
```

Let's understand this code.

**Import router functions**

```
import { createRouter, createWebHistory } from 'vue-router'
```

- `createRouter()` creates the router instance.
- `createWebHistory()` enables clean URLs using browser history.

**Define routes**

```
const routes = [
  {
    path: '/',
    component: Dashboard
  },
  {
    path: '/employees',
    component: EmployeeList
  }
]
```

Each route connects a URL to a component.

For example:

```
{
  path: '/employees',
  component: EmployeeList
}
```

When the URL becomes `/employees`, Vue Router displays `EmployeeList.vue`.

**Create the router**

```
const router = createRouter({
  history: createWebHistory(),
  routes
})
```

This combines your route definitions and browser history configuration.

**Export the router**

```
export default router
```

This allows `main.js` to import and use the router.

## **Register Vue Router in main.js**

Open `src/main.js`.

```
import { createApp } from 'vue'
import App from './App.vue'
import router from './router'

createApp(App)
  .use(router)
  .mount('#app')
```

Understand:

```
.use(router)
```

This registers Vue Router with your Vue application.

Without registering it, your application won't use the configured routes.

## **RouterView**

Now open `App.vue`.

```
<template>
  <div>
    <h1>Employee Management System</h1>

    <RouterView />
  </div>
</template>
```

`RouterView` is where the currently matched page component appears.

For example:

- URL `/` displays Dashboard.
- URL `/employees` displays Employee List.
- URL `/settings` displays Settings.

You don't need to import `RouterView` manually when using the router plugin.

## **RouterLink**

How do users move between pages?

Use `RouterLink`.

Create `Navbar.vue`.

```
<template>
  <nav>
    <RouterLink to="/">Dashboard</RouterLink>

    <RouterLink to="/employees">Employees</RouterLink>

    <RouterLink to="/employees/add">Add Employee</RouterLink>

    <RouterLink to="/settings">Settings</RouterLink>
  </nav>
</template>
```

Add it to `App.vue`.

```
<script setup>
import Navbar from './components/Navbar.vue'
</script>

<template>
  <div>
    <h1>Employee Management System</h1>

    <Navbar />

    <RouterView />
  </div>
</template>
```

Now your application has navigation links.

**RouterLink vs normal anchor tag**

Normal HTML:

```
<a href="/employees">Employees</a>
```

Vue Router:

```
<RouterLink to="/employees">Employees</RouterLink>
```

The key difference:

- A normal anchor typically triggers a full page navigation.
- `RouterLink` performs client-side navigation without reloading the whole application.

## **Dynamic routes**

Suppose you have 100 employees.

You don't need to create 100 separate detail pages.

Instead, use one dynamic route.

```
{
  path: '/employees/:id',
  component: EmployeeDetails
}
```

Here, `:id` is a dynamic route parameter.

Examples:

```
/employees/101
/employees/102
/employees/103
```

All three URLs display the same `EmployeeDetails.vue` component.

Only the ID changes.

**Read the route parameter**

`EmployeeDetails.vue`

```
<script setup>
import { useRoute } from 'vue-router'

const route = useRoute()

console.log(route.params.id)
</script>

<template>
  <div>
    <h1>Employee Details</h1>

    <p>Employee ID: {{ route.params.id }}</p>
  </div>
</template>
```

Understand:

```
const route = useRoute()
```

`useRoute()` gives you access to the current route information.

```
route.params.id
```

This reads the ID from the URL.

For `/employees/101`, the value is the string `"101"`.

Remember: route parameters are strings by default. Convert them when you need numeric comparisons.

## **Programmatic navigation**

Sometimes you need to navigate after performing an action.

Example:

After adding an employee, automatically navigate to the employee list.

Use `useRouter()`.

`AddEmployee.vue`

```
<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()

const employeeName = ref('')

function addEmployee() {
  if (!employeeName.value.trim()) {
    return
  }

  console.log('Employee added:', employeeName.value)

  router.push('/employees')
}
</script>

<template>
  <div>
    <h1>Add Employee</h1>

    <input
      v-model="employeeName"
      placeholder="Enter employee name"
    />

    <button @click="addEmployee">
      Save Employee
    </button>
  </div>
</template>
```

Understand the difference:

```
const route = useRoute()
```

Reads information about the current route.

```
const router = useRouter()
```

Controls navigation.

```
router.push('/employees')
```

Navigates to the Employee List page and adds a history entry.

You can also navigate using a named route, which we'll cover in a later example.

## **Route guards**

Route guards control whether users are allowed to access a route.

Example:

You want only logged-in users to access the Settings page.

Add a `beforeEach` guard in `router/index.js`.

```
router.beforeEach((to, from) => {
  const isLoggedIn = false

  if (to.path === '/settings' && !isLoggedIn) {
    return '/'
  }
})
```

Understand:

- `to` represents the destination route.
- `from` represents the current route.
- `isLoggedIn` represents the login status.
- Returning `'/'` redirects the user to the Dashboard.
- Returning nothing allows navigation to continue.

This example uses a fixed login value to demonstrate the concept. A real application checks authentication state from a proper authentication system.

You can also define guards directly on individual routes using `beforeEnter`.

## **Summary**

| Concept              | Purpose                          |
| -------------------- | -------------------------------- |
| `createRouter()`     | Creates the router               |
| `createWebHistory()` | Enables clean browser URLs       |
| `RouterLink`         | Navigates between pages          |
| `RouterView`         | Displays the current page        |
| `useRoute()`         | Reads current route information  |
| `useRouter()`        | Performs programmatic navigation |
| `route.params`       | Reads dynamic route parameters   |
| `router.push()`      | Navigates to another route       |
| `beforeEach()`       | Controls navigation globally     |

## **Interview questions**

**What is Vue Router?**

Vue Router is the official routing library for Vue applications. It maps URLs to components.

**What is the difference between RouterLink and RouterView?**

- `RouterLink` provides navigation.
- `RouterView` displays the matched component.

**What is a dynamic route?**

A route containing a parameter, such as `/employees/:id`.

**What is the difference between useRoute and useRouter?**

- `useRoute()` accesses current route information.
- `useRouter()` accesses router methods for navigation.

**What is a navigation guard?**

A function that controls whether navigation proceeds, redirects, or gets cancelled.

**What is the difference between router.push() and router.replace()?**

- `router.push()` adds a new browser history entry.
- `router.replace()` replaces the current history entry.

## **Practice tasks**

Use your existing Employee Management System project.

- Task: Install Vue Router and configure it in `main.js`.
- Task: Create Dashboard, Employee List, Add Employee, and Settings pages.
- Task: Configure routes for all four pages.
- Task: Create a Navbar using `RouterLink`.
- Task: Display the selected page using `RouterView`.
- Task: Create a dynamic route `/employees/:id`.
- Task: Display the employee ID using `useRoute()`.
- Task: After clicking Save Employee, navigate to `/employees` using `router.push()`.
- Task: Create a global route guard that redirects unauthenticated users away from Settings.
- Task: Explain the difference between `useRoute()`, `useRouter()`, `RouterLink`, and `RouterView`.

# **Complete solutions**

We'll implement all ten tasks in your Employee Management System.

## **Install Vue Router**

Open the VS Code terminal inside your project folder.

```
npm install vue-router
```

Start your development server:

```
npm run dev
```

## **Create the project structure**

```
src/
├── components/
│   └── Navbar.vue
│
├── views/
│   ├── Dashboard.vue
│   ├── EmployeeList.vue
│   ├── AddEmployee.vue
│   ├── EmployeeDetails.vue
│   └── Settings.vue
│
├── router/
│   └── index.js
│
├── App.vue
└── main.js
```

## **Create the page components**

`Dashboard.vue`

```
<template>
  <div>
    <h2>Dashboard</h2>
    <p>Welcome to Employee Management System.</p>
  </div>
</template>
```

`EmployeeList.vue`

```
<script setup>
const employees = [
  { id: 101, name: 'Rahul', department: 'IT' },
  { id: 102, name: 'Priya', department: 'HR' },
  { id: 103, name: 'Arun', department: 'Finance' }
]
</script>

<template>
  <div>
    <h2>Employee List</h2>

    <ul>
      <li v-for="employee in employees" :key="employee.id">
        {{ employee.name }} - {{ employee.department }}
      </li>
    </ul>
  </div>
</template>
```

`AddEmployee.vue`

```
<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()

const employeeName = ref('')
const department = ref('IT')

function addEmployee() {
  if (!employeeName.value.trim()) {
    return
  }

  console.log('Employee added:', {
    name: employeeName.value,
    department: department.value
  })

  router.push('/employees')
}
</script>

<template>
  <div>
    <h2>Add Employee</h2>

    <form @submit.prevent="addEmployee">
      <input
        v-model="employeeName"
        placeholder="Employee name"
      />

      <select v-model="department">
        <option>IT</option>
        <option>HR</option>
        <option>Finance</option>
      </select>

      <button type="submit">Save Employee</button>
    </form>
  </div>
</template>
```

This example logs the employee data and navigates to the list. It does not persist the new employee yet. We'll connect shared state and backend data in later lessons.

`EmployeeDetails.vue`

```
<script setup>
import { useRoute } from 'vue-router'

const route = useRoute()
</script>

<template>
  <div>
    <h2>Employee Details</h2>

    <p>Employee ID: {{ route.params.id }}</p>
  </div>
</template>
```

`Settings.vue`

```
<template>
  <div>
    <h2>Settings</h2>
    <p>Manage application settings here.</p>
  </div>
</template>
```

## **Configure Vue Router**

Open `src/router/index.js`.

```
import { createRouter, createWebHistory } from 'vue-router'

import Dashboard from '../views/Dashboard.vue'
import EmployeeList from '../views/EmployeeList.vue'
import AddEmployee from '../views/AddEmployee.vue'
import EmployeeDetails from '../views/EmployeeDetails.vue'
import Settings from '../views/Settings.vue'

const routes = [
  {
    path: '/',
    component: Dashboard
  },
  {
    path: '/employees',
    component: EmployeeList
  },
  {
    path: '/employees/add',
    component: AddEmployee
  },
  {
    path: '/employees/:id',
    component: EmployeeDetails
  },
  {
    path: '/settings',
    component: Settings,
    meta: {
      requiresAuth: true
    }
  }
]

const router = createRouter({
  history: createWebHistory(),
  routes
})

router.beforeEach((to, from) => {
  const isLoggedIn = false

  if (to.meta.requiresAuth && !isLoggedIn) {
    return '/'
  }
})

export default router
```

Notice two important details.

- `/employees/:id` handles dynamic employee IDs.
- `meta.requiresAuth` marks routes that require authentication.

The global guard checks the destination route's metadata.

## **Register the router**

Open `src/main.js`.

```
import { createApp } from 'vue'
import App from './App.vue'
import router from './router'

createApp(App)
  .use(router)
  .mount('#app')
```

`.use(router)` registers Vue Router with your application.

## **Create the Navbar**

`Navbar.vue`

```
<template>
  <nav>
    <RouterLink to="/">Dashboard</RouterLink>

    <RouterLink to="/employees">Employees</RouterLink>

    <RouterLink to="/employees/add">Add Employee</RouterLink>

    <RouterLink to="/settings">Settings</RouterLink>
  </nav>
</template>

<style scoped>
nav {
  display: flex;
  gap: 20px;
  padding: 15px 0;
}

a {
  text-decoration: none;
  color: #2563eb;
}

.router-link-active {
  font-weight: bold;
  color: #16a34a;
}
</style>
```

`RouterLink` automatically applies active-route classes when a link matches the current route.

## **Display pages using RouterView**

Open `App.vue`.

```
<script setup>
import Navbar from './components/Navbar.vue'
</script>

<template>
  <div class="app">
    <h1>Employee Management System</h1>

    <Navbar />

    <hr />

    <RouterView />
  </div>
</template>
```

Now Vue Router controls which page appears inside `RouterView`.

## **Test dynamic routes**

Open this URL:

```
http://localhost:5173/employees/101
```

Expected output:

```
Employee Details

Employee ID: 101
```

Try:

```
http://localhost:5173/employees/102
```

The same component displays the new ID.

You don't need separate components for each employee.

## **Navigate after saving an employee**

This is already implemented in `AddEmployee.vue`.

The important code is:

```
import { useRouter } from 'vue-router'

const router = useRouter()

function addEmployee() {
  if (!employeeName.value.trim()) {
    return
  }

  router.push('/employees')
}
```

When the user saves the employee, Vue Router navigates to the employee list.

## **Protect the Settings page**

We already configured the global route guard.

```
router.beforeEach((to, from) => {
  const isLoggedIn = false

  if (to.meta.requiresAuth && !isLoggedIn) {
    return '/'
  }
})
```

Test it:

- Open `/settings`.
- `isLoggedIn` is `false`.
- The guard redirects you to `/`.

For a temporary test, change:

```
const isLoggedIn = true
```

Now `/settings` opens.

In production, use actual authentication state. Never rely on a hardcoded login flag.

## **Understand the four important Vue Router features**

| Feature       | Purpose                         | Example               |
| ------------- | ------------------------------- | --------------------- |
| `useRoute()`  | Reads current route information | `route.params.id`     |
| `useRouter()` | Controls navigation             | `router.push('/')`    |
| `RouterLink`  | Creates navigation links        | `<RouterLink to="/">` |
| `RouterView`  | Displays the matched page       | `<RouterView />`      |

## **Important workplace concept: Named routes**

In real projects, developers often use named routes instead of hardcoding URL strings.

Example:

```
{
  path: '/employees/:id',
  name: 'employee-details',
  component: EmployeeDetails
}
```

Navigate using the route name:

```
router.push({
  name: 'employee-details',
  params: {
    id: 101
  }
})
```

This is useful when routes change because you don't need to update every navigation call containing the old URL.

## **Test your application**

Use this checklist in your browser.

Dashboard opens at /

Employee List opens at /employees

Add Employee opens at /employees/add

Employee Details opens at /employees/101

Employee ID changes when the URL changes

Save Employee navigates to Employee List

Settings redirects when logged out

Settings opens when the test login flag is true

Navbar highlights the active route

# **API Integration in Vue 3**

Today you'll learn how your Employee Management System communicates with a backend server.

So far, our employee data has mostly come from hardcoded JavaScript arrays.

Real workplace applications retrieve data from APIs and send updates back to the server.

By the end of this lesson, you'll know how to:

- Understand APIs and HTTP requests.
- Use JavaScript Fetch.
- Install and use Axios.
- Retrieve employee data.
- Add employees through API requests.
- Handle loading and error states.
- Understand GET, POST, PUT, PATCH, and DELETE.

## **What is an API?**

API stands for Application Programming Interface.

In a frontend application, an API provides a way for your Vue application to communicate with a backend.

For example:

**Vue frontend**

Employee Management System

**Backend API**

Receives requests and processes data

**Database**

Stores employee records

Example:

You open the Employee List page.

1. Vue sends a request to the backend.
2. The backend retrieves employee records from the database.
3. The backend sends the response to Vue.
4. Vue displays the employees.

## **Understand HTTP methods**

HTTP methods tell the backend what operation you want to perform.

| Method | Purpose               | Employee example           |
| ------ | --------------------- | -------------------------- |
| GET    | Retrieve data         | Get all employees          |
| POST   | Create data           | Add an employee            |
| PUT    | Replace a resource    | Replace employee details   |
| PATCH  | Partially update data | Change employee department |
| DELETE | Remove data           | Delete an employee         |

These methods are essential for frontend developer interviews.

## **Understand an API request and response**

Example API endpoint:

```
https://api.example.com/employees
```

A GET request might return:

```
[
  {
    "id": 101,
    "name": "Rahul",
    "department": "IT",
    "salary": 45000
  },
  {
    "id": 102,
    "name": "Priya",
    "department": "HR",
    "salary": 50000
  }
]
```

This response is JSON data.

JSON stands for JavaScript Object Notation.

It is a common format for exchanging data between frontend and backend applications.

## **Fetch API**

JavaScript provides a built-in API called `fetch()`.

You don't need to install an additional package to use it.

Basic example:

```
fetch('https://api.example.com/employees')
  .then(response => response.json())
  .then(data => {
    console.log(data)
  })
  .catch(error => {
    console.log(error)
  })
```

Understand each part.

`fetch()` sends the request.

```
fetch('https://api.example.com/employees')
```

`response.json()` reads the response body and converts JSON into JavaScript data.

```
.then(response => response.json())
```

The next `.then()` receives the converted data.

```
.then(data => {
  console.log(data)
})
```

`.catch()` handles network errors and other rejected promises.

```
.catch(error => {
  console.log(error)
})
```

Important: Fetch does not automatically reject a promise for HTTP errors such as 404 or 500. You should check `response.ok`.

A safer example:

```
fetch('https://api.example.com/employees')
  .then(response => {
    if (!response.ok) {
      throw new Error('Failed to fetch employees')
    }

    return response.json()
  })
  .then(data => {
    console.log(data)
  })
  .catch(error => {
    console.error(error.message)
  })
```

## **Axios**

Axios is a popular HTTP client used in Vue projects.

It makes API requests easier to write and manage.

Install it:

```
npm install axios
```

Import Axios wherever you need it:

```
import axios from 'axios'
```

### **Fetch vs Axios**

| Fetch                          | Axios                                           |
| ------------------------------ | ----------------------------------------------- |
| Built into JavaScript          | Requires installation                           |
| Requires `response.json()`     | Automatically parses JSON                       |
| Does not reject on HTTP errors | Rejects on non-2xx responses by default         |
| Supports request configuration | Supports request configuration and interceptors |

Both are used in professional projects. Learn both.

## **Make your first API request in Vue**

We'll use JSONPlaceholder, a public testing API.

Endpoint:

```
https://jsonplaceholder.typicode.com/users
```

It returns sample user records. We'll use these records to practise displaying employees.

Open `EmployeeList.vue`.

```
<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'

const employees = ref([])
const loading = ref(false)
const error = ref('')

async function fetchEmployees() {
  loading.value = true
  error.value = ''

  try {
    const response = await axios.get(
      'https://jsonplaceholder.typicode.com/users'
    )

    employees.value = response.data
  } catch (err) {
    error.value = 'Failed to load employees.'
    console.error(err)
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  fetchEmployees()
})
</script>

<template>
  <div>
    <h2>Employee List</h2>

    <p v-if="loading">Loading employees...</p>

    <p v-else-if="error">{{ error }}</p>

    <ul v-else>
      <li
        v-for="employee in employees"
        :key="employee.id"
      >
        <strong>{{ employee.name }}</strong>
        <p>{{ employee.email }}</p>
        <p>{{ employee.company.name }}</p>
      </li>
    </ul>
  </div>
</template>
```

### **Understand the code**

**Create reactive variables**

```
const employees = ref([])
const loading = ref(false)
const error = ref('')
```

- `employees` stores the API response.
- `loading` tracks whether the request is in progress.
- `error` stores an error message if the request fails.

**Create the API function**

```
async function fetchEmployees() {
```

`async` allows you to use `await` inside the function.

**Start the loading state**

```
loading.value = true
error.value = ''
```

The loading message appears while the request runs. We also clear any previous error.

**Send the GET request**

```
const response = await axios.get(
  'https://jsonplaceholder.typicode.com/users'
)
```

- `axios.get()` sends a GET request.
- `await` waits for the response.
- `response` contains the server's response.

**Store the returned data**

```
employees.value = response.data
```

Axios automatically parses JSON. The actual response body is available through `response.data`.

**Handle errors**

```
catch (err) {
  error.value = 'Failed to load employees.'
}
```

If the request fails, the error message appears.

**Stop the loading state**

```
finally {
  loading.value = false
}
```

`finally` runs whether the request succeeds or fails.

This prevents the loading message from remaining on the screen.

## **What is onMounted()?**

You saw this code:

```
onMounted(() => {
  fetchEmployees()
})
```

`onMounted()` is a Vue lifecycle hook.

It runs after the component has been mounted to the page.

In simple terms:

1. Vue creates the component.
2. Vue renders its template.
3. Vue mounts it to the page.
4. `onMounted()` runs.
5. The API request starts.

This is a common place to fetch data when a page first loads.

## **POST request: Add an employee**

Now let's send employee data to the backend.

Create or update `AddEmployee.vue`.

```
<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import axios from 'axios'

const router = useRouter()

const name = ref('')
const email = ref('')
const loading = ref(false)
const error = ref('')

async function addEmployee() {
  if (!name.value.trim() || !email.value.trim()) {
    error.value = 'Please enter name and email.'
    return
  }

  loading.value = true
  error.value = ''

  try {
    const response = await axios.post(
      'https://jsonplaceholder.typicode.com/users',
      {
        name: name.value,
        email: email.value
      }
    )

    console.log('Created employee:', response.data)

    router.push('/employees')
  } catch (err) {
    error.value = 'Failed to add employee.'
    console.error(err)
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <div>
    <h2>Add Employee</h2>

    <form @submit.prevent="addEmployee">
      <input
        v-model.trim="name"
        placeholder="Employee name"
      />

      <input
        v-model.trim="email"
        type="email"
        placeholder="Employee email"
      />

      <button type="submit" :disabled="loading">
        {{ loading ? 'Saving...' : 'Save Employee' }}
      </button>
    </form>

    <p v-if="error">{{ error }}</p>
  </div>
</template>
```

Understand the important part:

```
axios.post(url, data)
```

The first argument is the API URL.

The second argument is the data you want to send.

For example:

```
{
  name: 'Rahul',
  email: 'rahul@example.com'
}
```

The backend receives this data and processes the request.

Important: JSONPlaceholder is a testing API. Its POST endpoint returns a simulated created record. It does not permanently save the employee.

## **PUT and PATCH requests**

Both methods update existing records.

**PUT example**

```
async function updateEmployee(employeeId) {
  try {
    const response = await axios.put(
      `https://jsonplaceholder.typicode.com/users/${employeeId}`,
      {
        name: 'Rahul Kumar',
        email: 'rahul@example.com'
      }
    )

    console.log(response.data)
  } catch (err) {
    console.error('Update failed:', err)
  }
}
```

PUT generally replaces the resource representation with the submitted data.

**PATCH example**

```
async function updateDepartment(employeeId) {
  try {
    const response = await axios.patch(
      `https://jsonplaceholder.typicode.com/users/${employeeId}`,
      {
        company: {
          name: 'Engineering'
        }
      }
    )

    console.log(response.data)
  } catch (err) {
    console.error('Update failed:', err)
  }
}
```

PATCH generally updates only the fields supplied.

The exact update behavior depends on the backend API.

## **DELETE request**

Example: Delete an employee.

```
async function deleteEmployee(employeeId) {
  try {
    await axios.delete(
      `https://jsonplaceholder.typicode.com/users/${employeeId}`
    )

    console.log('Employee deleted')
  } catch (err) {
    console.error('Delete failed:', err)
  }
}
```

The URL includes the employee ID.

For example:

```
https://jsonplaceholder.typicode.com/users/1
```

This sends a DELETE request for employee ID 1.

Again, the testing API simulates deletion. It does not permanently modify its stored data.

## **Create a reusable Axios instance**

In workplace projects, developers often avoid repeating the API base URL in every request.

Instead, they create a central Axios instance.

Create this folder and file:

```
src/
├── services/
│   └── api.js
```

`api.js`

```
import axios from 'axios'

const api = axios.create({
  baseURL: 'https://jsonplaceholder.typicode.com',
  timeout: 10000,
  headers: {
    'Content-Type': 'application/json'
  }
})

export default api
```

Understand the configuration:

- `baseURL`: Common starting URL for requests.
- `timeout`: Maximum time to wait for a response, in milliseconds.
- `headers`: Additional information sent with requests.

Now update `EmployeeList.vue`.

```
import api from '../services/api'

async function fetchEmployees() {
  loading.value = true
  error.value = ''

  try {
    const response = await api.get('/users')

    employees.value = response.data
  } catch (err) {
    error.value = 'Failed to load employees.'
  } finally {
    loading.value = false
  }
}
```

Notice the difference.

Earlier:

```
axios.get('https://jsonplaceholder.typicode.com/users')
```

Now:

```
api.get('/users')
```

Axios automatically combines the base URL and endpoint.

This makes API management easier when your application has many endpoints.

## **Understand API response status codes**

The backend sends an HTTP status code with its response.

| Status | Meaning                   |
| ------ | ------------------------- |
| 200    | OK                        |
| 201    | Created                   |
| 204    | Success, no response body |
| 400    | Bad Request               |
| 401    | Unauthorized              |
| 403    | Forbidden                 |
| 404    | Not Found                 |
| 500    | Internal Server Error     |
| 503    | Service Unavailable       |

Example:

```
try {
  const response = await api.get('/users')

  console.log(response.status)
  console.log(response.data)
} catch (err) {
  console.log(err.response?.status)
  console.log(err.message)
}
```

Important distinction:

- `err.response` usually exists when the server returned an unsuccessful HTTP response.
- `err.request` is useful when a request was sent but no response arrived.
- `err.message` contains the error message.

This distinction helps when debugging production API failures.

## **Axios interceptors**

Interceptors let you execute common logic before requests or after responses.

For example, an application might need to attach an authentication token to every API request.

Update `api.js`:

```
import axios from 'axios'

const api = axios.create({
  baseURL: 'https://jsonplaceholder.typicode.com',
  timeout: 10000
})

api.interceptors.request.use(
  config => {
    console.log('Sending API request')

    return config
  },
  error => {
    return Promise.reject(error)
  }
)

api.interceptors.response.use(
  response => {
    return response
  },
  error => {
    console.error('API error:', error.message)

    return Promise.reject(error)
  }
)

export default api
```

Understand:

**Request interceptor**

Runs before the request reaches the server.

Common uses:

- Attach authentication tokens.
- Add common headers.
- Log outgoing requests.

**Response interceptor**

Runs when a response arrives.

Common uses:

- Handle authentication errors.
- Process common response formats.
- Log failed requests.

In a real application, authentication tokens should come from your application's authentication system. Don't hardcode secrets.

## **Fetch vs Axios, interview revision**

| Question                                  | Answer                                               |
| ----------------------------------------- | ---------------------------------------------------- |
| Is Fetch built into JavaScript?           | Yes                                                  |
| Does Axios require installation?          | Yes                                                  |
| Does Fetch automatically parse JSON?      | No                                                   |
| Does Axios automatically parse JSON?      | Yes                                                  |
| Does Fetch reject on HTTP 404?            | No                                                   |
| Does Axios reject on HTTP 404 by default? | Yes                                                  |
| What is `onMounted()`?                    | A lifecycle hook that runs after mounting            |
| What does `async` do?                     | Allows the use of `await` inside a function          |
| What does `await` do?                     | Waits for a Promise to settle                        |
| What is an interceptor?                   | Logic that runs before a request or after a response |

## **Interview questions and answers**

**Why do we use Axios in Vue?**

Axios makes HTTP requests to backend APIs. It supports GET, POST, PUT, PATCH, and DELETE requests, automatically parses JSON responses, and provides interceptors.

**What is the difference between&#x20;**`axios.get()`**&#x20;and&#x20;**`axios.post()`**?**

- GET retrieves data.
- POST sends data to create a resource.

**Why do we use&#x20;**`onMounted()`**&#x20;for API calls?**

It runs after the component mounts. We often use it to retrieve the initial data required by the page.

**Why do we use&#x20;**`loading`**&#x20;and&#x20;**`error`**&#x20;variables?**

They improve the user experience.

- Loading tells users that data is being retrieved.
- Error tells users when something goes wrong.

**What is the difference between PUT and PATCH?**

PUT generally replaces a resource representation. PATCH updates selected fields.

**What is an Axios instance?**

An Axios instance is a configured Axios client. It lets developers share settings such as base URL, timeout, and headers.

**What are Axios interceptors?**

They run common logic before requests or after responses. They are useful for authentication, logging, and error handling.

## **Practice tasks**

Use your Employee Management System project.

- Task: Install Axios and create `services/api.js`.
- Task: Create a GET request to retrieve employees.
- Task: Display employee names, email addresses, and company names.
- Task: Show a loading message while the request runs.
- Task: Display an error message if the API request fails.
- Task: Use `onMounted()` to fetch employees when the page loads.
- Task: Create a POST request to add an employee.
- Task: Create a PUT request to update employee details.
- Task: Create a PATCH request to update only the employee department.
- Task: Create a DELETE request to delete an employee.
- Task: Explain the difference between Fetch and Axios.
- Task: Explain Axios interceptors and Axios instances.

# **Complete solutions**

We'll solve all 12 API integration tasks using your Employee Management System.

First, make sure Axios is installed:

```
npm install axios
```

## **Create a reusable Axios instance**

Create `src/services/api.js`.

```
import axios from 'axios'

const api = axios.create({
  baseURL: 'https://jsonplaceholder.typicode.com',
  timeout: 10000,
  headers: {
    'Content-Type': 'application/json'
  }
})

export default api
```

Now you can import `api` into any component instead of repeating the full URL.

## **Retrieve employees using GET**

Update `src/views/EmployeeList.vue`.

```
<script setup>
import { ref, onMounted } from 'vue'
import api from '../services/api'

const employees = ref([])
const loading = ref(false)
const error = ref('')

async function fetchEmployees() {
  loading.value = true
  error.value = ''

  try {
    const response = await api.get('/users')

    employees.value = response.data
  } catch (err) {
    error.value = 'Failed to load employees.'
    console.error(err)
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  fetchEmployees()
})
</script>

<template>
  <div>
    <h2>Employee List</h2>

    <p v-if="loading">Loading employees...</p>

    <p v-else-if="error">{{ error }}</p>

    <ul v-else>
      <li
        v-for="employee in employees"
        :key="employee.id"
      >
        <h3>{{ employee.name }}</h3>
        <p>Email: {{ employee.email }}</p>
        <p>Company: {{ employee.company.name }}</p>
      </li>
    </ul>
  </div>
</template>
```

This solution covers:

- GET request.
- Displaying employee details.
- Loading state.
- Error state.
- Fetching data with `onMounted()`.

## **Display loading and error messages**

The important part is the order of the conditions:

```
<p v-if="loading">Loading employees...</p>

<p v-else-if="error">{{ error }}</p>

<ul v-else>
  <!-- Employee list -->
</ul>
```

Vue displays only the matching branch.

The loading message appears first. After the request finishes, Vue displays either the error or employee list.

## **Add an employee using POST**

Update `src/views/AddEmployee.vue`.

```
<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import api from '../services/api'

const router = useRouter()

const name = ref('')
const email = ref('')
const loading = ref(false)
const error = ref('')
const success = ref('')

async function addEmployee() {
  if (!name.value.trim() || !email.value.trim()) {
    error.value = 'Name and email are required.'
    return
  }

  loading.value = true
  error.value = ''
  success.value = ''

  try {
    const response = await api.post('/users', {
      name: name.value,
      email: email.value
    })

    console.log('Created employee:', response.data)

    success.value = 'Employee added successfully.'

    name.value = ''
    email.value = ''

    router.push('/employees')
  } catch (err) {
    error.value = 'Failed to add employee.'
    console.error(err)
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <div>
    <h2>Add Employee</h2>

    <form @submit.prevent="addEmployee">
      <input
        v-model.trim="name"
        placeholder="Employee name"
      />

      <input
        v-model.trim="email"
        type="email"
        placeholder="Employee email"
      />

      <button type="submit" :disabled="loading">
        {{ loading ? 'Saving...' : 'Save Employee' }}
      </button>
    </form>

    <p v-if="error">{{ error }}</p>
    <p v-if="success">{{ success }}</p>
  </div>
</template>
```

Important: JSONPlaceholder simulates the POST request. It returns a created record, but does not permanently save it.

## **Update employee details using PUT**

PUT generally replaces the resource representation with the supplied data.

```
import api from '../services/api'

async function updateEmployee(employeeId) {
  try {
    const response = await api.put(`/users/${employeeId}`, {
      name: 'Rahul Kumar',
      email: 'rahul@example.com',
      username: 'rahulkumar'
    })

    console.log('Updated employee:', response.data)
  } catch (err) {
    console.error('Failed to update employee:', err)
  }
}
```

Example call:

```
updateEmployee(1)
```

The request URL becomes:

```
/users/1
```

The employee ID identifies the resource being updated.

## **Update only the department using PATCH**

PATCH sends only the fields you want to change.

```
async function updateDepartment(employeeId) {
  try {
    const response = await api.patch(`/users/${employeeId}`, {
      department: 'Finance'
    })

    console.log('Updated department:', response.data)
  } catch (err) {
    console.error('Failed to update department:', err)
  }
}
```

Here, we send only the department field.

The exact behavior depends on the backend implementation.

## **Delete an employee using DELETE**

```
async function deleteEmployee(employeeId) {
  try {
    await api.delete(`/users/${employeeId}`)

    console.log('Employee deleted successfully.')
  } catch (err) {
    console.error('Failed to delete employee:', err)
  }
}
```

Example:

```
deleteEmployee(1)
```

The request targets `/users/1`.

In a real application, after successful deletion, you should also remove the employee from your frontend state so the list updates immediately.

## **Complete Employee List with GET and DELETE**

Let's combine API retrieval and deletion in one component.

`EmployeeList.vue`

```
<script setup>
import { ref, onMounted } from 'vue'
import api from '../services/api'

const employees = ref([])
const loading = ref(false)
const error = ref('')
const deletingId = ref(null)

async function fetchEmployees() {
  loading.value = true
  error.value = ''

  try {
    const response = await api.get('/users')

    employees.value = response.data
  } catch (err) {
    error.value = 'Failed to load employees.'
    console.error(err)
  } finally {
    loading.value = false
  }
}

async function deleteEmployee(employeeId) {
  deletingId.value = employeeId
  error.value = ''

  try {
    await api.delete(`/users/${employeeId}`)

    employees.value = employees.value.filter(
      employee => employee.id !== employeeId
    )
  } catch (err) {
    error.value = 'Failed to delete employee.'
    console.error(err)
  } finally {
    deletingId.value = null
  }
}

onMounted(() => {
  fetchEmployees()
})
</script>

<template>
  <div>
    <h2>Employee List</h2>

    <p v-if="loading">Loading employees...</p>

    <p v-else-if="error">{{ error }}</p>

    <div v-else>
      <div
        v-for="employee in employees"
        :key="employee.id"
      >
        <h3>{{ employee.name }}</h3>
        <p>{{ employee.email }}</p>

        <button
          @click="deleteEmployee(employee.id)"
          :disabled="deletingId === employee.id"
        >
          {{ deletingId === employee.id ? 'Deleting...' : 'Delete' }}
        </button>
      </div>
    </div>
  </div>
</template>
```

Notice this line:

```
employees.value = employees.value.filter(
  employee => employee.id !== employeeId
)
```

It removes the deleted employee from the local array.

We don't need to fetch the entire list again after a successful deletion.

This pattern is common in frontend applications.

## **Fetch vs Axios**

| Feature             | Fetch                       | Axios                         |
| ------------------- | --------------------------- | ----------------------------- |
| Installation        | Built into JavaScript       | Install separately            |
| GET request         | `fetch(url)`                | `axios.get(url)`              |
| POST request        | `fetch(url, options)`       | `axios.post(url, data)`       |
| JSON response       | Call `response.json()`      | Available in `response.data`  |
| HTTP error handling | Check `response.ok`         | Rejects on non-2xx by default |
| Interceptors        | No built-in interceptor API | Built-in interceptors         |

Fetch example:

```
async function fetchEmployees() {
  try {
    const response = await fetch(
      'https://jsonplaceholder.typicode.com/users'
    )

    if (!response.ok) {
      throw new Error('Request failed')
    }

    const data = await response.json()

    console.log(data)
  } catch (error) {
    console.error(error)
  }
}
```

Axios example:

```
async function fetchEmployees() {
  try {
    const response = await api.get('/users')

    console.log(response.data)
  } catch (error) {
    console.error(error)
  }
}
```

Both approaches work. Axios offers convenient configuration and interceptors.

## **Axios interceptors**

Request and response interceptors let you handle common logic centrally.

`src/services/api.js`

```
import axios from 'axios'

const api = axios.create({
  baseURL: 'https://jsonplaceholder.typicode.com',
  timeout: 10000
})

api.interceptors.request.use(
  config => {
    console.log('Request started:', config.url)

    return config
  },
  error => {
    return Promise.reject(error)
  }
)

api.interceptors.response.use(
  response => {
    console.log('Response received:', response.status)

    return response
  },
  error => {
    console.error('API request failed:', error.message)

    return Promise.reject(error)
  }
)

export default api
```

The request interceptor runs before the API request.

The response interceptor runs when the response arrives.

In a real application, a request interceptor often attaches an authentication token. A response interceptor often handles common errors such as expired sessions.

## **Axios instance**

An Axios instance is a reusable, preconfigured HTTP client.

```
const api = axios.create({
  baseURL: 'https://api.example.com',
  timeout: 10000
})
```

Instead of writing:

```
axios.get('https://api.example.com/employees')
```

You write:

```
api.get('/employees')
```

This keeps API configuration in one place.

## **Understand API error handling**

Axios errors have useful information.

```
try {
  const response = await api.get('/users')
  console.log(response.data)
} catch (err) {
  if (err.response) {
    console.log('Server status:', err.response.status)
  } else if (err.request) {
    console.log('No response received')
  } else {
    console.log('Request setup error:', err.message)
  }
}
```

Three common situations:

- `err.response`: The server responded with an error status, such as 404 or 500.
- `err.request`: The request was sent, but no response arrived.
- `err.message`: Something went wrong while setting up the request.

## **HTTP status code revision**

| Status | Meaning                            |
| ------ | ---------------------------------- |
| 200    | Request successful                 |
| 201    | Resource created                   |
| 204    | Successful, no response body       |
| 400    | Invalid request                    |
| 401    | Authentication required or invalid |
| 403    | Access forbidden                   |
| 404    | Resource not found                 |
| 500    | Internal server error              |
| 503    | Service unavailable                |

## **Interview questions and answers**

**Why do we use Axios?**

Axios is an HTTP client used to communicate with backend APIs. It supports HTTP methods, interceptors, request configuration, and automatic JSON response parsing.

**What is the difference between GET and POST?**

GET retrieves data. POST sends data to create a resource.

**What is the difference between PUT and PATCH?**

PUT generally replaces a resource representation. PATCH updates selected fields.

**What is the purpose of&#x20;**`onMounted()`**?**

It is a Vue lifecycle hook. It runs after the component mounts. Developers often use it to fetch initial data.

**Why do we use&#x20;**`async`**&#x20;and&#x20;**`await`**?**

They make asynchronous JavaScript easier to read and write.

**What is an Axios instance?**

A configured Axios client that shares settings such as base URL, timeout, and headers.

**What are Axios interceptors?**

Functions that execute before requests or after responses. They help centralize authentication, logging, and error handling.

**Why do we use&#x20;**`finally`**?**

It executes whether the request succeeds or fails. It is useful for resetting loading states.

# **State Management in Vue 3**

Today, you will learn how to share employee data across multiple components and pages without passing props through every component.

We will use your Employee Management System project.

## **What you will learn**

- Why state management is needed.
- What prop drilling means.
- How `provide()` and `inject()` work.
- What Pinia is and why Vue applications use it.
- How to create a central employee store.
- How to add, update, and delete employees through Pinia.
- How multiple components access the same employee data.

## **Why do we need state management?**

Consider your Employee Management System.

You have these components:

```
App.vue
 ├── Navbar.vue
 ├── Dashboard.vue
 ├── EmployeeList.vue
 ├── EmployeeForm.vue
 └── EmployeeDetails.vue
```

Suppose your employee data is stored in `App.vue`.

You want:

- `Navbar.vue` to display the total employee count.
- `Dashboard.vue` to display total employees and average salary.
- `EmployeeList.vue` to display all employees.
- `EmployeeForm.vue` to add new employees.
- `EmployeeDetails.vue` to update employee information.

All these components need access to the same employee data.

Without state management, you might pass employee data through props and send events back through multiple parent components.

This creates a problem called prop drilling.

## **Understanding prop drilling**

Prop drilling means passing data through intermediate components even when those components do not need the data themselves.

For example:

```
App.vue
  |
  | employee data
  v
DashboardLayout.vue
  |
  | employee data
  v
EmployeeSection.vue
  |
  | employee data
  v
EmployeeList.vue
```

Only `EmployeeList.vue` needs the employee data, but the intermediate components must pass it along.

As an application grows, this becomes difficult to maintain.

## **What is state management?**

State management means storing and managing shared application data in a central place.

Instead of every component maintaining separate copies of employee data, components access the same shared state.

**Without central state**

App.vue

Navbar

Receives props

Dashboard

Receives props

Employee List

Receives props

Employee Form

Emits events

**With central state management**

**Pinia Store**

Shared employee data and actions

Navbar

Dashboard

Employee List

Employee Form

Each component accesses the same store.

## **Understanding provide() and inject()**

Vue provides two built-in functions for sharing data between components.

- `provide()` shares a value from an ancestor component.
- `inject()` retrieves that value in a descendant component.

### **Example**

In `App.vue`:

```
<script setup>
import { provide, ref } from 'vue'

const employees = ref([
  { id: 1, name: 'Rahul', department: 'IT' },
  { id: 2, name: 'Priya', department: 'HR' }
])

provide('employees', employees)
</script>

<template>
  <EmployeeList />
</template>
```

In `EmployeeList.vue`:

```
<script setup>
import { inject } from 'vue'

const employees = inject('employees')
</script>

<template>
  <div v-for="employee in employees" :key="employee.id">
    {{ employee.name }} - {{ employee.department }}
  </div>
</template>
```

Here is what happens:

- `App.vue` creates the employee data.
- `provide('employees', employees)` makes it available to descendants.
- `EmployeeList.vue` retrieves it using `inject('employees')`.
- The injected ref remains reactive.

Important: `provide()` and `inject()` work well for sharing data across a component hierarchy. For larger applications with many shared actions and complex state, Pinia is usually a better choice.

## **What is Pinia?**

**Pinia**

The recommended state management library for modern Vue applications.

Pinia gives you a central store to manage shared application data.

A Pinia store commonly contains:

| Part    | Purpose                               |
| ------- | ------------------------------------- |
| State   | Stores application data               |
| Getters | Calculates values from state          |
| Actions | Performs operations and updates state |

Think of it this way:

- State = employee records.
- Getters = total employees, average salary.
- Actions = add, update, delete employees.

## **Install Pinia**

Open your VS Code terminal inside:

`vue/employee-management`

Run:

```
npm install pinia
```

After installation, open `src/main.js`.

Register Pinia:

```
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import App from './App.vue'

const app = createApp(App)

app.use(createPinia())

app.mount('#app')
```

What does this do?

- `createPinia()` creates the Pinia instance.
- `app.use(createPinia())` registers Pinia with your Vue application.
- Your components can now access Pinia stores.

## **Create your first Pinia store**

Create this folder structure:

```
src/
 ├── stores/
 │    └── employeeStore.js
 ├── components/
 ├── views/
 ├── App.vue
 └── main.js
```

Inside `employeeStore.js`:

```
import { defineStore } from 'pinia'

export const useEmployeeStore = defineStore('employee', {
  state: () => ({
    employees: [
      {
        id: 1,
        name: 'Rahul',
        department: 'IT',
        salary: 50000
      },
      {
        id: 2,
        name: 'Priya',
        department: 'HR',
        salary: 40000
      },
      {
        id: 3,
        name: 'Arjun',
        department: 'IT',
        salary: 60000
      }
    ]
  })
})
```

Understand each part:

- `defineStore()` creates a Pinia store.
- `'employee'` is the unique store ID.
- `state` contains the shared data.
- `employees` contains the employee records.
- `useEmployeeStore` is the function components call to access this store.

## **Access the store inside a component**

Open `EmployeeList.vue`:

```
<script setup>
import { useEmployeeStore } from '../stores/employeeStore'

const employeeStore = useEmployeeStore()
</script>

<template>
  <h2>Employee List</h2>

  <div
    v-for="employee in employeeStore.employees"
    :key="employee.id"
  >
    {{ employee.name }} -
    {{ employee.department }} -
    ₹{{ employee.salary }}
  </div>
</template>
```

You did not pass employee data through props.

You imported the store and accessed its shared state directly.

## **Your first checkpoint**

Before we add getters and actions, make sure you understand these concepts.

**1. What is prop drilling?**

Passing data through intermediate components

Deleting component data

Calling an API

**2. Which function shares data with descendant components?**

inject()

provide()

computed()

**3. What are the three common parts of a Pinia store?**

Props, emits, slots

Template, script, style

State, getters, actions

**4. What does app.use(createPinia()) do?**

Registers Pinia with the Vue application

Creates an employee

Starts the backend server

## **Checkpoint answers**

**Question 1: What is prop drilling?**

Correct answer: A

Passing data through intermediate components.

Example: Passing employee data from `App.vue` through `Dashboard.vue` to `EmployeeList.vue`, even though `Dashboard.vue` does not need it.

**Question 2: Which function shares data with descendant components?**

Correct answer: B

`provide()`

- `provide()` shares data.
- `inject()` retrieves the shared data.

**Question 3: What are the three common parts of a Pinia store?**

Correct answer: C

State, Getters, Actions.

- State stores data.
- Getters calculate derived values.
- Actions perform operations and update state.

**Question 4: What does&#x20;**`app.use(createPinia())`**&#x20;do?**

Correct answer: A

Registers Pinia with the Vue application.

This allows components to access Pinia stores.

## **Practical coding tasks**

Now practise these tasks in your Employee Management System.

- Create `stores/employeeStore.js`.
- Store three employee records in the state.
- Import `useEmployeeStore()` inside `EmployeeList.vue`.
- Display employee names, departments, and salaries.
- Display the same employee count inside `Dashboard.vue` without passing employee data through props.

The last task confirms that both components access the same central store.

## **Practical coding tasks answers**

## **Task: Create the Pinia employee store**

File: `src/stores/employeeStore.js`

```
import { defineStore } from 'pinia'

export const useEmployeeStore = defineStore('employee', {
  state: () => ({
    employees: [
      {
        id: 1,
        name: 'Rahul',
        department: 'IT',
        salary: 50000
      },
      {
        id: 2,
        name: 'Priya',
        department: 'HR',
        salary: 40000
      },
      {
        id: 3,
        name: 'Arjun',
        department: 'IT',
        salary: 60000
      }
    ]
  })
})
```

## **Task: Display employees in EmployeeList.vue**

File: `src/components/EmployeeList.vue`

```
<script setup>
import { useEmployeeStore } from '../stores/employeeStore'

const employeeStore = useEmployeeStore()
</script>

<template>
  <div>
    <h2>Employee List</h2>

    <div
      v-for="employee in employeeStore.employees"
      :key="employee.id"
    >
      <p>Name: {{ employee.name }}</p>
      <p>Department: {{ employee.department }}</p>
      <p>Salary: ₹{{ employee.salary }}</p>
      <hr />
    </div>
  </div>
</template>
```

Explanation:

- `useEmployeeStore()` gives access to the employee store.
- `employeeStore.employees` accesses the shared employee array.
- `v-for` displays each employee.
- `:key` uniquely identifies each employee.

## **Task: Display employee count in Dashboard.vue**

File: `src/components/Dashboard.vue`

```
<script setup>
import { useEmployeeStore } from '../stores/employeeStore'

const employeeStore = useEmployeeStore()
</script>

<template>
  <div>
    <h2>Dashboard</h2>

    <h3>
      Total Employees: {{ employeeStore.employees.length }}
    </h3>
  </div>
</template>
```

Both components access the same employee store.

When the employee array changes, both components automatically receive the updated data.

## **Task: Display both components in App.vue**

File: `src/App.vue`

```
<script setup>
import EmployeeList from './components/EmployeeList.vue'
import Dashboard from './components/Dashboard.vue'
</script>

<template>
  <div>
    <h1>Employee Management System</h1>

    <Dashboard />

    <EmployeeList />
  </div>
</template>
```

## **Verify Pinia registration**

File: `src/main.js`

```
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import App from './App.vue'

const app = createApp(App)

app.use(createPinia())

app.mount('#app')
```

If you already registered Pinia earlier, do not register it again.

## **Expected output**

# **Employee Management System**

Total Employees

# **3**

**Employee List**

**Rahul**

IT

₹50,000

**Priya**

HR

₹40,000

**Arjun**

IT

₹60,000

## **What you have completed**

- Created a Pinia store.
- Stored employee records centrally.
- Accessed the store from multiple components.
- Displayed shared employee data.
- Removed the need to pass employee data through props between these components.

# **Pinia Getters and Actions**

In the previous lesson, you created a central employee store and accessed it from `EmployeeList.vue` and `Dashboard.vue`.

Now let's make the store functional.

You will learn:

- Pinia getters.
- Pinia actions.
- Adding employees.
- Deleting employees.
- Updating employee details.
- Sharing updated data across components.

## **Understanding Pinia getters**

A getter calculates a value using the store's existing state.

For example, your employee store contains three employees.

You want to calculate:

- Total employees.
- Total salary.
- Average salary.
- Number of IT employees.

You could calculate these values inside every component. But this duplicates code.

Instead, create getters inside the Pinia store.

### **Create getters**

Open `src/stores/employeeStore.js`.

Update the code:

```
import { defineStore } from 'pinia'

export const useEmployeeStore = defineStore('employee', {
  state: () => ({
    employees: [
      {
        id: 1,
        name: 'Rahul',
        department: 'IT',
        salary: 50000
      },
      {
        id: 2,
        name: 'Priya',
        department: 'HR',
        salary: 40000
      },
      {
        id: 3,
        name: 'Arjun',
        department: 'IT',
        salary: 60000
      }
    ]
  }),

  getters: {
    totalEmployees: (state) => {
      return state.employees.length
    },

    totalSalary: (state) => {
      return state.employees.reduce(
        (total, employee) => total + employee.salary,
        0
      )
    },

    averageSalary() {
      return this.totalEmployees > 0
        ? this.totalSalary / this.totalEmployees
        : 0
    },

    itEmployees: (state) => {
      return state.employees.filter(
        employee => employee.department === 'IT'
      )
    }
  }
})
```

### **Understand each getter**

`totalEmployees`

```
totalEmployees: (state) => {
  return state.employees.length
}
```

Counts the employees.

Result: `3`

`totalSalary`

```
totalSalary: (state) => {
  return state.employees.reduce(
    (total, employee) => total + employee.salary,
    0
  )
}
```

Adds all employee salaries.

Result: ₹1,50,000.

`averageSalary`

```
averageSalary() {
  return this.totalEmployees > 0
    ? this.totalSalary / this.totalEmployees
    : 0
}
```

Calculates average salary using other getters.

Result: ₹50,000.

Here, `this` refers to the Pinia store.

`itEmployees`

```
itEmployees: (state) => {
  return state.employees.filter(
    employee => employee.department === 'IT'
  )
}
```

Returns only IT employees.

Result: Rahul and Arjun.

## **Use getters inside Dashboard.vue**

```
<script setup>
import { useEmployeeStore } from '../stores/employeeStore'

const employeeStore = useEmployeeStore()
</script>

<template>
  <div>
    <h2>Employee Dashboard</h2>

    <p>Total Employees: {{ employeeStore.totalEmployees }}</p>

    <p>Total Salary: ₹{{ employeeStore.totalSalary }}</p>

    <p>Average Salary: ₹{{ employeeStore.averageSalary }}</p>

    <p>IT Employees: {{ employeeStore.itEmployees.length }}</p>
  </div>
</template>
```

Notice something important.

You are accessing getters like normal properties:

```
employeeStore.totalEmployees
```

You do not need to call them like functions.

Pinia getters are reactive. When employee data changes, the calculated values update automatically.

## **Understanding Pinia actions**

Getters calculate values.

Actions perform operations.

For example:

| Operation       | Action             |
| --------------- | ------------------ |
| Add employee    | `addEmployee()`    |
| Delete employee | `deleteEmployee()` |
| Update employee | `updateEmployee()` |

Let's implement these operations.

### **Add an employee action**

Inside `employeeStore.js`, add an `actions` section:

```
actions: {
  addEmployee(employee) {
    this.employees.push({
      id: Date.now(),
      ...employee
    })
  }
}
```

Understand the code:

- `addEmployee(employee)` receives employee details.
- `this.employees` accesses the shared employee array.
- `push()` adds a new employee.
- `Date.now()` generates a simple unique ID for this example.
- `...employee` copies the supplied employee properties into the new object.

Example:

```
employeeStore.addEmployee({
  name: 'Sneha',
  department: 'Finance',
  salary: 45000
})
```

Now the employee array contains four employees.

### **Delete an employee action**

Add this inside `actions`:

```
deleteEmployee(employeeId) {
  this.employees = this.employees.filter(
    employee => employee.id !== employeeId
  )
}
```

Example:

```
employeeStore.deleteEmployee(2)
```

This removes Priya because her ID is `2`.

### **Update an employee action**

Add this inside `actions`:

```
updateEmployee(updatedEmployee) {
  const index = this.employees.findIndex(
    employee => employee.id === updatedEmployee.id
  )

  if (index !== -1) {
    this.employees[index] = {
      ...this.employees[index],
      ...updatedEmployee
    }
  }
}
```

Example:

```
employeeStore.updateEmployee({
  id: 1,
  name: 'Rahul Sharma',
  salary: 55000
})
```

This updates Rahul's name and salary while keeping his department unchanged.

## **Complete employeeStore.js**

Here is the complete store with state, getters, and actions.

File: `src/stores/employeeStore.js`

```
import { defineStore } from 'pinia'

export const useEmployeeStore = defineStore('employee', {
  state: () => ({
    employees: [
      {
        id: 1,
        name: 'Rahul',
        department: 'IT',
        salary: 50000
      },
      {
        id: 2,
        name: 'Priya',
        department: 'HR',
        salary: 40000
      },
      {
        id: 3,
        name: 'Arjun',
        department: 'IT',
        salary: 60000
      }
    ]
  }),

  getters: {
    totalEmployees: (state) => state.employees.length,

    totalSalary: (state) =>
      state.employees.reduce(
        (total, employee) => total + employee.salary,
        0
      ),

    averageSalary() {
      return this.totalEmployees > 0
        ? this.totalSalary / this.totalEmployees
        : 0
    },

    itEmployees: (state) =>
      state.employees.filter(
        employee => employee.department === 'IT'
      )
  },

  actions: {
    addEmployee(employee) {
      this.employees.push({
        id: Date.now(),
        ...employee
      })
    },

    deleteEmployee(employeeId) {
      this.employees = this.employees.filter(
        employee => employee.id !== employeeId
      )
    },

    updateEmployee(updatedEmployee) {
      const index = this.employees.findIndex(
        employee => employee.id === updatedEmployee.id
      )

      if (index !== -1) {
        this.employees[index] = {
          ...this.employees[index],
          ...updatedEmployee
        }
      }
    }
  }
})
```

## **Practical example: Add employees from EmployeeForm.vue**

File: `src/components/EmployeeForm.vue`

```
<script setup>
import { ref } from 'vue'
import { useEmployeeStore } from '../stores/employeeStore'

const employeeStore = useEmployeeStore()

const name = ref('')
const department = ref('')
const salary = ref('')

function addEmployee() {
  if (!name.value || !department.value || !salary.value) {
    alert('Please fill all fields')
    return
  }

  employeeStore.addEmployee({
    name: name.value,
    department: department.value,
    salary: Number(salary.value)
  })

  name.value = ''
  department.value = ''
  salary.value = ''
}
</script>

<template>
  <div>
    <h2>Add Employee</h2>

    <form @submit.prevent="addEmployee">
      <input v-model.trim="name" placeholder="Employee Name" />

      <input v-model.trim="department" placeholder="Department" />

      <input
        v-model.number="salary"
        type="number"
        placeholder="Salary"
      />

      <button type="submit">Add Employee</button>
    </form>
  </div>
</template>
```

What happens when you submit?

- The form calls `addEmployee()`.
- The function validates the fields.
- It calls the Pinia action.
- The action updates the central employee array.
- `EmployeeList.vue` displays the new employee.
- `Dashboard.vue` updates its employee count and salary calculations.

No props or custom events are needed to connect these components to the store.

## **Practical example: Delete employees**

Update `EmployeeList.vue`:

```
<script setup>
import { useEmployeeStore } from '../stores/employeeStore'

const employeeStore = useEmployeeStore()
</script>

<template>
  <div>
    <h2>Employee List</h2>

    <div
      v-for="employee in employeeStore.employees"
      :key="employee.id"
    >
      <p>{{ employee.name }}</p>
      <p>{{ employee.department }}</p>
      <p>₹{{ employee.salary }}</p>

      <button @click="employeeStore.deleteEmployee(employee.id)">
        Delete
      </button>

      <hr />
    </div>
  </div>
</template>
```

Clicking Delete updates the central store. The employee disappears from the list, and the dashboard recalculates its values.

## **Important interview comparison**

| Feature        | State           | Getter                 | Action              |
| -------------- | --------------- | ---------------------- | ------------------- |
| Purpose        | Stores data     | Calculates data        | Performs operations |
| Example        | `employees`     | `totalSalary`          | `addEmployee()`     |
| Changes state? | Holds the state | No, normally read-only | Yes, when needed    |

Remember:

- State stores information.
- Getters derive information.
- Actions change information or perform other operations.

## **Practice tasks**

Try these in your project.

- Add a getter named `hrEmployees` that returns employees from the HR department.
- Add a getter named `highestSalary` that returns the highest employee salary. Return `0` when the list is empty.
- Add an action named `updateSalary(employeeId, newSalary)`.
- Display HR employee count and highest salary in `Dashboard.vue`.
- Add an Update Salary button or input to each employee in `EmployeeList.vue`.

## **Practice tasks answers**

## **Add an HR employees getter**

File: `src/stores/employeeStore.js`

Inside `getters`, add:

```
hrEmployees: (state) => {
  return state.employees.filter(
    employee => employee.department === 'HR'
  )
}
```

This returns only employees whose department is HR.

## **Add a highest salary getter**

Inside `getters`, add:

```
highestSalary: (state) => {
  if (state.employees.length === 0) {
    return 0
  }

  return Math.max(
    ...state.employees.map(employee => employee.salary)
  )
}
```

Understand the methods:

- `map()` extracts employee salaries.
- `Math.max()` finds the highest salary.
- `...` spreads the salary array into individual arguments.
- The empty-array check prevents an invalid result.

For the current data, the result is ₹60,000.

## **Add an updateSalary action**

Inside `actions`, add:

```
updateSalary(employeeId, newSalary) {
  const employee = this.employees.find(
    employee => employee.id === employeeId
  )

  if (employee) {
    employee.salary = newSalary
  }
}
```

Example:

```
employeeStore.updateSalary(1, 55000)
```

This changes Rahul's salary from ₹50,000 to ₹55,000.

Because Pinia uses Vue's reactivity, dependent getters and components update automatically.

## **Display HR count and highest salary in Dashboard.vue**

File: `src/components/Dashboard.vue`

```
<script setup>
import { useEmployeeStore } from '../stores/employeeStore'

const employeeStore = useEmployeeStore()
</script>

<template>
  <div>
    <h2>Employee Dashboard</h2>

    <p>Total Employees: {{ employeeStore.totalEmployees }}</p>

    <p>Total Salary: ₹{{ employeeStore.totalSalary }}</p>

    <p>Average Salary: ₹{{ employeeStore.averageSalary }}</p>

    <p>IT Employees: {{ employeeStore.itEmployees.length }}</p>

    <p>HR Employees: {{ employeeStore.hrEmployees.length }}</p>

    <p>Highest Salary: ₹{{ employeeStore.highestSalary }}</p>
  </div>
</template>
```

## **Add Update Salary functionality in EmployeeList.vue**

File: `src/components/EmployeeList.vue`

```
<script setup>
import { ref } from 'vue'
import { useEmployeeStore } from '../stores/employeeStore'

const employeeStore = useEmployeeStore()

const newSalary = ref({})

function updateSalary(employeeId) {
  const salary = Number(newSalary.value[employeeId])

  if (!Number.isFinite(salary) || salary <= 0) {
    alert('Enter a valid salary')
    return
  }

  employeeStore.updateSalary(employeeId, salary)

  newSalary.value[employeeId] = ''
}
</script>

<template>
  <div>
    <h2>Employee List</h2>

    <div
      v-for="employee in employeeStore.employees"
      :key="employee.id"
    >
      <p>Name: {{ employee.name }}</p>

      <p>Department: {{ employee.department }}</p>

      <p>Current Salary: ₹{{ employee.salary }}</p>

      <input
        v-model="newSalary[employee.id]"
        type="number"
        placeholder="Enter new salary"
      />

      <button @click="updateSalary(employee.id)">
        Update Salary
      </button>

      <button @click="employeeStore.deleteEmployee(employee.id)">
        Delete
      </button>

      <hr />
    </div>
  </div>
</template>
```

The `newSalary` object stores a separate input value for each employee ID.

For example:

```
{
  1: 55000,
  2: 45000,
  3: 65000
}
```

This prevents one employee's salary input from overwriting another employee's input.

## **Complete updated employeeStore.js**

For reference, here is the complete store.

File: `src/stores/employeeStore.js`

```
import { defineStore } from 'pinia'

export const useEmployeeStore = defineStore('employee', {
  state: () => ({
    employees: [
      {
        id: 1,
        name: 'Rahul',
        department: 'IT',
        salary: 50000
      },
      {
        id: 2,
        name: 'Priya',
        department: 'HR',
        salary: 40000
      },
      {
        id: 3,
        name: 'Arjun',
        department: 'IT',
        salary: 60000
      }
    ]
  }),

  getters: {
    totalEmployees: (state) => state.employees.length,

    totalSalary: (state) =>
      state.employees.reduce(
        (total, employee) => total + employee.salary,
        0
      ),

    averageSalary() {
      return this.totalEmployees > 0
        ? this.totalSalary / this.totalEmployees
        : 0
    },

    itEmployees: (state) =>
      state.employees.filter(
        employee => employee.department === 'IT'
      ),

    hrEmployees: (state) =>
      state.employees.filter(
        employee => employee.department === 'HR'
      ),

    highestSalary: (state) => {
      if (state.employees.length === 0) {
        return 0
      }

      return Math.max(
        ...state.employees.map(employee => employee.salary)
      )
    }
  },

  actions: {
    addEmployee(employee) {
      this.employees.push({
        id: Date.now(),
        ...employee
      })
    },

    deleteEmployee(employeeId) {
      this.employees = this.employees.filter(
        employee => employee.id !== employeeId
      )
    },

    updateEmployee(updatedEmployee) {
      const index = this.employees.findIndex(
        employee => employee.id === updatedEmployee.id
      )

      if (index !== -1) {
        this.employees[index] = {
          ...this.employees[index],
          ...updatedEmployee
        }
      }
    },

    updateSalary(employeeId, newSalary) {
      const employee = this.employees.find(
        employee => employee.id === employeeId
      )

      if (employee) {
        employee.salary = newSalary
      }
    }
  }
})
```

## **Expected dashboard values**

## **Employee Dashboard**

Total Employees

# **3**

Total Salary

# **₹1,50,000**

Average Salary

# **₹50,000**

Highest Salary

# **₹60,000**

IT Employees

# **2**

HR Employees

# **1**

These values reflect the original three employees before any updates or deletions.

# **Pinia with API Integration**

So far, your Pinia store manages employee data locally.

In a real company application, employee records usually come from a backend API.

For example:

- When the application opens, fetch employees from the backend.
- When you add an employee, send a POST request.
- When you update an employee, send a PUT or PATCH request.
- When you delete an employee, send a DELETE request.

Today, we will move these API operations into Pinia actions.

## **Why combine Pinia with APIs?**

Consider this structure:

```
EmployeeList.vue
       |
       v
employeeStore.js
       |
       v
employeeApi.js
       |
       v
Backend API
       |
       v
Database
```

Each file has a separate responsibility.

| File               | Responsibility                                  |
| ------------------ | ----------------------------------------------- |
| `EmployeeList.vue` | Displays employees                              |
| `employeeStore.js` | Manages shared state and actions                |
| `employeeApi.js`   | Handles HTTP requests                           |
| Backend            | Processes requests and manages database records |

This separation makes the application easier to maintain and test.

## **Create an API service**

Create this file:

`src/services/employeeApi.js`

We will use Axios, which you installed in the previous API lesson.

```
import axios from 'axios'

const api = axios.create({
  baseURL: 'https://jsonplaceholder.typicode.com',
  timeout: 10000,
  headers: {
    'Content-Type': 'application/json'
  }
})

export const employeeApi = {
  getEmployees() {
    return api.get('/users')
  },

  addEmployee(employee) {
    return api.post('/users', employee)
  },

  updateEmployee(id, employee) {
    return api.put(`/users/${id}`, employee)
  },

  deleteEmployee(id) {
    return api.delete(`/users/${id}`)
  }
}
```

Understand the functions:

`getEmployees()`

```
return api.get('/users')
```

Fetches employee-like records from the API.

`addEmployee(employee)`

```
return api.post('/users', employee)
```

Sends a new employee to the API.

`updateEmployee(id, employee)`

```
return api.put(`/users/${id}`, employee)
```

Sends updated employee details.

`deleteEmployee(id)`

```
return api.delete(`/users/${id}`)
```

Requests deletion of an employee.

Important: JSONPlaceholder is a mock API. It returns simulated responses for write requests. It does not permanently save, update, or delete records in a database.

## **Add API-related state to Pinia**

Open:

`src/stores/employeeStore.js`

We need three additional state properties:

```
state: () => ({
  employees: [],
  loading: false,
  error: null
})
```

Understand them:

- `employees`: Stores employee records received from the API.
- `loading`: Tracks whether an API request is running.
- `error`: Stores an error message if a request fails.

Why do we need `loading`?

Suppose the API takes two seconds to respond.

Without a loading state, users might see an empty employee list and assume something is broken.

With a loading state, you display:

`Loading employees...`

Why do we need `error`?

If the backend is unavailable, you display a useful error instead of leaving the page blank.

## **Create an asynchronous Pinia action**

Inside the store, import the API service:

```
import { employeeApi } from '../services/employeeApi'
```

Now add this action:

```
async fetchEmployees() {
  this.loading = true
  this.error = null

  try {
    const response = await employeeApi.getEmployees()

    this.employees = response.data
  } catch (error) {
    this.error = 'Failed to load employees'
    console.error(error)
  } finally {
    this.loading = false
  }
}
```

Let's understand this step by step.

**Set loading to true**

```
this.loading = true
```

The request has started.

**Clear the previous error**

```
this.error = null
```

This prevents an old error message from remaining visible.

**Make the API request**

```
const response = await employeeApi.getEmployees()
```

`await` waits for the API response.

**Store the response**

```
this.employees = response.data
```

The employee records are saved in Pinia state.

**Handle errors**

```
catch (error) {
  this.error = 'Failed to load employees'
  console.error(error)
}
```

If the request fails, the error message is stored.

**Finish loading**

```
finally {
  this.loading = false
}
```

The `finally` block executes whether the request succeeds or fails.

This is important. Otherwise, your loading indicator might remain visible forever after an error.

## **Call the action from EmployeeList.vue**

Open:

`src/components/EmployeeList.vue`

```
<script setup>
import { onMounted } from 'vue'
import { useEmployeeStore } from '../stores/employeeStore'

const employeeStore = useEmployeeStore()

onMounted(() => {
  employeeStore.fetchEmployees()
})
</script>

<template>
  <div>
    <h2>Employee List</h2>

    <p v-if="employeeStore.loading">
      Loading employees...
    </p>

    <p v-else-if="employeeStore.error">
      {{ employeeStore.error }}
    </p>

    <div v-else>
      <div
        v-for="employee in employeeStore.employees"
        :key="employee.id"
      >
        <p>{{ employee.name }}</p>
        <p>{{ employee.email }}</p>
        <hr />
      </div>
    </div>
  </div>
</template>
```

What happens?

1. `EmployeeList.vue` loads.
2. `onMounted()` executes.
3. `fetchEmployees()` runs.
4. Pinia sets `loading` to `true`.
5. Axios requests employee data.
6. The response is saved in the store.
7. Loading becomes `false`.
8. Vue displays the employee list.

Notice that the component does not contain the API request itself.

It only calls the store action.

## **Add employee through the API**

Inside `employeeStore.js`, add:

```
async addEmployee(employee) {
  this.loading = true
  this.error = null

  try {
    const response = await employeeApi.addEmployee(employee)

    this.employees.push(response.data)

    return response.data
  } catch (error) {
    this.error = 'Failed to add employee'
    console.error(error)
    throw error
  } finally {
    this.loading = false
  }
}
```

Here:

- The action sends employee details to the API.
- The API returns the created employee.
- The returned employee is added to Pinia state.
- `return` sends the result back to the calling component.
- `throw error` allows the component to handle the failure too.

Because JSONPlaceholder simulates POST requests, this change only updates the local Pinia state for the current application session.

## **Update an employee through the API**

Add this action:

```
async updateEmployee(id, updatedEmployee) {
  this.loading = true
  this.error = null

  try {
    const response = await employeeApi.updateEmployee(
      id,
      updatedEmployee
    )

    const index = this.employees.findIndex(
      employee => employee.id === id
    )

    if (index !== -1) {
      this.employees[index] = response.data
    }

    return response.data
  } catch (error) {
    this.error = 'Failed to update employee'
    console.error(error)
    throw error
  } finally {
    this.loading = false
  }
}
```

The action:

- Sends updated details to the backend.
- Finds the employee in the store.
- Replaces the existing record with the response.
- Updates all components using the store.

## **Delete an employee through the API**

Add:

```
async deleteEmployee(id) {
  this.loading = true
  this.error = null

  try {
    await employeeApi.deleteEmployee(id)

    this.employees = this.employees.filter(
      employee => employee.id !== id
    )
  } catch (error) {
    this.error = 'Failed to delete employee'
    console.error(error)
    throw error
  } finally {
    this.loading = false
  }
}
```

Notice the order:

1. Send the DELETE request.
2. Wait for the API response.
3. Remove the employee from local state.

This avoids removing the employee from the UI before the server confirms the request.

## **Important workplace concept: Optimistic updates**

There are two common approaches when updating the UI.

**Normal update**

- Send the request.
- Wait for success.
- Update the UI.

**Optimistic update**

- Update the UI immediately.
- Send the request in the background.
- Roll back the change if the request fails.

Optimistic updates make some applications feel faster. But you need proper rollback logic to prevent incorrect data.

For now, use the normal update approach.

## **Important interview questions**

**What is the purpose of async actions in Pinia?**

They allow you to perform asynchronous operations such as API requests and update the store when those operations complete.

**Why should API calls be placed inside Pinia actions instead of every component?**

- Avoids duplicated API logic.
- Centralizes data management.
- Makes components simpler.
- Allows multiple components to reuse the same operations.

**Why do we use loading and error states?**

Loading communicates request progress. Error state communicates request failures.

**What is the difference between&#x20;**`onMounted()`**&#x20;and a Pinia action?**

- `onMounted()` is a Vue lifecycle hook. It runs after a component mounts.
- A Pinia action is a store method that performs an operation.
- A component often calls an action from `onMounted()`.

## **Practice tasks**

Use your Employee Management System project.

- Create `src/services/employeeApi.js` with a reusable Axios instance.
- Add `loading` and `error` to your Pinia state.
- Create an asynchronous `fetchEmployees()` action.
- Fetch employee data when `EmployeeList.vue` mounts.
- Display loading, error, and success states.
- Add an asynchronous `addEmployee()` action.
- Handle API errors inside the component using `try...catch`.

For the last task, try this pattern:

```
try {
  await employeeStore.addEmployee(employeeData)
  alert('Employee added successfully')
} catch (error) {
  alert('Unable to add employee')
}
```

Remember that the success message should appear only after the action succeeds.

## **Practice tasks answers**

We will use the following project structure:

```
src/
├── components/
│   └── EmployeeList.vue
├── services/
│   └── employeeApi.js
├── stores/
│   └── employeeStore.js
├── App.vue
└── main.js
```

## **Create employeeApi.js**

File: `src/services/employeeApi.js`

```
import axios from 'axios'

const api = axios.create({
  baseURL: 'https://jsonplaceholder.typicode.com',
  timeout: 10000,
  headers: {
    'Content-Type': 'application/json'
  }
})

export const employeeApi = {
  getEmployees() {
    return api.get('/users')
  },

  addEmployee(employee) {
    return api.post('/users', employee)
  },

  updateEmployee(id, employee) {
    return api.put(`/users/${id}`, employee)
  },

  deleteEmployee(id) {
    return api.delete(`/users/${id}`)
  }
}
```

The API service handles all HTTP requests. Components and stores do not need to create Axios requests individually.

## **Add loading and error states**

File: `src/stores/employeeStore.js`

Start with:

```
import { defineStore } from 'pinia'
import { employeeApi } from '../services/employeeApi'

export const useEmployeeStore = defineStore('employee', {
  state: () => ({
    employees: [],
    loading: false,
    error: null
  })
})
```

- `employees` stores API records.
- `loading` tracks ongoing requests.
- `error` stores request failure messages.

## **Create fetchEmployees()**

Inside the store, add:

```
actions: {
  async fetchEmployees() {
    this.loading = true
    this.error = null

    try {
      const response = await employeeApi.getEmployees()

      this.employees = response.data
    } catch (error) {
      this.error = 'Failed to load employees'
      console.error(error)
    } finally {
      this.loading = false
    }
  }
}
```

This action fetches employee records and saves them in Pinia state.

## **Fetch employees when EmployeeList.vue mounts**

File: `src/components/EmployeeList.vue`

```
<script setup>
import { onMounted } from 'vue'
import { useEmployeeStore } from '../stores/employeeStore'

const employeeStore = useEmployeeStore()

onMounted(() => {
  employeeStore.fetchEmployees()
})
</script>

<template>
  <div>
    <h2>Employee List</h2>

    <p v-if="employeeStore.loading">
      Loading employees...
    </p>

    <p v-else-if="employeeStore.error">
      {{ employeeStore.error }}
    </p>

    <div v-else>
      <div
        v-for="employee in employeeStore.employees"
        :key="employee.id"
      >
        <p>Name: {{ employee.name }}</p>
        <p>Email: {{ employee.email }}</p>

        <hr />
      </div>
    </div>
  </div>
</template>
```

`onMounted()` calls the store action after the component mounts.

The component displays the correct UI based on the current loading and error states.

## **Display loading, error, and success states**

The previous template already handles all three states:

| Condition                  | Display           |
| -------------------------- | ----------------- |
| `loading === true`         | Loading employees |
| `error` contains a message | Error message     |
| Neither condition applies  | Employee list     |

One additional improvement is to handle an empty response:

```
<template>
  <div>
    <h2>Employee List</h2>

    <p v-if="employeeStore.loading">
      Loading employees...
    </p>

    <p v-else-if="employeeStore.error">
      {{ employeeStore.error }}
    </p>

    <p v-else-if="employeeStore.employees.length === 0">
      No employees found.
    </p>

    <div v-else>
      <div
        v-for="employee in employeeStore.employees"
        :key="employee.id"
      >
        <p>{{ employee.name }}</p>
        <p>{{ employee.email }}</p>
      </div>
    </div>
  </div>
</template>
```

This covers the empty-list scenario too.

## **Create an asynchronous addEmployee() action**

Inside `employeeStore.js`, add:

```
async addEmployee(employee) {
  this.loading = true
  this.error = null

  try {
    const response = await employeeApi.addEmployee(employee)

    this.employees.push(response.data)

    return response.data
  } catch (error) {
    this.error = 'Failed to add employee'
    console.error(error)
    throw error
  } finally {
    this.loading = false
  }
}
```

The action:

- Sends employee details to the API.
- Waits for the response.
- Adds the returned employee to Pinia state.
- Returns the created employee.
- Throws an error if the request fails.

## **Handle API errors using try...catch in the component**

Create a simple employee form.

File: `src/components/EmployeeForm.vue`

```
<script setup>
import { ref } from 'vue'
import { useEmployeeStore } from '../stores/employeeStore'

const employeeStore = useEmployeeStore()

const name = ref('')
const email = ref('')

async function addEmployee() {
  if (!name.value.trim() || !email.value.trim()) {
    alert('Please fill all fields')
    return
  }

  const employeeData = {
    name: name.value,
    email: email.value
  }

  try {
    await employeeStore.addEmployee(employeeData)

    alert('Employee added successfully')

    name.value = ''
    email.value = ''
  } catch (error) {
    alert('Unable to add employee')
  }
}
</script>

<template>
  <div>
    <h2>Add Employee</h2>

    <form @submit.prevent="addEmployee">
      <input
        v-model.trim="name"
        placeholder="Employee Name"
      />

      <input
        v-model.trim="email"
        type="email"
        placeholder="Employee Email"
      />

      <button
        type="submit"
        :disabled="employeeStore.loading"
      >
        {{ employeeStore.loading ? 'Adding...' : 'Add Employee' }}
      </button>
    </form>

    <p v-if="employeeStore.error">
      {{ employeeStore.error }}
    </p>
  </div>
</template>
```

Notice this line:

```
await employeeStore.addEmployee(employeeData)
```

The component waits for the action to finish.

- If successful, it displays the success message.
- If unsuccessful, execution moves to `catch`.

## **Complete employeeStore.js**

Here is the complete version combining fetching, adding, updating, and deleting.

File: `src/stores/employeeStore.js`

```
import { defineStore } from 'pinia'
import { employeeApi } from '../services/employeeApi'

export const useEmployeeStore = defineStore('employee', {
  state: () => ({
    employees: [],
    loading: false,
    error: null
  }),

  getters: {
    totalEmployees: (state) => state.employees.length,

    totalSalary: (state) =>
      state.employees.reduce(
        (total, employee) => total + (employee.salary || 0),
        0
      )
  },

  actions: {
    async fetchEmployees() {
      this.loading = true
      this.error = null

      try {
        const response = await employeeApi.getEmployees()

        this.employees = response.data
      } catch (error) {
        this.error = 'Failed to load employees'
        console.error(error)
      } finally {
        this.loading = false
      }
    },

    async addEmployee(employee) {
      this.loading = true
      this.error = null

      try {
        const response = await employeeApi.addEmployee(employee)

        this.employees.push(response.data)

        return response.data
      } catch (error) {
        this.error = 'Failed to add employee'
        console.error(error)
        throw error
      } finally {
        this.loading = false
      }
    },

    async updateEmployee(id, updatedEmployee) {
      this.loading = true
      this.error = null

      try {
        const response = await employeeApi.updateEmployee(
          id,
          updatedEmployee
        )

        const index = this.employees.findIndex(
          employee => employee.id === id
        )

        if (index !== -1) {
          this.employees[index] = response.data
        }

        return response.data
      } catch (error) {
        this.error = 'Failed to update employee'
        console.error(error)
        throw error
      } finally {
        this.loading = false
      }
    },

    async deleteEmployee(id) {
      this.loading = true
      this.error = null

      try {
        await employeeApi.deleteEmployee(id)

        this.employees = this.employees.filter(
          employee => employee.id !== id
        )
      } catch (error) {
        this.error = 'Failed to delete employee'
        console.error(error)
        throw error
      } finally {
        this.loading = false
      }
    }
  }
})
```

Note: JSONPlaceholder returns mock responses. It does not permanently store employee changes. Its `/users` records also do not contain salary or department fields by default. Those fields need to come from your own backend or be added in your application.

For a production application, you should also avoid using one global `loading` flag for several simultaneous requests. Separate flags such as `isFetching`, `isAdding`, and `isDeleting` give better control.

## **Verify App.vue**

```
<script setup>
import EmployeeList from './components/EmployeeList.vue'
import EmployeeForm from './components/EmployeeForm.vue'
</script>

<template>
  <h1>Employee Management System</h1>

  <EmployeeForm />

  <hr />

  <EmployeeList />
</template>
```

Your `main.js` should already register Pinia:

```
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import App from './App.vue'

const app = createApp(App)

app.use(createPinia())

app.mount('#app')
```

# **Vue 3 Composition API and Reusable Composables**

Today, we will learn how professional Vue developers organize and reuse application logic.

You have already used the Composition API through:

- `ref()`
- `computed()`
- `watch()`
- `watchEffect()`
- `onMounted()`
- `defineProps()`
- `defineEmits()`

Now we will go deeper.

## **Why do we need reusable logic?**

Consider your Employee Management System.

Your `EmployeeList.vue` component handles:

- Fetching employees.
- Searching employees.
- Filtering employees.
- Deleting employees.
- Managing loading and error states.

Your `Dashboard.vue` also needs employee-related calculations.

If you put all this logic inside individual components, your code becomes difficult to maintain.

Professional Vue applications separate reusable logic into composables.

## **What is a composable?**

A composable is a JavaScript function that uses Vue's Composition API to encapsulate and reuse reactive logic.

A composable usually starts with the word `use`.

Examples:

```
useEmployees()
useSearch()
usePagination()
useAuth()
useFetch()
```

You write the logic once and reuse it across multiple components.

### **Normal function vs composable**

Normal JavaScript function:

```
function calculateTotalSalary(employees) {
  return employees.reduce(
    (total, employee) => total + employee.salary,
    0
  )
}
```

This calculates a value.

Composable:

```
import { computed } from 'vue'

export function useEmployeeStats(employees) {
  const totalSalary = computed(() => {
    return employees.value.reduce(
      (total, employee) => total + employee.salary,
      0
    )
  })

  return {
    totalSalary
  }
}
```

This uses Vue's reactive system and returns a reactive computed value.

Important difference:

- A normal function performs a calculation or operation.
- A composable manages reusable logic and often uses reactive state, computed values, watchers, or lifecycle hooks.

## **Create your first composable**

Create this folder:

```
src/
 ├── components/
 ├── composables/
 │    └── useEmployeeSearch.js
 ├── stores/
 ├── services/
 └── App.vue
```

Create:

`src/composables/useEmployeeSearch.js`

```
import { ref, computed } from 'vue'

export function useEmployeeSearch(employees) {
  const searchQuery = ref('')

  const filteredEmployees = computed(() => {
    return employees.value.filter(employee =>
      employee.name
        .toLowerCase()
        .includes(searchQuery.value.toLowerCase())
    )
  })

  return {
    searchQuery,
    filteredEmployees
  }
}
```

Understand each part.

`useEmployeeSearch(employees)`

Receives employee data from the component.

`searchQuery = ref('')`

Stores the search input reactively.

`filteredEmployees = computed(...)`

Automatically filters employees whenever the employee data or search query changes.

`return`

Makes the reactive values available to the component.

## **Use the composable in EmployeeList.vue**

```
<script setup>
import { useEmployeeStore } from '../stores/employeeStore'
import { useEmployeeSearch } from '../composables/useEmployeeSearch'

const employeeStore = useEmployeeStore()

const {
  searchQuery,
  filteredEmployees
} = useEmployeeSearch(
  computedEmployees
)
</script>

<template>
  <div>
    <h2>Employee List</h2>

    <input
      v-model="searchQuery"
      placeholder="Search employees"
    />

    <div
      v-for="employee in filteredEmployees"
      :key="employee.id"
    >
      {{ employee.name }}
    </div>
  </div>
</template>
```

There is one missing piece in the example above. We need to create a computed ref from the Pinia state.

Here is the corrected complete component:

```
<script setup>
import { computed } from 'vue'
import { useEmployeeStore } from '../stores/employeeStore'
import { useEmployeeSearch } from '../composables/useEmployeeSearch'

const employeeStore = useEmployeeStore()

const {
  searchQuery,
  filteredEmployees
} = useEmployeeSearch(
  computed(() => employeeStore.employees)
)
</script>

<template>
  <div>
    <h2>Employee List</h2>

    <input
      v-model="searchQuery"
      placeholder="Search employees"
    />

    <div
      v-for="employee in filteredEmployees"
      :key="employee.id"
    >
      {{ employee.name }}
    </div>
  </div>
</template>
```

Now the search logic is outside the component.

You can reuse `useEmployeeSearch()` in another component.

## **Create a reusable employee statistics composable**

Your dashboard needs:

- Total employees.
- Total salary.
- Average salary.
- Highest salary.

Instead of writing these calculations inside `Dashboard.vue`, create:

`src/composables/useEmployeeStats.js`

```
import { computed } from 'vue'

export function useEmployeeStats(employees) {
  const totalEmployees = computed(() => {
    return employees.value.length
  })

  const totalSalary = computed(() => {
    return employees.value.reduce(
      (total, employee) => total + employee.salary,
      0
    )
  })

  const averageSalary = computed(() => {
    return totalEmployees.value > 0
      ? totalSalary.value / totalEmployees.value
      : 0
  })

  const highestSalary = computed(() => {
    if (employees.value.length === 0) {
      return 0
    }

    return Math.max(
      ...employees.value.map(employee => employee.salary)
    )
  })

  return {
    totalEmployees,
    totalSalary,
    averageSalary,
    highestSalary
  }
}
```

Use it in `Dashboard.vue`:

```
<script setup>
import { computed } from 'vue'
import { useEmployeeStore } from '../stores/employeeStore'
import { useEmployeeStats } from '../composables/useEmployeeStats'

const employeeStore = useEmployeeStore()

const {
  totalEmployees,
  totalSalary,
  averageSalary,
  highestSalary
} = useEmployeeStats(
  computed(() => employeeStore.employees)
)
</script>

<template>
  <div>
    <h2>Employee Dashboard</h2>

    <p>Total Employees: {{ totalEmployees }}</p>
    <p>Total Salary: ₹{{ totalSalary }}</p>
    <p>Average Salary: ₹{{ averageSalary }}</p>
    <p>Highest Salary: ₹{{ highestSalary }}</p>
  </div>
</template>
```

All calculations remain reactive.

If an employee is added or deleted through Pinia, the dashboard automatically updates.

## **Important: Composables and Pinia are different**

This is a common interview topic.

| Pinia                                   | Composable                              |
| --------------------------------------- | --------------------------------------- |
| Manages shared application state        | Encapsulates reusable logic             |
| Provides central stores                 | Provides reusable functions             |
| Useful across many components and pages | Useful wherever the logic is needed     |
| Has state, getters, actions             | Uses Composition API features as needed |

Example:

- Pinia stores employee records.
- `useEmployeeSearch()` handles employee searching.
- `useEmployeeStats()` calculates employee statistics.

They work together.

## **Create a reusable loading and API composable**

Now let's learn a more practical example.

Create:

`src/composables/useFetch.js`

```
import { ref } from 'vue'

export function useFetch(url) {
  const data = ref(null)
  const loading = ref(false)
  const error = ref(null)

  async function execute() {
    loading.value = true
    error.value = null

    try {
      const response = await fetch(url)

      if (!response.ok) {
        throw new Error('Failed to fetch data')
      }

      data.value = await response.json()
    } catch (err) {
      error.value = err.message
    } finally {
      loading.value = false
    }
  }

  return {
    data,
    loading,
    error,
    execute
  }
}
```

Use it in a component:

```
<script setup>
import { onMounted } from 'vue'
import { useFetch } from '../composables/useFetch'

const {
  data,
  loading,
  error,
  execute
} = useFetch('https://jsonplaceholder.typicode.com/users')

onMounted(() => {
  execute()
})
</script>

<template>
  <div>
    <p v-if="loading">Loading...</p>

    <p v-else-if="error">{{ error }}</p>

    <div v-else-if="data">
      <div v-for="user in data" :key="user.id">
        {{ user.name }}
      </div>
    </div>
  </div>
</template>
```

This composable separates API fetching logic from the component.

One limitation: this example accepts a fixed URL string. Later, we will cover reactive parameters, cancellation, request races, and more robust API composables.

## **Composition API vs Options API**

Vue 2 applications commonly used the Options API. Vue 3 supports both Options API and Composition API.

Options API example:

```
export default {
  data() {
    return {
      count: 0
    }
  },

  methods: {
    increment() {
      this.count++
    }
  }
}
```

Composition API example:

```
<script setup>
import { ref } from 'vue'

const count = ref(0)

function increment() {
  count.value++
}
</script>

<template>
  <button @click="increment">
    {{ count }}
  </button>
</template>
```

Key differences:

- Options API organizes code by options such as `data`, `methods`, and `computed`.
- Composition API organizes code by related functionality.
- Composition API makes extracting and reusing logic easier.
- Both are valid Vue approaches.

## **Interview questions**

**What is a composable in Vue 3?**

A reusable JavaScript function that uses Vue's Composition API to encapsulate reactive logic.

**Why do composables start with&#x20;**`use`**?**

It is a naming convention that makes reusable Composition API functions easy to recognize.

**Can a composable use&#x20;**`ref()`**&#x20;and&#x20;**`computed()`**?**

Yes. It can use reactive state, computed values, watchers, lifecycle hooks, and other Composition API features.

**What is the difference between a composable and a component?**

A component manages UI and its associated behavior. A composable extracts reusable logic without defining UI.

**Can multiple components use the same composable?**

Yes. Each call usually creates its own state. If you need shared state across components, use Pinia or deliberately share state outside the composable.

## **Practice tasks**

Create these files in your project:

- `composables/useEmployeeSearch.js`
- `composables/useEmployeeStats.js`
- `composables/useFetch.js`

Then complete these tasks:

- Search employees by name using `useEmployeeSearch()`.
- Calculate total salary and average salary using `useEmployeeStats()`.
- Display the composable results in `Dashboard.vue`.
- Use `useFetch()` to fetch users from JSONPlaceholder.
- Display loading, error, and success states.
- Reuse `useEmployeeSearch()` in both `EmployeeList.vue` and another employee-related component.

## **Practice tasks answers**

We will use your existing Pinia employee store and create three reusable composables.

## **Project structure**

```
src/
├── components/
│   ├── EmployeeList.vue
│   ├── EmployeeDirectory.vue
│   └── Dashboard.vue
├── composables/
│   ├── useEmployeeSearch.js
│   ├── useEmployeeStats.js
│   └── useFetch.js
├── stores/
│   └── employeeStore.js
├── services/
│   └── employeeApi.js
├── App.vue
└── main.js
```

## **Search employees using useEmployeeSearch()**

File: `src/composables/useEmployeeSearch.js`

```
import { ref, computed } from 'vue'

export function useEmployeeSearch(employees) {
  const searchQuery = ref('')

  const filteredEmployees = computed(() => {
    return employees.value.filter(employee =>
      employee.name
        .toLowerCase()
        .includes(searchQuery.value.toLowerCase())
    )
  })

  return {
    searchQuery,
    filteredEmployees
  }
}
```

Explanation:

- `employees` receives employee data.
- `searchQuery` stores the search text.
- `computed()` filters employees whenever the search text or employee data changes.
- `return` exposes both reactive values to the component.

File: `src/components/EmployeeList.vue`

```
<script setup>
import { computed } from 'vue'
import { useEmployeeStore } from '../stores/employeeStore'
import { useEmployeeSearch } from '../composables/useEmployeeSearch'

const employeeStore = useEmployeeStore()

const {
  searchQuery,
  filteredEmployees
} = useEmployeeSearch(
  computed(() => employeeStore.employees)
)
</script>

<template>
  <div>
    <h2>Employee List</h2>

    <input
      v-model="searchQuery"
      placeholder="Search employees"
    />

    <div
      v-for="employee in filteredEmployees"
      :key="employee.id"
    >
      <p>Name: {{ employee.name }}</p>
      <p>Email: {{ employee.email }}</p>
      <hr />
    </div>

    <p v-if="filteredEmployees.length === 0">
      No employees found.
    </p>
  </div>
</template>
```

Notice:

```
computed(() => employeeStore.employees)
```

This creates a computed ref from the Pinia state.

The composable receives a reactive reference, so it detects changes to the employee array.

## **Calculate statistics using useEmployeeStats()**

File: `src/composables/useEmployeeStats.js`

```
import { computed } from 'vue'

export function useEmployeeStats(employees) {
  const totalEmployees = computed(() => {
    return employees.value.length
  })

  const totalSalary = computed(() => {
    return employees.value.reduce(
      (total, employee) => total + (employee.salary || 0),
      0
    )
  })

  const averageSalary = computed(() => {
    return totalEmployees.value > 0
      ? totalSalary.value / totalEmployees.value
      : 0
  })

  const highestSalary = computed(() => {
    if (employees.value.length === 0) {
      return 0
    }

    return Math.max(
      ...employees.value.map(employee => employee.salary || 0)
    )
  })

  return {
    totalEmployees,
    totalSalary,
    averageSalary,
    highestSalary
  }
}
```

This composable calculates four values.

| Getter           | Purpose                   |
| ---------------- | ------------------------- |
| `totalEmployees` | Counts employees          |
| `totalSalary`    | Adds employee salaries    |
| `averageSalary`  | Calculates average salary |
| `highestSalary`  | Finds the highest salary  |

## **Display statistics in Dashboard.vue**

File: `src/components/Dashboard.vue`

```
<script setup>
import { computed } from 'vue'
import { useEmployeeStore } from '../stores/employeeStore'
import { useEmployeeStats } from '../composables/useEmployeeStats'

const employeeStore = useEmployeeStore()

const {
  totalEmployees,
  totalSalary,
  averageSalary,
  highestSalary
} = useEmployeeStats(
  computed(() => employeeStore.employees)
)
</script>

<template>
  <div>
    <h2>Employee Dashboard</h2>

    <p>Total Employees: {{ totalEmployees }}</p>

    <p>Total Salary: ₹{{ totalSalary }}</p>

    <p>Average Salary: ₹{{ averageSalary }}</p>

    <p>Highest Salary: ₹{{ highestSalary }}</p>
  </div>
</template>
```

When you add or delete an employee through Pinia, these calculations update automatically.

## **Fetch users using useFetch()**

File: `src/composables/useFetch.js`

```
import { ref } from 'vue'

export function useFetch(url) {
  const data = ref(null)
  const loading = ref(false)
  const error = ref(null)

  async function execute() {
    loading.value = true
    error.value = null

    try {
      const response = await fetch(url)

      if (!response.ok) {
        throw new Error('Failed to fetch data')
      }

      data.value = await response.json()
    } catch (err) {
      error.value = err.message
    } finally {
      loading.value = false
    }
  }

  return {
    data,
    loading,
    error,
    execute
  }
}
```

Important concepts:

- `data` stores the API response.
- `loading` tracks the request.
- `error` stores the error message.
- `execute()` starts the API request.
- `finally` resets the loading state.

## **Display loading, error, and success states**

Create a component:

File: `src/components/EmployeeDirectory.vue`

```
<script setup>
import { onMounted } from 'vue'
import { useFetch } from '../composables/useFetch'

const {
  data,
  loading,
  error,
  execute
} = useFetch('https://jsonplaceholder.typicode.com/users')

onMounted(() => {
  execute()
})
</script>

<template>
  <div>
    <h2>Employee Directory</h2>

    <p v-if="loading">
      Loading employees...
    </p>

    <p v-else-if="error">
      {{ error }}
    </p>

    <div v-else-if="data">
      <div
        v-for="employee in data"
        :key="employee.id"
      >
        <p>{{ employee.name }}</p>
        <p>{{ employee.email }}</p>
        <hr />
      </div>
    </div>
  </div>
</template>
```

The component handles the UI. The composable handles the fetching logic.

## **Reuse useEmployeeSearch() in another component**

You already used the search composable in `EmployeeList.vue`.

Now use it in `EmployeeDirectory.vue` with the Pinia employee data instead of the mock API.

For this example, create another component:

File: `src/components/EmployeeSearch.vue`

```
<script setup>
import { computed } from 'vue'
import { useEmployeeStore } from '../stores/employeeStore'
import { useEmployeeSearch } from '../composables/useEmployeeSearch'

const employeeStore = useEmployeeStore()

const {
  searchQuery,
  filteredEmployees
} = useEmployeeSearch(
  computed(() => employeeStore.employees)
)
</script>

<template>
  <div>
    <h2>Search Employees</h2>

    <input
      v-model="searchQuery"
      placeholder="Search by employee name"
    />

    <ul>
      <li
        v-for="employee in filteredEmployees"
        :key="employee.id"
      >
        {{ employee.name }}
      </li>
    </ul>

    <p v-if="filteredEmployees.length === 0">
      No matching employees.
    </p>
  </div>
</template>
```

Both components reuse the same composable function.

One important detail: each call to `useEmployeeSearch()` creates its own `searchQuery`. Searching in `EmployeeList.vue` does not automatically change the search input in `EmployeeSearch.vue`.

The employee data itself remains shared through Pinia.

## **Connect components in App.vue**

```
<script setup>
import Dashboard from './components/Dashboard.vue'
import EmployeeList from './components/EmployeeList.vue'
import EmployeeSearch from './components/EmployeeSearch.vue'
import EmployeeDirectory from './components/EmployeeDirectory.vue'
</script>

<template>
  <h1>Employee Management System</h1>

  <Dashboard />

  <hr />

  <EmployeeList />

  <hr />

  <EmployeeSearch />

  <hr />

  <EmployeeDirectory />
</template>
```

## **Important workplace concepts**

| Concept    | Responsibility                     |
| ---------- | ---------------------------------- |
| Component  | UI and component-specific behavior |
| Composable | Reusable reactive logic            |
| Pinia      | Shared application state           |
| Service    | API communication                  |
| Vue Router | Navigation between pages           |

A typical professional project separates these responsibilities instead of putting everything inside `App.vue`.

One limitation to remember: our `useFetch()` is a beginner implementation. Production-grade fetching needs additional handling for changing URLs, cancellation, duplicate requests, and race conditions.

# **Advanced Vue Reactivity**

Today you’ll learn how Vue tracks changes in objects and arrays. You’ll also learn how to control which parts of your data remain reactive.

We’ll use your Employee Management System throughout.

## **What you’ll learn**

- `ref()` vs `reactive()`
- `toRef()` and `toRefs()`
- `shallowRef()`
- `readonly()`
- Common reactivity mistakes
- Practical employee management examples

## `ref()`**&#x20;vs&#x20;**`reactive()`

You already use `ref()` for reactive values.

```
import { ref } from 'vue'

const employeeName = ref('Rahul')
const salary = ref(50000)
```

For objects, `ref()` also works:

```
const employee = ref({
  id: 1,
  name: 'Rahul',
  salary: 50000
})

employee.value.salary = 60000
```

Vue tracks changes to the object.

Now let's learn `reactive()`.

## `reactive()`

`reactive()` creates a reactive object.

```
import { reactive } from 'vue'

const employee = reactive({
  id: 1,
  name: 'Rahul',
  department: 'IT',
  salary: 50000
})
```

Unlike `ref()`, you don't use `.value` to access or update the object.

```
employee.name = 'Arun'
employee.salary = 60000
```

Vue tracks these changes and updates the template.

### **Using it in a component**

`EmployeeForm.vue`

```
<script setup>
import { reactive } from 'vue'

const employee = reactive({
  name: '',
  department: '',
  salary: 0
})

function addEmployee() {
  console.log(employee.name)
  console.log(employee.department)
  console.log(employee.salary)
}
</script>

<template>
  <form @submit.prevent="addEmployee">
    <input v-model="employee.name" placeholder="Employee name">

    <input v-model="employee.department" placeholder="Department">

    <input
      v-model.number="employee.salary"
      type="number"
      placeholder="Salary"
    >

    <button type="submit">Add Employee</button>
  </form>
</template>
```

Notice:

- `reactive()` makes the entire object reactive.
- You access properties directly, such as `employee.name`.
- `v-model` updates the object properties.
- You don't write `employee.value.name`.

### **When should you use each?**

| `ref()`                                 | `reactive()`                           |
| --------------------------------------- | -------------------------------------- |
| Works with primitive values and objects | Works with objects and arrays          |
| Access through `.value` in JavaScript   | Access properties directly             |
| Easy to replace the entire value        | Replacing the entire object needs care |
| Commonly used in Composition API        | Useful for grouped form state          |

My recommendation: Use `ref()` as your default. Use `reactive()` when you want to group related form fields into one object.

## **Important limitation of&#x20;**`reactive()`

Consider this:

```
let employee = reactive({
  name: 'Rahul',
  salary: 50000
})

employee = reactive({
  name: 'Arun',
  salary: 60000
})
```

You replaced the variable with a new reactive object.

Code that previously referenced the original object still points to the old object. This is one reason `ref()` is useful when you need to replace an entire object.

## **Practice tasks**

Try these before moving ahead.

- Create a reactive `employee` object with `name`, `department`, and `salary`.
- Display all three values in the template.
- Add a button that changes the employee's salary.
- Create a reactive `newEmployee` object and bind it to a form using `v-model`.

# **Practice Answers**

Here are the complete solutions for all four tasks.

## **Create a reactive employee object**

```
<script setup>
import { reactive } from 'vue'

const employee = reactive({
  name: 'Rahul',
  department: 'IT',
  salary: 50000
})
</script>

<template>
  <h2>Employee Details</h2>

  <p>Name: {{ employee.name }}</p>
  <p>Department: {{ employee.department }}</p>
  <p>Salary: ₹{{ employee.salary }}</p>
</template>
```

Explanation:

- `reactive()` makes the employee object reactive.
- `employee.name` accesses the name.
- `employee.department` accesses the department.
- `employee.salary` accesses the salary.
- Vue updates the displayed values when these properties change.

## **Add a button to change the salary**

```
<script setup>
import { reactive } from 'vue'

const employee = reactive({
  name: 'Rahul',
  department: 'IT',
  salary: 50000
})

function increaseSalary() {
  employee.salary += 5000
}
</script>

<template>
  <h2>Employee Details</h2>

  <p>Name: {{ employee.name }}</p>
  <p>Department: {{ employee.department }}</p>
  <p>Salary: ₹{{ employee.salary }}</p>

  <button @click="increaseSalary">
    Increase Salary
  </button>
</template>
```

When you click the button:

- `increaseSalary()` executes.
- The salary increases by ₹5,000.
- Vue detects the change.
- The updated salary appears automatically.

## **Create a reactive newEmployee object and bind it to a form**

```
<script setup>
import { reactive } from 'vue'

const newEmployee = reactive({
  name: '',
  department: '',
  salary: 0
})

function addEmployee() {
  console.log('Employee Name:', newEmployee.name)
  console.log('Department:', newEmployee.department)
  console.log('Salary:', newEmployee.salary)
}
</script>

<template>
  <h2>Add Employee</h2>

  <form @submit.prevent="addEmployee">
    <input
      v-model="newEmployee.name"
      placeholder="Enter employee name"
    >

    <input
      v-model="newEmployee.department"
      placeholder="Enter department"
    >

    <input
      v-model.number="newEmployee.salary"
      type="number"
      placeholder="Enter salary"
    >

    <button type="submit">Add Employee</button>
  </form>

  <h3>Preview</h3>

  <p>Name: {{ newEmployee.name }}</p>
  <p>Department: {{ newEmployee.department }}</p>
  <p>Salary: ₹{{ newEmployee.salary }}</p>
</template>
```

Explanation:

- `v-model` connects each input to its corresponding object property.
- `.number` converts the salary input into a number.
- `@submit.prevent` prevents the browser from reloading the page.
- `addEmployee()` reads the entered values.

## **Combined Employee Management example**

This combines all the concepts into one component.

```
<script setup>
import { reactive } from 'vue'

const employee = reactive({
  name: 'Rahul',
  department: 'IT',
  salary: 50000
})

const newEmployee = reactive({
  name: '',
  department: '',
  salary: 0
})

function increaseSalary() {
  employee.salary += 5000
}

function addEmployee() {
  console.log('New Employee:', {
    name: newEmployee.name,
    department: newEmployee.department,
    salary: newEmployee.salary
  })

  newEmployee.name = ''
  newEmployee.department = ''
  newEmployee.salary = 0
}
</script>

<template>
  <h2>Existing Employee</h2>

  <p>Name: {{ employee.name }}</p>
  <p>Department: {{ employee.department }}</p>
  <p>Salary: ₹{{ employee.salary }}</p>

  <button @click="increaseSalary">
    Increase Salary
  </button>

  <hr>

  <h2>Add New Employee</h2>

  <form @submit.prevent="addEmployee">
    <input v-model="newEmployee.name" placeholder="Name">

    <input
      v-model="newEmployee.department"
      placeholder="Department"
    >

    <input
      v-model.number="newEmployee.salary"
      type="number"
      placeholder="Salary"
    >

    <button type="submit">Add Employee</button>
  </form>
</template>
```

Note: This example logs the new employee to the console and resets the form. It does not yet save the employee to an employee list.

# **&#x20;**`toRef()`**&#x20;and&#x20;**`toRefs()`

You already know how `reactive()` works.

Now let's look at a common problem developers face when extracting properties from reactive objects.

## **The problem with destructuring&#x20;**`reactive()`

Consider this example:

```
import { reactive } from 'vue'

const employee = reactive({
  name: 'Rahul',
  salary: 50000
})

const { name, salary } = employee
```

What happens here?

JavaScript extracts the values into separate variables.

- `name` contains `'Rahul'`.
- `salary` contains `50000`.

But these variables are no longer connected to the original reactive object.

For example:

```
employee.salary = 60000

console.log(employee.salary) // 60000
console.log(salary)          // 50000
```

The original object changes, but the extracted variable doesn't update.

This breaks reactivity.

## `toRef()`

`toRef()` creates a reactive reference linked to one property of a reactive object.

Syntax:

```
const propertyRef = toRef(object, 'propertyName')
```

Example:

```
import { reactive, toRef } from 'vue'

const employee = reactive({
  name: 'Rahul',
  salary: 50000
})

const salary = toRef(employee, 'salary')
```

Now update the original object:

```
employee.salary = 60000

console.log(salary.value) // 60000
```

Update the extracted reference:

```
salary.value = 70000

console.log(employee.salary) // 70000
```

Both remain connected.

Key point

`toRef()` keeps one extracted property connected to its original reactive object.

## **Practical Employee Management example**

```
<script setup>
import { reactive, toRef } from 'vue'

const employee = reactive({
  name: 'Rahul',
  department: 'IT',
  salary: 50000
})

const salary = toRef(employee, 'salary')

function increaseSalary() {
  salary.value += 5000
}
</script>

<template>
  <h2>Employee Details</h2>

  <p>Name: {{ employee.name }}</p>
  <p>Department: {{ employee.department }}</p>
  <p>Salary: ₹{{ salary }}</p>

  <button @click="increaseSalary">
    Increase Salary
  </button>
</template>
```

Notice:

- `salary` is a ref.
- In JavaScript, access it using `salary.value`.
- In the template, Vue automatically unwraps it.
- Updating `salary.value` also updates `employee.salary`.

## `toRefs()`

What if you want to extract multiple properties?

Instead of calling `toRef()` separately for every property, use `toRefs()`.

Syntax:

```
const { property1, property2 } = toRefs(object)
```

Example:

```
import { reactive, toRefs } from 'vue'

const employee = reactive({
  name: 'Rahul',
  department: 'IT',
  salary: 50000
})

const { name, department, salary } = toRefs(employee)
```

Now all three extracted properties remain reactive.

```
employee.salary = 60000

console.log(salary.value) // 60000
```

You can also update them individually:

```
name.value = 'Arun'
department.value = 'HR'
salary.value = 70000
```

These updates also change the original `employee` object.

## **Practical example using&#x20;**`toRefs()`

```
<script setup>
import { reactive, toRefs } from 'vue'

const employee = reactive({
  name: 'Rahul',
  department: 'IT',
  salary: 50000
})

const { name, department, salary } = toRefs(employee)

function updateEmployee() {
  name.value = 'Arun'
  department.value = 'HR'
  salary.value = 65000
}
</script>

<template>
  <h2>Employee Details</h2>

  <p>Name: {{ name }}</p>
  <p>Department: {{ department }}</p>
  <p>Salary: ₹{{ salary }}</p>

  <button @click="updateEmployee">
    Update Employee
  </button>
</template>
```

When you click the button, all three values update.

## `toRef()`**&#x20;vs&#x20;**`toRefs()`

| Feature    | `toRef()`            | `toRefs()`                  |
| ---------- | -------------------- | --------------------------- |
| Purpose    | Extract one property | Extract multiple properties |
| Returns    | One ref              | Object containing refs      |
| Reactivity | Preserved            | Preserved                   |
| Best use   | One property needed  | Several properties needed   |

## **Where do developers use these?**

Consider a reusable composable:

`src/composables/useEmployee.js`

```
import { reactive, toRefs } from 'vue'

export function useEmployee() {
  const employee = reactive({
    name: 'Rahul',
    department: 'IT',
    salary: 50000
  })

  function increaseSalary() {
    employee.salary += 5000
  }

  return {
    ...toRefs(employee),
    increaseSalary
  }
}
```

Use it inside a component:

```
<script setup>
import { useEmployee } from '../composables/useEmployee'

const {
  name,
  department,
  salary,
  increaseSalary
} = useEmployee()
</script>

<template>
  <p>Name: {{ name }}</p>
  <p>Department: {{ department }}</p>
  <p>Salary: ₹{{ salary }}</p>

  <button @click="increaseSalary">
    Increase Salary
  </button>
</template>
```

Here, `toRefs()` allows the composable to return individual reactive properties without losing their connection to the original object.

Important: The spread operator `...` copies the properties from the object returned by `toRefs()`. It does not remove their reactivity.

## **Practice tasks**

Try these concepts in your Employee Management project.

- Create a reactive object with `name`, `department`, and `salary`.
- Extract only `salary` using `toRef()`. Update it and verify the original object changes.
- Extract all three properties using `toRefs()`. Update the name and department.
- Create a `useEmployee.js` composable that returns all three properties using `toRefs()` and an `increaseSalary()` function.

# **&#x20;**`toRef()`**&#x20;and&#x20;**`toRefs()`**&#x20;Practice Answers**

Here are the complete solutions.

## **Extract salary using&#x20;**`toRef()`

```
<script setup>
import { reactive, toRef } from 'vue'

const employee = reactive({
  name: 'Rahul',
  department: 'IT',
  salary: 50000
})

const salary = toRef(employee, 'salary')

function increaseSalary() {
  salary.value += 5000
}
</script>

<template>
  <h2>Employee Details</h2>

  <p>Name: {{ employee.name }}</p>
  <p>Department: {{ employee.department }}</p>
  <p>Salary: ₹{{ salary }}</p>

  <button @click="increaseSalary">
    Increase Salary
  </button>
</template>
```

What happens?

- `toRef(employee, 'salary')` creates a ref linked to `employee.salary`.
- `salary.value += 5000` updates the original object.
- The template displays the updated salary.

For example, after clicking the button:

- Before: ₹50,000
- After: ₹55,000

## **Extract all properties using&#x20;**`toRefs()`

```
<script setup>
import { reactive, toRefs } from 'vue'

const employee = reactive({
  name: 'Rahul',
  department: 'IT',
  salary: 50000
})

const {
  name,
  department,
  salary
} = toRefs(employee)

function updateEmployee() {
  name.value = 'Arun'
  department.value = 'HR'
  salary.value = 65000
}
</script>

<template>
  <h2>Employee Details</h2>

  <p>Name: {{ name }}</p>
  <p>Department: {{ department }}</p>
  <p>Salary: ₹{{ salary }}</p>

  <button @click="updateEmployee">
    Update Employee
  </button>
</template>
```

After clicking the button:

| Property   | Before  | After   |
| ---------- | ------- | ------- |
| Name       | Rahul   | Arun    |
| Department | IT      | HR      |
| Salary     | ₹50,000 | ₹65,000 |

All changes also update the original `employee` object.

## **Create a reusable&#x20;**`useEmployee.js`**&#x20;composable**

File: `src/composables/useEmployee.js`

```
import { reactive, toRefs } from 'vue'

export function useEmployee() {
  const employee = reactive({
    name: 'Rahul',
    department: 'IT',
    salary: 50000
  })

  function increaseSalary() {
    employee.salary += 5000
  }

  return {
    ...toRefs(employee),
    increaseSalary
  }
}
```

Explanation:

- `reactive()` creates the employee object.
- `toRefs()` converts its properties into linked refs.
- `...` spreads those refs into the returned object.
- `increaseSalary()` updates the employee's salary.
- Other components can reuse this composable.

## **Use the composable inside a component**

File: `src/components/EmployeeDetails.vue`

```
<script setup>
import { useEmployee } from '../composables/useEmployee'

const {
  name,
  department,
  salary,
  increaseSalary
} = useEmployee()
</script>

<template>
  <h2>Employee Details</h2>

  <p>Name: {{ name }}</p>
  <p>Department: {{ department }}</p>
  <p>Salary: ₹{{ salary }}</p>

  <button @click="increaseSalary">
    Increase Salary
  </button>
</template>
```

In this component:

- `useEmployee()` calls the composable.
- The returned properties are destructured.
- The template displays their values.
- Clicking the button increases the salary.

## **Important interview question**

Why do we use `toRefs()` when destructuring a reactive object?

Answer:

Destructuring a reactive object directly extracts its current property values. Those variables lose their connection to the original reactive object.

`toRefs()` converts each property into a ref linked to the original object. This preserves reactivity even after destructuring.

# **&#x20;**`shallowRef()`**&#x20;and&#x20;**`readonly()`

You already know `ref()` and `reactive()`.

Now let's learn two more Vue reactivity tools.

- `shallowRef()` controls how deeply Vue tracks changes.
- `readonly()` prevents changes to reactive data through a particular reference.

## `shallowRef()`

First, remember how `ref()` works with objects.

```
import { ref } from 'vue'

const employee = ref({
  name: 'Rahul',
  salary: 50000
})
```

Vue makes the object deeply reactive.

This means Vue tracks both:

- Changes to the whole object.
- Changes to nested properties inside the object.

For example:

```
employee.value.salary = 60000
```

Vue detects the salary change and updates the template.

### **What is&#x20;**`shallowRef()`**?**

`shallowRef()` makes only the `.value` property reactive.

Nested properties inside the object are not automatically reactive.

```
import { shallowRef } from 'vue'

const employee = shallowRef({
  name: 'Rahul',
  salary: 50000
})
```

Now consider these two operations.

**Changing a nested property:**

```
employee.value.salary = 60000
```

Vue does not trigger an update because the nested property is not reactive.

**Replacing the entire object:**

```
employee.value = {
  name: 'Rahul',
  salary: 60000
}
```

Vue detects this replacement and updates the template.

Key difference

`ref()` tracks nested object changes.

`shallowRef()` tracks changes to `.value`, not nested properties.

## **Practical example**

```
<script setup>
import { shallowRef } from 'vue'

const employee = shallowRef({
  name: 'Rahul',
  salary: 50000
})

function updateSalary() {
  employee.value.salary = 60000
}

function replaceEmployee() {
  employee.value = {
    name: 'Rahul',
    salary: 60000
  }
}
</script>

<template>
  <h2>Employee Details</h2>

  <p>Name: {{ employee.name }}</p>
  <p>Salary: ₹{{ employee.salary }}</p>

  <button @click="updateSalary">
    Change Nested Salary
  </button>

  <button @click="replaceEmployee">
    Replace Employee Object
  </button>
</template>
```

Expected behavior:

| Action                | Template update |
| --------------------- | --------------- |
| Change nested salary  | No              |
| Replace entire object | Yes             |

Note: The nested salary changes in JavaScript memory. Vue simply does not detect it as a reactive change.

## `triggerRef()`

What if you intentionally want to change a nested property while using `shallowRef()`?

Vue provides `triggerRef()`.

It manually triggers an update for the shallow ref.

```
import { shallowRef, triggerRef } from 'vue'

const employee = shallowRef({
  name: 'Rahul',
  salary: 50000
})

function updateSalary() {
  employee.value.salary = 60000

  triggerRef(employee)
}
```

Now Vue updates the template after `triggerRef(employee)` runs.

### **When should you use&#x20;**`shallowRef()`**?**

Use it when:

- You work with large objects.
- You don't need deep reactivity.
- You use external libraries that manage their own state.
- You want to trigger updates only when replacing the entire value.

For ordinary employee forms and lists, `ref()` or `reactive()` is usually the better choice.

## `readonly()`

Now let's learn how to prevent accidental modifications.

Suppose you have employee data:

```
import { reactive } from 'vue'

const employee = reactive({
  name: 'Rahul',
  salary: 50000
})
```

You want another part of your application to read this information but not modify it.

Use `readonly()`.

```
import { reactive, readonly } from 'vue'

const employee = reactive({
  name: 'Rahul',
  salary: 50000
})

const readonlyEmployee = readonly(employee)
```

Now try changing the original data through the readonly reference:

```
readonlyEmployee.salary = 60000
```

Vue blocks the modification and displays a warning in development mode.

The original salary remains ₹50,000.

However, changing the original object still works:

```
employee.salary = 60000
```

The readonly reference reflects the updated salary because it is connected to the original object.

### **Practical Employee Management example**

```
<script setup>
import { reactive, readonly } from 'vue'

const employee = reactive({
  name: 'Rahul',
  department: 'IT',
  salary: 50000
})

const employeeDetails = readonly(employee)

function increaseSalary() {
  employee.salary += 5000
}
</script>

<template>
  <h2>Employee Details</h2>

  <p>Name: {{ employeeDetails.name }}</p>
  <p>Department: {{ employeeDetails.department }}</p>
  <p>Salary: ₹{{ employeeDetails.salary }}</p>

  <button @click="increaseSalary">
    Increase Salary
  </button>
</template>
```

Here:

- `employeeDetails` provides read-only access.
- The template displays the information.
- `increaseSalary()` modifies the original `employee`.
- The readonly view reflects the updated salary.

Important: `readonly()` is not a security feature. It protects against accidental mutations through that reference. It does not replace backend authorization or access control.

## `readonly()`**&#x20;vs&#x20;**`shallowRef()`

| Feature           | `readonly()`                          | `shallowRef()`                      |
| ----------------- | ------------------------------------- | ----------------------------------- |
| Main purpose      | Prevent modifications                 | Limit reactivity depth              |
| Nested properties | Read-only                             | Not automatically reactive          |
| Tracks changes    | Reflects changes from original source | Tracks `.value` replacement         |
| Typical use       | Shared read-only data                 | Large or externally managed objects |

## **Interview questions**

**What is the difference between&#x20;**`ref()`**&#x20;and&#x20;**`shallowRef()`**?**

Answer: `ref()` deeply converts object values into reactive objects. `shallowRef()` tracks only changes to its `.value` property.

**What is&#x20;**`triggerRef()`**?**

Answer: It manually triggers effects associated with a shallow ref after nested data changes.

**What is&#x20;**`readonly()`**?**

Answer: It creates a deeply readonly proxy of an object. Attempts to modify data through that proxy are blocked.

**Does&#x20;**`readonly()`**&#x20;prevent changes to the original object?**

Answer: No. Changes through the original reactive object are allowed and reflected in the readonly reference.

## **Practice tasks**

Try these in your Employee Management project.

- Create an employee object using `shallowRef()`. Change its nested salary and observe the result.
- Use `triggerRef()` to update the template after changing the nested salary.
- Replace the entire employee object and observe the update without using `triggerRef()`.
- Create a reactive employee object and expose it through `readonly()`.
- Try changing the salary through the readonly reference, then change it through the original object.

# **&#x20;**`shallowRef()`**&#x20;and&#x20;**`readonly()`**&#x20;Practice Answers**

Here are the complete solutions for all five tasks.

## **Create an employee using&#x20;**`shallowRef()`

```
<script setup>
import { shallowRef } from 'vue'

const employee = shallowRef({
  name: 'Rahul',
  department: 'IT',
  salary: 50000
})

function updateSalary() {
  employee.value.salary = 60000
}
</script>

<template>
  <h2>Employee Details</h2>

  <p>Name: {{ employee.name }}</p>
  <p>Department: {{ employee.department }}</p>
  <p>Salary: ₹{{ employee.salary }}</p>

  <button @click="updateSalary">
    Update Salary
  </button>
</template>
```

Expected result:

- Initial salary: ₹50,000.
- After clicking: the salary changes in memory to ₹60,000.
- The template does not automatically update.

Why? `shallowRef()` does not track nested property changes.

## **Use&#x20;**`triggerRef()`**&#x20;to update the template**

```
<script setup>
import { shallowRef, triggerRef } from 'vue'

const employee = shallowRef({
  name: 'Rahul',
  department: 'IT',
  salary: 50000
})

function updateSalary() {
  employee.value.salary = 60000

  triggerRef(employee)
}
</script>

<template>
  <h2>Employee Details</h2>

  <p>Name: {{ employee.name }}</p>
  <p>Salary: ₹{{ employee.salary }}</p>

  <button @click="updateSalary">
    Update Salary
  </button>
</template>
```

Now the template updates after clicking the button.

Remember:

```
employee.value.salary = 60000
triggerRef(employee)
```

The first statement changes the nested property.

The second statement tells Vue to trigger effects associated with the shallow ref.

## **Replace the entire employee object**

You don't need `triggerRef()` when replacing `.value`.

```
<script setup>
import { shallowRef } from 'vue'

const employee = shallowRef({
  name: 'Rahul',
  department: 'IT',
  salary: 50000
})

function replaceEmployee() {
  employee.value = {
    name: 'Arun',
    department: 'HR',
    salary: 65000
  }
}
</script>

<template>
  <h2>Employee Details</h2>

  <p>Name: {{ employee.name }}</p>
  <p>Department: {{ employee.department }}</p>
  <p>Salary: ₹{{ employee.salary }}</p>

  <button @click="replaceEmployee">
    Replace Employee
  </button>
</template>
```

Expected result:

| Property   | Before  | After   |
| ---------- | ------- | ------- |
| Name       | Rahul   | Arun    |
| Department | IT      | HR      |
| Salary     | ₹50,000 | ₹65,000 |

Vue detects the new `.value` assignment and updates the template.

## **Create a readonly employee object**

```
<script setup>
import { reactive, readonly } from 'vue'

const employee = reactive({
  name: 'Rahul',
  department: 'IT',
  salary: 50000
})

const readonlyEmployee = readonly(employee)
</script>

<template>
  <h2>Employee Details</h2>

  <p>Name: {{ readonlyEmployee.name }}</p>
  <p>Department: {{ readonlyEmployee.department }}</p>
  <p>Salary: ₹{{ readonlyEmployee.salary }}</p>
</template>
```

Here:

- `employee` is the original reactive object.
- `readonlyEmployee` provides read-only access.
- You can display its properties.
- You cannot modify its properties through the readonly reference.

## **Compare readonly and original object modifications**

```
<script setup>
import { reactive, readonly } from 'vue'

const employee = reactive({
  name: 'Rahul',
  salary: 50000
})

const readonlyEmployee = readonly(employee)

function updateThroughReadonly() {
  readonlyEmployee.salary = 60000
}

function updateOriginal() {
  employee.salary = 70000
}
</script>

<template>
  <h2>Employee Details</h2>

  <p>Name: {{ readonlyEmployee.name }}</p>
  <p>Salary: ₹{{ readonlyEmployee.salary }}</p>

  <button @click="updateThroughReadonly">
    Update Through Readonly
  </button>

  <button @click="updateOriginal">
    Update Original Object
  </button>
</template>
```

Expected behavior:

| Action                  | Result                                 |
| ----------------------- | -------------------------------------- |
| Update through readonly | Blocked, Vue warns in development mode |
| Update original object  | Allowed                                |
| Display readonly object | Shows the latest original values       |

# **Vue Reactivity Pitfalls and Debugging**

You have learned several Vue reactivity APIs. Now let's understand the mistakes developers encounter in real projects.

We'll use your Employee Management System examples.

## **Reactivity pitfall: Destructuring a reactive object**

Consider:

```
import { reactive } from 'vue'

const employee = reactive({
  name: 'Rahul',
  salary: 50000
})

const { salary } = employee
```

Now update the original object:

```
employee.salary = 60000

console.log(salary) // 50000
```

Why?

- Destructuring extracts the current value.
- The extracted variable is not linked to the reactive property.
- The original object remains reactive.

**Correct solution:**

```
import { reactive, toRefs } from 'vue'

const employee = reactive({
  name: 'Rahul',
  salary: 50000
})

const { salary } = toRefs(employee)

employee.salary = 60000

console.log(salary.value) // 60000
```

Use `toRef()` for one property and `toRefs()` for multiple properties.

## **Reactivity pitfall: Replacing a reactive object**

Consider:

```
import { reactive } from 'vue'

let employee = reactive({
  name: 'Rahul',
  salary: 50000
})

employee = reactive({
  name: 'Arun',
  salary: 60000
})
```

The variable now points to a new reactive object.

Any existing references to the old object still point to the old object.

For example:

```
const originalEmployee = employee

employee = reactive({
  name: 'Arun',
  salary: 60000
})

console.log(originalEmployee.name) // Rahul
console.log(employee.name)         // Arun
```

**Better solution: Use&#x20;**`ref()`**&#x20;when you need to replace the entire object.**

```
import { ref } from 'vue'

const employee = ref({
  name: 'Rahul',
  salary: 50000
})

employee.value = {
  name: 'Arun',
  salary: 60000
}
```

Vue tracks the replacement.

## **Reactivity pitfall: Forgetting&#x20;**`.value`**&#x20;in JavaScript**

Consider:

```
import { ref } from 'vue'

const salary = ref(50000)

salary = 60000
```

This is incorrect because `salary` is a constant ref.

You must update its value:

```
salary.value = 60000
```

Remember:

| Location     | Access         |
| ------------ | -------------- |
| JavaScript   | `salary.value` |
| Vue template | `salary`       |

Vue automatically unwraps refs in templates in the usual top-level binding cases.

## **Reactivity pitfall: Losing reactivity when returning a reactive object**

Consider a composable:

```
import { reactive } from 'vue'

export function useEmployee() {
  const employee = reactive({
    name: 'Rahul',
    salary: 50000
  })

  return {
    employee
  }
}
```

Using the composable:

```
const { employee } = useEmployee()
```

This is fine. You are extracting the entire reactive object, not individual primitive properties.

But this is different:

```
const { name, salary } = employee
```

Those extracted values lose their reactive connection.

Use `toRefs()` when returning individual properties:

```
import { reactive, toRefs } from 'vue'

export function useEmployee() {
  const employee = reactive({
    name: 'Rahul',
    salary: 50000
  })

  return {
    ...toRefs(employee)
  }
}
```

## **Reactivity pitfall: Mutating props**

Consider a child component:

```
<script setup>
const props = defineProps({
  employee: Object
})

function updateSalary() {
  props.employee.salary = 60000
}
</script>
```

This is a poor component design.

Props are one-way inputs from parent to child. Mutating an object nested inside a prop is technically possible in some cases, but it breaks clear ownership and makes debugging harder.

**Better solution: Emit an event to the parent.**

Child component:

```
<script setup>
const props = defineProps({
  employee: Object
})

const emit = defineEmits(['update-salary'])

function updateSalary() {
  emit('update-salary', {
    id: props.employee.id,
    salary: 60000
  })
}
</script>

<template>
  <p>{{ props.employee.name }}</p>

  <button @click="updateSalary">
    Update Salary
  </button>
</template>
```

Parent component:

```
<script setup>
import { ref } from 'vue'
import EmployeeCard from './components/EmployeeCard.vue'

const employee = ref({
  id: 1,
  name: 'Rahul',
  salary: 50000
})

function updateEmployeeSalary(payload) {
  employee.value.salary = payload.salary
}
</script>

<template>
  <EmployeeCard
    :employee="employee"
    @update-salary="updateEmployeeSalary"
  />
</template>
```

The parent owns the data. The child requests the update through an event.

## **Debugging reactivity with Vue Devtools**

Vue Devtools helps you inspect your application while it runs.

You can use it to:

- Inspect component hierarchy.
- View component props.
- Inspect Pinia stores.
- Track component events.
- Identify which component owns particular data.

Install the Vue Devtools browser extension or follow the official setup instructions for your development environment.

## **Debugging with&#x20;**`console.log()`

Suppose the employee salary is not updating.

```
function updateSalary() {
  console.log('Before:', employee.value.salary)

  employee.value.salary += 5000

  console.log('After:', employee.value.salary)
}
```

This helps you verify whether the JavaScript value changed.

If the console shows the correct value but the UI does not update, investigate whether the value is reactive and whether the template uses the correct reference.

## **Debugging with&#x20;**`isRef()`**&#x20;and&#x20;**`isReactive()`

Vue provides utility functions to check whether a value is a ref or a reactive object.

```
import {
  ref,
  reactive,
  isRef,
  isReactive
} from 'vue'

const salary = ref(50000)

const employee = reactive({
  name: 'Rahul',
  salary: 50000
})

console.log(isRef(salary))       // true
console.log(isReactive(employee)) // true
console.log(isRef(employee))     // false
```

These are useful when debugging reusable composables and complex state.

## **Workplace debugging scenario**

Imagine you receive this Jira ticket:

**BUG-1042: Employee salary not updating**

High priority

**Issue**

When HR updates an employee's salary, the displayed salary remains unchanged.

**Expected behavior**

The updated salary should appear immediately without refreshing the page.

**Your investigation**

- Check whether the salary variable is reactive.
- Check whether destructuring broke reactivity.
- Check whether the parent component owns the employee data.
- Check whether the child emits the correct event.
- Check the browser console and Vue Devtools.

This is how you should approach a real debugging ticket. First reproduce the issue. Then identify the source of the problem. Finally, fix it and verify the expected behavior.

## **Interview questions**

**Why does destructuring a reactive object sometimes break reactivity?**

Because destructuring extracts property values instead of maintaining a connection to the original reactive object. Use `toRef()` or `toRefs()`.

**When should you use&#x20;**`ref()`**&#x20;instead of&#x20;**`reactive()`**?**

Use `ref()` for primitive values and when you need to replace an entire value or object. Use `reactive()` when grouping related object properties.

**What is the difference between&#x20;**`shallowRef()`**&#x20;and&#x20;**`ref()`**?**

`ref()` deeply converts object values into reactive objects. `shallowRef()` tracks only changes to its `.value` property.

**Why should child components avoid mutating props?**

The parent should own and control the data. The child should communicate changes through emitted events.

**How do you debug a Vue reactivity issue?**

Inspect the data flow, check whether the value is reactive, use console logs and Vue Devtools, and verify that the component receives the updated value.

## **Practice tasks**

Try these debugging exercises.

**Exercise: Find the reactivity problem**

```
import { reactive } from 'vue'

const employee = reactive({
  name: 'Rahul',
  salary: 50000
})

const { salary } = employee

function increaseSalary() {
  employee.salary += 5000
}
```

Why doesn't the extracted `salary` variable update?

**Exercise: Fix the object replacement**

```
import { reactive } from 'vue'

let employee = reactive({
  name: 'Rahul',
  salary: 50000
})

function updateEmployee() {
  employee = {
    name: 'Arun',
    salary: 60000
  }
}
```

Rewrite this using `ref()`.

**Exercise: Fix the composable**

```
import { reactive } from 'vue'

export function useEmployee() {
  const employee = reactive({
    name: 'Rahul',
    salary: 50000
  })

  const { name, salary } = employee

  return {
    name,
    salary
  }
}
```

Rewrite it so both returned properties remain reactive.

**Exercise: Fix the component communication**

A child component directly changes `props.employee.salary`.

Rewrite the approach using `defineEmits()` and let the parent update the salary.

# **Reactivity Debugging Exercise Answers**

Here are the complete solutions for all four exercises.

## **Fix destructuring reactivity**

Original problem:

```
const { salary } = employee
```

This extracts the current salary value. It does not preserve the reactive connection.

Correct solution:

```
import { reactive, toRef } from 'vue'

const employee = reactive({
  name: 'Rahul',
  salary: 50000
})

const salary = toRef(employee, 'salary')

function increaseSalary() {
  employee.salary += 5000
}

console.log(salary.value) // 50000

increaseSalary()

console.log(salary.value) // 55000
```

You can also use `toRefs()` if you need multiple properties.

```
import { reactive, toRefs } from 'vue'

const employee = reactive({
  name: 'Rahul',
  salary: 50000
})

const { name, salary } = toRefs(employee)
```

## **Fix object replacement using&#x20;**`ref()`

Original problem:

```
let employee = reactive({
  name: 'Rahul',
  salary: 50000
})
```

Replacing the reactive object loses the original reactive reference.

Correct solution:

```
import { ref } from 'vue'

const employee = ref({
  name: 'Rahul',
  salary: 50000
})

function updateEmployee() {
  employee.value = {
    name: 'Arun',
    salary: 60000
  }
}
```

In JavaScript, use `.value` to replace the object.

In the Vue template:

```
<template>
  <p>Name: {{ employee.name }}</p>
  <p>Salary: ₹{{ employee.salary }}</p>

  <button @click="updateEmployee">
    Update Employee
  </button>
</template>
```

Vue automatically unwraps the top-level ref in the template.

## **Fix the composable**

Original problem:

```
const { name, salary } = employee
```

This destructuring loses reactivity.

Correct solution:

File: `src/composables/useEmployee.js`

```
import { reactive, toRefs } from 'vue'

export function useEmployee() {
  const employee = reactive({
    name: 'Rahul',
    salary: 50000
  })

  const { name, salary } = toRefs(employee)

  return {
    name,
    salary
  }
}
```

Use it inside a component:

```
<script setup>
import { useEmployee } from '../composables/useEmployee'

const {
  name,
  salary
} = useEmployee()
</script>

<template>
  <h2>Employee Details</h2>

  <p>Name: {{ name }}</p>
  <p>Salary: ₹{{ salary }}</p>
</template>
```

Both properties remain reactive.

## **Fix child-parent communication**

The child should emit an event instead of directly modifying the parent's data.

Child component:

File: `src/components/EmployeeCard.vue`

```
<script setup>
const props = defineProps({
  employee: {
    type: Object,
    required: true
  }
})

const emit = defineEmits(['update-salary'])

function updateSalary() {
  emit('update-salary', {
    id: props.employee.id,
    salary: 60000
  })
}
</script>

<template>
  <h3>{{ props.employee.name }}</h3>

  <p>Salary: ₹{{ props.employee.salary }}</p>

  <button @click="updateSalary">
    Update Salary
  </button>
</template>
```

Parent component:

File: `src/App.vue`

```
<script setup>
import { ref } from 'vue'
import EmployeeCard from './components/EmployeeCard.vue'

const employee = ref({
  id: 1,
  name: 'Rahul',
  salary: 50000
})

function updateEmployeeSalary(payload) {
  if (payload.id === employee.value.id) {
    employee.value.salary = payload.salary
  }
}
</script>

<template>
  <EmployeeCard
    :employee="employee"
    @update-salary="updateEmployeeSalary"
  />
</template>
```

What happens?

1. The parent passes employee data to the child using props.
2. The child emits `update-salary`.
3. The parent receives the salary and employee ID.
4. The parent updates its employee object.
5. Vue updates the child component automatically.

This follows Vue's one-way data flow.

## **Complete revision**

You have covered the following topics.

| Topic                   | What you learned                                    |
| ----------------------- | --------------------------------------------------- |
| `reactive()`            | Create reactive objects                             |
| `toRef()`               | Preserve reactivity for one extracted property      |
| `toRefs()`              | Preserve reactivity for multiple properties         |
| `shallowRef()`          | Track only `.value` changes                         |
| `triggerRef()`          | Manually trigger shallow ref effects                |
| `readonly()`            | Prevent modifications through a readonly reference  |
| Reactivity pitfalls     | Avoid losing reactivity                             |
| Debugging               | `isRef()`, `isReactive()`, console and Vue Devtools |
| Component communication | Props and emitted events                            |

# **Vue 3 Lifecycle Hooks**

Today you'll learn how Vue components are created, displayed, updated, and removed.

This is important for real workplace development because components often need to:

- Fetch employee data when a page opens.
- Start timers or event listeners.
- Respond when data changes.
- Clean up resources when a component closes.
- Avoid memory leaks.

## **What is the Vue component lifecycle?**

A Vue component passes through different stages during its lifetime.

The main stages are:

| Stage      | Meaning                                             |
| ---------- | --------------------------------------------------- |
| Creation   | Vue initializes the component                       |
| Mounting   | Vue prepares and inserts the component into the DOM |
| Updating   | Reactive data changes and the DOM updates           |
| Unmounting | Vue removes the component from the DOM              |

Lifecycle hooks let you run code at specific stages.

## `onMounted()`

`onMounted()` runs after Vue creates the component and inserts its DOM into the page.

Syntax:

```
import { onMounted } from 'vue'

onMounted(() => {
  console.log('Component mounted')
})
```

### **Practical example: Fetch employees when the page opens**

File: `src/views/EmployeeList.vue`

```
<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'

const employees = ref([])
const loading = ref(false)
const error = ref('')

async function fetchEmployees() {
  loading.value = true
  error.value = ''

  try {
    const response = await axios.get(
      'https://jsonplaceholder.typicode.com/users'
    )

    employees.value = response.data
  } catch (err) {
    error.value = 'Failed to fetch employees'
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  fetchEmployees()
})
</script>

<template>
  <h2>Employee List</h2>

  <p v-if="loading">Loading employees...</p>

  <p v-else-if="error">{{ error }}</p>

  <ul v-else>
    <li
      v-for="employee in employees"
      :key="employee.id"
    >
      {{ employee.name }}
    </li>
  </ul>
</template>
```

What happens?

1. Vue initializes the component.
2. Vue renders its template.
3. Vue inserts the component into the DOM.
4. `onMounted()` executes.
5. `fetchEmployees()` calls the API.
6. The response updates `employees`.
7. Vue updates the employee list.

Note: JSONPlaceholder is a mock API. Its `/users` endpoint returns sample users, not your actual employee records.

## `onUpdated()`

`onUpdated()` runs after Vue updates the component's DOM because of a reactive state change.

Example:

```
<script setup>
import { ref, onUpdated } from 'vue'

const count = ref(0)

function increaseCount() {
  count.value++
}

onUpdated(() => {
  console.log('DOM updated')
})
</script>

<template>
  <h2>Counter: {{ count }}</h2>

  <button @click="increaseCount">
    Increase
  </button>
</template>
```

When you click the button:

- `count` increases.
- Vue detects the reactive change.
- Vue updates the DOM.
- `onUpdated()` runs.

Important: `onUpdated()` runs after component updates. It does not run only once.

Avoid changing the same reactive state inside `onUpdated()` without a clear condition. This can create an infinite update loop.

## `onUnmounted()`

`onUnmounted()` runs after Vue removes a component from the DOM.

You often use it to clean up:

- Timers.
- Event listeners.
- Subscriptions.
- WebSocket connections.
- Other resources created by the component.

### **Practical example: Clear an interval**

```
<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const seconds = ref(0)

let timer

onMounted(() => {
  timer = setInterval(() => {
    seconds.value++
  }, 1000)
})

onUnmounted(() => {
  clearInterval(timer)

  console.log('Timer cleared')
})
</script>

<template>
  <h2>Timer: {{ seconds }}</h2>
</template>
```

What happens?

1. Component mounts.
2. `setInterval()` starts a timer.
3. The counter increases every second.
4. Component is removed.
5. `onUnmounted()` runs.
6. `clearInterval()` stops the timer.

Without cleanup, the timer could continue running after the component disappears.

## **Remaining lifecycle hooks**

Vue 3 provides six commonly used Composition API lifecycle hooks.

| Hook                | When it runs                                  |
| ------------------- | --------------------------------------------- |
| `onBeforeMount()`   | Before the component is inserted into the DOM |
| `onMounted()`       | After the component is inserted into the DOM  |
| `onBeforeUpdate()`  | Before Vue updates the DOM                    |
| `onUpdated()`       | After Vue updates the DOM                     |
| `onBeforeUnmount()` | Before the component is removed               |
| `onUnmounted()`     | After the component is removed                |

### `onBeforeMount()`

Runs immediately before the initial DOM mounting.

```
import { onBeforeMount } from 'vue'

onBeforeMount(() => {
  console.log('Before mounting')
})
```

### `onBeforeUpdate()`

Runs before Vue updates the DOM following a reactive change.

```
import { ref, onBeforeUpdate } from 'vue'

const count = ref(0)

onBeforeUpdate(() => {
  console.log('DOM is about to update')
})
```

### `onBeforeUnmount()`

Runs immediately before Vue removes the component.

```
import { onBeforeUnmount } from 'vue'

onBeforeUnmount(() => {
  console.log('Component is about to be removed')
})
```

You can use this hook to perform actions immediately before cleanup.

## **Lifecycle execution order**

For a component's initial render:

```
setup()
   ↓
onBeforeMount()
   ↓
Component DOM inserted
   ↓
onMounted()
```

When reactive data changes:

```
Reactive data changes
   ↓
onBeforeUpdate()
   ↓
DOM updated
   ↓
onUpdated()
```

When the component is removed:

```
onBeforeUnmount()
   ↓
Component removed
   ↓
onUnmounted()
```

These are the main execution sequences to remember.

## **Important lifecycle rules**

- Register Composition API lifecycle hooks synchronously during `setup()` or `<script setup>`.
- You do not need to call `onMounted()` from inside a button click.
- Use `onMounted()` for work that needs the component to be mounted.
- Use `onUnmounted()` to clean up resources.
- Don't use `onUpdated()` as a replacement for `watch()`.

## **Interview questions**

**What is a lifecycle hook in Vue?**

A lifecycle hook lets you execute code at a specific stage of a component's lifetime.

**When do you use&#x20;**`onMounted()`**?**

For initial API calls, DOM-dependent operations, and setting up resources after the component mounts.

**What is the difference between&#x20;**`onMounted()`**&#x20;and&#x20;**`onUpdated()`**?**

`onMounted()` runs after the initial DOM insertion. `onUpdated()` runs after subsequent DOM updates.

**Why do we use&#x20;**`onUnmounted()`**?**

To clean up timers, event listeners, subscriptions, and other resources when a component is removed.

**Does&#x20;**`onUpdated()`**&#x20;run when a component first mounts?**

No. The initial rendering uses the mounting lifecycle hooks. `onUpdated()` handles subsequent updates.

## **Practice tasks**

Use your Employee Management System.

- Display a message in the console when `EmployeeList.vue` mounts.
- Fetch employees using Axios inside `onMounted()`.
- Create a counter and log a message whenever its DOM updates using `onUpdated()`.
- Create a timer using `setInterval()` and clear it using `onUnmounted()`.
- Create a component with a button that shows and hides an employee details component. Log messages using `onBeforeUnmount()` and `onUnmounted()`.

# **Lifecycle Hooks Practice Answers**

Here are the complete solutions for all five tasks.

## **Display a message when EmployeeList.vue mounts**

File: `src/views/EmployeeList.vue`

```
<script setup>
import { onMounted } from 'vue'

onMounted(() => {
  console.log('EmployeeList component mounted')
})
</script>

<template>
  <h2>Employee List</h2>
</template>
```

Explanation:

- `onMounted()` registers a lifecycle callback.
- Vue executes it after inserting the component into the DOM.
- Open your browser console to see the message.

## **Fetch employees using Axios inside&#x20;**`onMounted()`

```
<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'

const employees = ref([])
const loading = ref(false)
const error = ref('')

async function fetchEmployees() {
  loading.value = true
  error.value = ''

  try {
    const response = await axios.get(
      'https://jsonplaceholder.typicode.com/users'
    )

    employees.value = response.data
  } catch (err) {
    error.value = 'Failed to fetch employees'
    console.error(err)
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  fetchEmployees()
})
</script>

<template>
  <h2>Employee List</h2>

  <p v-if="loading">Loading employees...</p>

  <p v-else-if="error">{{ error }}</p>

  <ul v-else>
    <li
      v-for="employee in employees"
      :key="employee.id"
    >
      {{ employee.name }} - {{ employee.email }}
    </li>
  </ul>
</template>
```

Explanation:

- `onMounted()` calls `fetchEmployees()` when the component mounts.
- Axios sends a GET request.
- `response.data` contains the returned employee-like records.
- `employees.value` stores the response.
- `finally` resets the loading state whether the request succeeds or fails.

Note: JSONPlaceholder provides sample user data. It does not return your actual Employee Management System records.

## **Create a counter using&#x20;**`onUpdated()`

```
<script setup>
import { ref, onUpdated } from 'vue'

const count = ref(0)

function increaseCount() {
  count.value++
}

onUpdated(() => {
  console.log('Counter component DOM updated')
})
</script>

<template>
  <h2>Counter: {{ count }}</h2>

  <button @click="increaseCount">
    Increase Counter
  </button>
</template>
```

Expected behavior:

- Initial value is `0`.
- Click the button.
- Counter becomes `1`.
- Vue updates the DOM.
- `onUpdated()` executes.

The console message appears after each subsequent DOM update.

## **Create a timer and clear it using&#x20;**`onUnmounted()`

```
<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const seconds = ref(0)

let timer = null

onMounted(() => {
  timer = setInterval(() => {
    seconds.value++
  }, 1000)
})

onUnmounted(() => {
  clearInterval(timer)

  console.log('Timer stopped')
})
</script>

<template>
  <h2>Timer</h2>

  <p>Seconds: {{ seconds }}</p>
</template>
```

Explanation:

- `setInterval()` executes its callback every 1,000 milliseconds.
- `seconds.value++` updates the counter.
- `onUnmounted()` clears the interval.
- The timer stops when Vue removes the component.

## **Show and hide an employee details component**

This exercise combines conditional rendering with lifecycle hooks.

Create two files.

File: `src/components/EmployeeDetails.vue`

```
<script setup>
import {
  onMounted,
  onBeforeUnmount,
  onUnmounted
} from 'vue'

onMounted(() => {
  console.log('EmployeeDetails mounted')
})

onBeforeUnmount(() => {
  console.log('EmployeeDetails is about to unmount')
})

onUnmounted(() => {
  console.log('EmployeeDetails unmounted')
})
</script>

<template>
  <h2>Employee Details</h2>

  <p>Name: Rahul</p>
  <p>Department: IT</p>
  <p>Salary: ₹50,000</p>
</template>
```

File: `src/App.vue`

```
<script setup>
import { ref } from 'vue'
import EmployeeDetails from './components/EmployeeDetails.vue'

const showEmployee = ref(true)

function toggleEmployee() {
  showEmployee.value = !showEmployee.value
}
</script>

<template>
  <h1>Employee Management System</h1>

  <button @click="toggleEmployee">
    {{ showEmployee ? 'Hide Employee' : 'Show Employee' }}
  </button>

  <EmployeeDetails v-if="showEmployee" />
</template>
```

What happens?

When the page first opens:

```
EmployeeDetails mounted
```

When you click Hide Employee:

```
EmployeeDetails is about to unmount
EmployeeDetails unmounted
```

When you click Show Employee again:

```
EmployeeDetails mounted
```

Important: `v-if` removes and recreates the component. With `v-show`, Vue only changes its CSS display property, so the component remains mounted.

## **Revision**

All five exercises completed

| Lifecycle hook      | Purpose                      |
| ------------------- | ---------------------------- |
| `onBeforeMount()`   | Before initial DOM insertion |
| `onMounted()`       | After initial DOM insertion  |
| `onBeforeUpdate()`  | Before DOM updates           |
| `onUpdated()`       | After DOM updates            |
| `onBeforeUnmount()` | Before component removal     |
| `onUnmounted()`     | After component removal      |

### **Important workplace knowledge**

Remember these three common patterns:

- Initial API calls: `onMounted()`.
- DOM-dependent operations: `onMounted()`.
- Cleanup of timers and event listeners: `onUnmounted()`.

One more important point: If an API request is still running when a component unmounts, consider cancelling it using `AbortController` or Axios cancellation to avoid unnecessary work.

# **Advanced Lifecycle Concepts**

Today we'll cover four important concepts used in professional Vue applications.

- `nextTick()`
- Lifecycle hooks with asynchronous operations
- API request cancellation
- Memory leak prevention

## `nextTick()`

First, understand a common Vue behavior.

When you update reactive data, Vue does not immediately update the DOM in the same line of JavaScript.

Vue schedules the DOM update and applies it during its next update cycle.

Consider:

```
<script setup>
import { ref } from 'vue'

const message = ref('Hello')

function updateMessage() {
  message.value = 'Welcome to Vue'

  console.log(document.querySelector('#message').textContent)
}
</script>

<template>
  <p id="message">{{ message }}</p>

  <button @click="updateMessage">
    Update Message
  </button>
</template>
```

You might expect the console to display:

```
Welcome to Vue
```

But it can display:

```
Hello
```

Why?

- JavaScript changes `message.value`.
- Vue schedules the DOM update.
- Your next JavaScript statement runs before Vue updates the DOM.

### **How does&#x20;**`nextTick()`**&#x20;solve this?**

`nextTick()` waits until Vue finishes its pending DOM update.

Syntax:

```
import { nextTick } from 'vue'

await nextTick()
```

Correct example:

```
<script setup>
import { ref, nextTick } from 'vue'

const message = ref('Hello')

async function updateMessage() {
  message.value = 'Welcome to Vue'

  await nextTick()

  console.log(document.querySelector('#message').textContent)
}
</script>

<template>
  <p id="message">{{ message }}</p>

  <button @click="updateMessage">
    Update Message
  </button>
</template>
```

Now the console displays:

```
Welcome to Vue
```

### **Practical Employee Management example**

Suppose you add an employee and want to focus the employee search input after the employee list updates.

```
<script setup>
import { ref, nextTick } from 'vue'

const employees = ref([])
const searchInput = ref(null)

async function addEmployee() {
  employees.value.push({
    id: 1,
    name: 'Rahul'
  })

  await nextTick()

  searchInput.value.focus()
}
</script>

<template>
  <h2>Employees</h2>

  <input ref="searchInput" placeholder="Search employees">

  <ul>
    <li
      v-for="employee in employees"
      :key="employee.id"
    >
      {{ employee.name }}
    </li>
  </ul>

  <button @click="addEmployee">
    Add Employee
  </button>
</template>
```

The important sequence is:

1. Add the employee.
2. Vue schedules the DOM update.
3. `await nextTick()` waits for that update.
4. The code accesses the input element.

Note: This example focuses an input that already exists in the DOM. If you need to focus a newly rendered element, use a template ref on that element and wait for `nextTick()`.

## **Lifecycle hooks with asynchronous operations**

You already learned to call APIs inside `onMounted()`.

Consider:

```
onMounted(async () => {
  const response = await axios.get('/api/employees')

  employees.value = response.data
})
```

This is valid.

However, there are some important points:

- `onMounted()` itself does not wait for the API request before considering the component mounted.
- The component remains mounted while the request runs.
- You need loading and error handling.
- You should consider what happens if the component unmounts before the request finishes.

A better implementation:

```
<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'

const employees = ref([])
const loading = ref(false)
const error = ref('')

async function fetchEmployees() {
  loading.value = true
  error.value = ''

  try {
    const response = await axios.get('/api/employees')

    employees.value = response.data
  } catch (err) {
    error.value = 'Unable to load employees'
    console.error(err)
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  fetchEmployees()
})
</script>

<template>
  <h2>Employee List</h2>

  <p v-if="loading">Loading...</p>
  <p v-else-if="error">{{ error }}</p>

  <ul v-else>
    <li v-for="employee in employees" :key="employee.id">
      {{ employee.name }}
    </li>
  </ul>
</template>
```

This is the basic workplace pattern. The `/api/employees` endpoint represents your real backend API.

## **API request cancellation using&#x20;**`AbortController`

Consider this situation:

- HR opens the Employee List page.
- Vue starts an API request.
- HR navigates to another page.
- The Employee List component unmounts.
- The API request is still running.

You might want to cancel the request because the component no longer needs its result.

JavaScript provides `AbortController`.

### **Basic syntax**

```
const controller = new AbortController()

fetch('/api/employees', {
  signal: controller.signal
})

// Cancel the request
controller.abort()
```

### **Practical Vue example**

```
<script setup>
import {
  ref,
  onMounted,
  onUnmounted
} from 'vue'

const employees = ref([])
const loading = ref(false)
const error = ref('')

const controller = new AbortController()

async function fetchEmployees() {
  loading.value = true
  error.value = ''

  try {
    const response = await fetch('/api/employees', {
      signal: controller.signal
    })

    if (!response.ok) {
      throw new Error('Failed to fetch employees')
    }

    employees.value = await response.json()
  } catch (err) {
    if (err.name === 'AbortError') {
      console.log('API request cancelled')
    } else {
      error.value = 'Unable to load employees'
    }
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  fetchEmployees()
})

onUnmounted(() => {
  controller.abort()
})
</script>

<template>
  <h2>Employee List</h2>

  <p v-if="loading">Loading employees...</p>
  <p v-else-if="error">{{ error }}</p>

  <ul v-else>
    <li v-for="employee in employees" :key="employee.id">
      {{ employee.name }}
    </li>
  </ul>
</template>
```

### **How does it work?**

**Component mounts**

Vue starts the API request.

**API request is running**

The component waits for the response.

**Component unmounts**

`onUnmounted()` executes.

**Request cancelled**

`controller.abort()` cancels the pending request.

Important:

- `AbortController` works with Fetch API.
- Axios also supports `AbortController` through its `signal` option.
- Cancellation does not guarantee the server stops processing a request that it has already received.
- Handle `AbortError` separately from genuine API failures.

## **Memory leak prevention**

A memory leak happens when your application keeps resources or references that it no longer needs.

Common causes include:

- Timers that keep running.
- Event listeners that are never removed.
- WebSocket connections that remain open.
- Subscriptions that are never stopped.

### **Example: Event listener without cleanup**

```
import { onMounted } from 'vue'

onMounted(() => {
  window.addEventListener('resize', handleResize)
})

function handleResize() {
  console.log('Window resized')
}
```

Problem:

If you remove the component without removing the listener, the listener remains registered.

### **Correct solution**

```
<script setup>
import { onMounted, onUnmounted } from 'vue'

function handleResize() {
  console.log('Window resized')
}

onMounted(() => {
  window.addEventListener('resize', handleResize)
})

onUnmounted(() => {
  window.removeEventListener('resize', handleResize)
})
</script>

<template>
  <h2>Employee Dashboard</h2>
</template>
```

Now Vue removes the event listener when the component unmounts.

### **Example: Timer cleanup**

```
import { onMounted, onUnmounted } from 'vue'

let timer

onMounted(() => {
  timer = setInterval(() => {
    console.log('Checking employee updates')
  }, 5000)
})

onUnmounted(() => {
  clearInterval(timer)
})
```

The timer stops when the component is removed.

### **Important additional concept:&#x20;**`onScopeDispose()`

Vue also provides `onScopeDispose()`.

It runs when the current effect scope is stopped. This is useful inside reusable composables.

Example:

`src/composables/useWindowResize.js`

```
import { ref, onMounted, onUnmounted } from 'vue'

export function useWindowResize() {
  const windowWidth = ref(window.innerWidth)

  function updateWidth() {
    windowWidth.value = window.innerWidth
  }

  onMounted(() => {
    window.addEventListener('resize', updateWidth)
  })

  onUnmounted(() => {
    window.removeEventListener('resize', updateWidth)
  })

  return {
    windowWidth
  }
}
```

This composable handles its own event listener setup and cleanup.

When called from a component's setup, its lifecycle hooks are registered with that component.

## `nextTick()`**&#x20;vs&#x20;**`onUpdated()`

These two concepts are easy to confuse.

| `nextTick()`                                             | `onUpdated()`                            |
| -------------------------------------------------------- | ---------------------------------------- |
| Waits for the next pending DOM update                    | Runs after a component DOM update        |
| Called manually                                          | Registered as a lifecycle hook           |
| Useful for accessing updated DOM after a specific action | Useful for reacting to component updates |
| Returns a Promise                                        | Does not return a Promise                |

Example:

```
async function updateSalary() {
  employee.value.salary = 60000

  await nextTick()

  console.log('DOM update completed')
}
```

Use `nextTick()` when you need to perform a specific operation after Vue updates the DOM.

## **Interview questions**

**What is&#x20;**`nextTick()`**?**

It waits until Vue finishes its pending DOM updates. It is useful when you need to access updated DOM elements.

**Does&#x20;**`onMounted()`**&#x20;wait for an asynchronous API request?**

No. The component mounts independently of the API request. The request continues asynchronously.

**Why do we use&#x20;**`AbortController`**?**

To cancel pending Fetch API requests when their results are no longer needed.

**How do you prevent memory leaks in Vue?**

Clean up timers, event listeners, subscriptions, and other resources using appropriate cleanup hooks.

**What is the difference between&#x20;**`onUnmounted()`**&#x20;and&#x20;**`onScopeDispose()`**?**

`onUnmounted()` runs after a component is removed. `onScopeDispose()` runs when its effect scope is stopped and is useful in reusable composables and effect scopes.

## **Practice tasks**

Use your Employee Management System.

- Create an employee search input. Use `nextTick()` to focus it after clicking a button.
- Fetch employees when the component mounts. Display loading and error states.
- Add API request cancellation using `AbortController`.
- Register a window resize listener and remove it when the component unmounts.
- Create a timer that checks for employee updates every five seconds. Clear it when the component unmounts.
- Create a reusable `useWindowResize.js` composable.

# **Advanced Lifecycle Practice Answers**

Here are the complete solutions for all six tasks.

## **Focus the employee search input using&#x20;**`nextTick()`

File: `src/components/EmployeeSearch.vue`

```
<script setup>
import { ref, nextTick } from 'vue'

const searchInput = ref(null)

async function focusSearch() {
  await nextTick()

  searchInput.value.focus()
}
</script>

<template>
  <h2>Employee Search</h2>

  <input
    ref="searchInput"
    placeholder="Search employees"
  >

  <button @click="focusSearch">
    Focus Search
  </button>
</template>
```

Explanation:

- `ref(null)` creates a template ref.
- `ref="searchInput"` connects the input element to that ref.
- `nextTick()` waits for pending Vue DOM updates.
- `.focus()` places the cursor inside the input.

In this example, the input already exists in the DOM, so `nextTick()` is not strictly necessary. It becomes useful when the element is created conditionally or after a reactive update.

## **Fetch employees with loading and error states**

File: `src/views/EmployeeList.vue`

```
<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'

const employees = ref([])
const loading = ref(false)
const error = ref('')

async function fetchEmployees() {
  loading.value = true
  error.value = ''

  try {
    const response = await axios.get(
      'https://jsonplaceholder.typicode.com/users'
    )

    employees.value = response.data
  } catch (err) {
    error.value = 'Unable to fetch employees'
    console.error(err)
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  fetchEmployees()
})
</script>

<template>
  <h2>Employee List</h2>

  <p v-if="loading">Loading employees...</p>

  <p v-else-if="error">{{ error }}</p>

  <ul v-else>
    <li
      v-for="employee in employees"
      :key="employee.id"
    >
      {{ employee.name }} - {{ employee.email }}
    </li>
  </ul>
</template>
```

Explanation:

- `onMounted()` starts the API request.
- `loading` controls the loading message.
- `error` stores an error message if the request fails.
- `finally` executes whether the request succeeds or fails.

Note: JSONPlaceholder returns sample users. It does not store your actual employee records.

## **Cancel API requests using&#x20;**`AbortController`

```
<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const employees = ref([])
const loading = ref(false)
const error = ref('')

const controller = new AbortController()

async function fetchEmployees() {
  loading.value = true
  error.value = ''

  try {
    const response = await fetch(
      'https://jsonplaceholder.typicode.com/users',
      {
        signal: controller.signal
      }
    )

    if (!response.ok) {
      throw new Error('Request failed')
    }

    employees.value = await response.json()
  } catch (err) {
    if (err.name === 'AbortError') {
      console.log('Request cancelled')
    } else {
      error.value = 'Unable to fetch employees'
      console.error(err)
    }
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  fetchEmployees()
})

onUnmounted(() => {
  controller.abort()
})
</script>

<template>
  <h2>Employee List</h2>

  <p v-if="loading">Loading...</p>
  <p v-else-if="error">{{ error }}</p>

  <ul v-else>
    <li
      v-for="employee in employees"
      :key="employee.id"
    >
      {{ employee.name }}
    </li>
  </ul>
</template>
```

Important:

- `AbortController` creates a cancellation controller.
- `controller.signal` connects the request to that controller.
- `controller.abort()` cancels the pending request.
- The `AbortError` check prevents cancellation from being treated as an API failure.

For a component that fetches only once, this pattern is sufficient. If you reuse the function for multiple requests, create a separate controller for each request.

## **Register and remove a window resize listener**

File: `src/components/EmployeeDashboard.vue`

```
<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const windowWidth = ref(window.innerWidth)

function handleResize() {
  windowWidth.value = window.innerWidth
}

onMounted(() => {
  window.addEventListener('resize', handleResize)
})

onUnmounted(() => {
  window.removeEventListener('resize', handleResize)
})
</script>

<template>
  <h2>Employee Dashboard</h2>

  <p>Window Width: {{ windowWidth }}px</p>
</template>
```

Explanation:

- `window.innerWidth` gets the browser window width.
- `addEventListener()` registers the resize event.
- `handleResize()` updates the reactive value.
- `removeEventListener()` removes the listener when the component unmounts.

## **Create a five-second employee update timer**

File: `src/components/EmployeeUpdateTimer.vue`

```
<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const seconds = ref(0)

let timer = null

onMounted(() => {
  timer = setInterval(() => {
    seconds.value += 5

    console.log('Checking employee updates')
  }, 5000)
})

onUnmounted(() => {
  clearInterval(timer)

  console.log('Employee update timer stopped')
})
</script>

<template>
  <h2>Employee Update Monitor</h2>

  <p>Elapsed time: {{ seconds }} seconds</p>
</template>
```

Explanation:

- `setInterval()` executes every five seconds.
- `seconds.value += 5` updates the displayed counter.
- `clearInterval()` stops the timer.
- `onUnmounted()` handles cleanup.

This example simulates checking for updates. It does not make an actual API request.

## **Create a reusable&#x20;**`useWindowResize.js`**&#x20;composable**

File: `src/composables/useWindowResize.js`

```
import { ref, onMounted, onUnmounted } from 'vue'

export function useWindowResize() {
  const windowWidth = ref(window.innerWidth)

  function updateWidth() {
    windowWidth.value = window.innerWidth
  }

  onMounted(() => {
    window.addEventListener('resize', updateWidth)
  })

  onUnmounted(() => {
    window.removeEventListener('resize', updateWidth)
  })

  return {
    windowWidth
  }
}
```

Use the composable inside a component.

File: `src/components/EmployeeDashboard.vue`

```
<script setup>
import { useWindowResize } from '../composables/useWindowResize'

const { windowWidth } = useWindowResize()
</script>

<template>
  <h2>Employee Dashboard</h2>

  <p>Window Width: {{ windowWidth }}px</p>
</template>
```

Why is this useful?

Suppose three components need to display the browser width.

Without a composable, you would repeat the same event listener code in all three components.

With a composable:

- Write the logic once.
- Import it wherever required.
- Each component gets its own reactive width value.
- Each component manages its own listener cleanup.

## **Revision**

All six exercises completed

| Concept                 | Main purpose                    |
| ----------------------- | ------------------------------- |
| `nextTick()`            | Wait for Vue DOM updates        |
| `onMounted()`           | Run code after mounting         |
| `onUpdated()`           | Run code after DOM updates      |
| `onUnmounted()`         | Clean up after removal          |
| `AbortController`       | Cancel pending Fetch requests   |
| `clearInterval()`       | Stop timers                     |
| `removeEventListener()` | Remove event listeners          |
| `onScopeDispose()`      | Clean up effect-scope resources |

### **What you should be able to do now**

- Fetch API data when a component mounts.
- Focus an input after a DOM update.
- Cancel unnecessary API requests.
- Register and remove browser event listeners.
- Start and stop timers.
- Build composables with lifecycle hooks.

# **Vue Router Advanced Concepts**

You already learned the basics of Vue Router. Today, we'll build on your Employee Management System.

You'll learn how real applications organize routes, protect pages, load components efficiently, and handle invalid URLs.

## **Nested routes**

### **What are nested routes?**

Nested routes allow you to display one page inside another page.

For example, your Employee Management System has an employee section with multiple pages:

- Employee list
- Employee details
- Employee edit

Instead of repeating the employee layout on every page, you create a parent route and display its child pages inside it.

### **Project structure**

```
src/
 ├── components/
 │    └── EmployeeSidebar.vue
 ├── layouts/
 │    └── EmployeeLayout.vue
 ├── views/
 │    ├── EmployeeList.vue
 │    ├── EmployeeDetails.vue
 │    └── EmployeeEdit.vue
 ├── router/
 │    └── index.js
 └── App.vue
```

### **Create the parent layout**

File: `src/layouts/EmployeeLayout.vue`

```
<script setup>
import EmployeeSidebar from '../components/EmployeeSidebar.vue'
</script>

<template>
  <div>
    <h1>Employee Management</h1>

    <EmployeeSidebar />

    <hr>

    <RouterView />
  </div>
</template>
```

`RouterView` is important. It tells Vue Router where to display the matching child component.

### **Create the sidebar**

File: `src/components/EmployeeSidebar.vue`

```
<template>
  <nav>
    <RouterLink to="/employees">
      Employee List
    </RouterLink>

    |

    <RouterLink to="/employees/details">
      Employee Details
    </RouterLink>

    |

    <RouterLink to="/employees/edit">
      Edit Employee
    </RouterLink>
  </nav>
</template>
```

### **Configure nested routes**

File: `src/router/index.js`

```
import { createRouter, createWebHistory } from 'vue-router'

import EmployeeLayout from '../layouts/EmployeeLayout.vue'
import EmployeeList from '../views/EmployeeList.vue'
import EmployeeDetails from '../views/EmployeeDetails.vue'
import EmployeeEdit from '../views/EmployeeEdit.vue'

const routes = [
  {
    path: '/employees',
    component: EmployeeLayout,

    children: [
      {
        path: '',
        component: EmployeeList
      },
      {
        path: 'details',
        component: EmployeeDetails
      },
      {
        path: 'edit',
        component: EmployeeEdit
      }
    ]
  }
]

const router = createRouter({
  history: createWebHistory(),
  routes
})

export default router
```

Notice the child paths:

- `''` means `/employees`.
- `'details'` means `/employees/details`.
- `'edit'` means `/employees/edit`.

The child components appear inside the parent's `RouterView`.

## **Route parameters**

### **What are route parameters?**

Route parameters let you pass dynamic values through a URL.

Suppose you want to display different employee details.

```
/employees/101
/employees/102
/employees/103
```

Instead of creating a separate route for every employee, define one dynamic route.

```
{
  path: '/employees/:id',
  component: EmployeeDetails
}
```

Here, `:id` is a dynamic route parameter.

### **Read the employee ID**

File: `src/views/EmployeeDetails.vue`

```
<script setup>
import { useRoute } from 'vue-router'

const route = useRoute()

const employeeId = route.params.id
</script>

<template>
  <h2>Employee Details</h2>

  <p>Employee ID: {{ employeeId }}</p>
</template>
```

If you visit `/employees/101`, the page displays:

```
Employee ID: 101
```

Important distinction:

- `useRoute()` gives you information about the current route.
- `useRouter()` gives you methods to navigate between routes.

### **Route parameters vs query parameters**

Route parameters identify a resource.

```
/employees/101
```

Query parameters usually control filtering, sorting, or searching.

```
/employees?department=IT
```

Read query parameters:

```
import { useRoute } from 'vue-router'

const route = useRoute()

const department = route.query.department
```

For `/employees?department=IT`, the value is `IT`.

You can also navigate using query parameters:

```
router.push({
  path: '/employees',
  query: {
    department: 'IT'
  }
})
```

## **Dynamic navigation**

You already learned `router.push()`. Now let's use it with route parameters.

```
<script setup>
import { useRouter } from 'vue-router'

const router = useRouter()

function viewEmployee(id) {
  router.push(`/employees/${id}`)
}
</script>

<template>
  <button @click="viewEmployee(101)">
    View Employee
  </button>
</template>
```

You can also navigate using a named route:

```
router.push({
  name: 'employee-details',
  params: {
    id: 101
  }
})
```

For this to work, define the route name:

```
{
  path: '/employees/:id',
  name: 'employee-details',
  component: EmployeeDetails
}
```

Named routes make navigation easier to maintain.

## **Lazy loading routes**

### **What is lazy loading?**

Imagine your application has 20 pages.

Without lazy loading, the browser might download JavaScript for all those pages upfront.

With lazy loading, Vue Router loads a page's component when the user visits that route.

This reduces the initial JavaScript download for larger applications.

### **Normal import**

```
import EmployeeDetails from '../views/EmployeeDetails.vue'
```

### **Lazy-loaded import**

```
const EmployeeDetails = () =>
  import('../views/EmployeeDetails.vue')
```

Use it in the route:

```
const routes = [
  {
    path: '/employees/:id',
    component: () =>
      import('../views/EmployeeDetails.vue')
  }
]
```

Vite creates a separate JavaScript chunk for this component.

This is called route-level code splitting.

## **Handling unknown routes with a 404 page**

What happens when someone visits:

```
/unknown-page
```

Your application should display a proper 404 page instead of an empty screen.

Create:

File: `src/views/NotFound.vue`

```
<template>
  <div>
    <h1>404</h1>

    <h2>Page Not Found</h2>

    <p>The requested page does not exist.</p>

    <RouterLink to="/">
      Go Home
    </RouterLink>
  </div>
</template>
```

Add a catch-all route:

```
{
  path: '/:pathMatch(.*)*',
  name: 'not-found',
  component: () => import('../views/NotFound.vue')
}
```

Place this route after your normal routes.

It catches URLs that do not match any other route.

## **Navigation guards and authentication**

You already learned global `beforeEach()`.

Let's apply it to a realistic employee application.

Suppose:

- Dashboard requires login.
- Employee list requires login.
- Login page must remain accessible.
- Unauthenticated users must go to the login page.

### **Configure route metadata**

```
const routes = [
  {
    path: '/login',
    component: () => import('../views/Login.vue')
  },
  {
    path: '/dashboard',
    component: () => import('../views/Dashboard.vue'),
    meta: {
      requiresAuth: true
    }
  },
  {
    path: '/employees',
    component: () => import('../views/EmployeeList.vue'),
    meta: {
      requiresAuth: true
    }
  }
]
```

### **Add a global navigation guard**

```
router.beforeEach((to, from) => {
  const isLoggedIn = localStorage.getItem('token')

  if (to.meta.requiresAuth && !isLoggedIn) {
    return '/login'
  }

  if (to.path === '/login' && isLoggedIn) {
    return '/dashboard'
  }
})
```

Explanation:

- `to` represents the destination route.
- `from` represents the current route.
- `to.meta.requiresAuth` checks whether the destination requires login.
- `localStorage.getItem('token')` checks whether a token exists.
- Returning `'/login'` redirects the user.

Important: This is a learning example. Checking whether a token exists does not prove the token is valid. Real applications need proper authentication and backend authorization. Never rely on frontend route guards alone to protect sensitive data.

## **Practice tasks**

Complete these using your Employee Management System.

### **Nested routes**

- Create an `EmployeeLayout.vue`.
- Display an employee sidebar.
- Add nested routes for employee list, details, and edit.
- Display child pages inside `RouterView`.

### **Route parameters**

- Create `/employees/:id`.
- Read the employee ID using `useRoute()`.
- Display the selected employee ID.

### **Query parameters**

- Create `/employees?department=IT`.
- Read the department using `route.query`.
- Display the selected department.

### **Dynamic navigation**

- Display a list of employees.
- Add a View Details button for each employee.
- Navigate to the correct employee using `router.push()`.

### **Lazy loading**

- Convert your EmployeeDetails route to a lazy-loaded route.
- Explain what happens when the user opens that page.

### **404 page**

- Create `NotFound.vue`.
- Configure a catch-all route.
- Test it using `/random-page`.

### **Navigation guards**

- Protect the dashboard route.
- Redirect unauthenticated users to `/login`.
- Redirect logged-in users away from `/login`.

## **Interview questions**

Try answering these after the lesson.

- What are nested routes in Vue Router?
- What is the purpose of `RouterView` inside a parent route?
- What is the difference between route parameters and query parameters?
- What is the difference between `useRoute()` and `useRouter()`?
- What is lazy loading?
- What is route-level code splitting?
- How do you implement a 404 page in Vue Router?
- What is a navigation guard?
- What is the difference between `router.push()` and `RouterLink`?
- Why should frontend navigation guards not be the only security mechanism?

# **Complete Practice Answers**

Here are the complete solutions for all seven tasks, followed by the interview answers.

## **Nested routes**

Create this project structure:

```
src/
├── layouts/
│   └── EmployeeLayout.vue
├── components/
│   └── EmployeeSidebar.vue
├── views/
│   ├── EmployeeList.vue
│   ├── EmployeeDetails.vue
│   └── EmployeeEdit.vue
└── router/
    └── index.js
```

File: `src/layouts/EmployeeLayout.vue`

```
<script setup>
import EmployeeSidebar from '../components/EmployeeSidebar.vue'
</script>

<template>
  <div>
    <h1>Employee Management</h1>

    <EmployeeSidebar />

    <hr>

    <RouterView />
  </div>
</template>
```

File: `src/components/EmployeeSidebar.vue`

```
<template>
  <nav>
    <RouterLink to="/employees">
      Employee List
    </RouterLink>

    |

    <RouterLink to="/employees/details">
      Employee Details
    </RouterLink>

    |

    <RouterLink to="/employees/edit">
      Edit Employee
    </RouterLink>
  </nav>
</template>
```

File: `src/views/EmployeeList.vue`

```
<template>
  <h2>Employee List</h2>
  <p>All employees are displayed here.</p>
</template>
```

File: `src/views/EmployeeDetails.vue`

```
<template>
  <h2>Employee Details</h2>
  <p>Employee information appears here.</p>
</template>
```

File: `src/views/EmployeeEdit.vue`

```
<template>
  <h2>Edit Employee</h2>
  <p>Edit employee information here.</p>
</template>
```

File: `src/router/index.js`

```
import { createRouter, createWebHistory } from 'vue-router'

import EmployeeLayout from '../layouts/EmployeeLayout.vue'

const routes = [
  {
    path: '/employees',
    component: EmployeeLayout,

    children: [
      {
        path: '',
        component: () => import('../views/EmployeeList.vue')
      },
      {
        path: 'details',
        component: () => import('../views/EmployeeDetails.vue')
      },
      {
        path: 'edit',
        component: () => import('../views/EmployeeEdit.vue')
      }
    ]
  }
]

const router = createRouter({
  history: createWebHistory(),
  routes
})

export default router
```

Expected URLs:

| URL                  | Displayed component |
| -------------------- | ------------------- |
| `/employees`         | EmployeeList        |
| `/employees/details` | EmployeeDetails     |
| `/employees/edit`    | EmployeeEdit        |

The parent layout remains visible while the child component changes.

## **Route parameters**

File: `src/router/index.js`

Add this route:

```
{
  path: '/employees/:id',
  name: 'employee-details',
  component: () => import('../views/EmployeeDetails.vue')
}
```

File: `src/views/EmployeeDetails.vue`

```
<script setup>
import { useRoute } from 'vue-router'

const route = useRoute()

const employeeId = route.params.id
</script>

<template>
  <h2>Employee Details</h2>

  <p>Employee ID: {{ employeeId }}</p>
</template>
```

Test:

```
http://localhost:5173/employees/101
```

Output:

```
Employee Details

Employee ID: 101
```

One important improvement: if the same component instance stays mounted while the route parameter changes, use a computed value.

```
import { computed } from 'vue'
import { useRoute } from 'vue-router'

const route = useRoute()

const employeeId = computed(() => route.params.id)
```

This keeps the ID reactive.

## **Query parameters**

File: `src/views/EmployeeList.vue`

```
<script setup>
import { useRoute } from 'vue-router'

const route = useRoute()
</script>

<template>
  <h2>Employee List</h2>

  <p>Selected Department: {{ route.query.department }}</p>
</template>
```

Test:

```
http://localhost:5173/employees?department=IT
```

Output:

```
Employee List

Selected Department: IT
```

To navigate with a query parameter:

```
<script setup>
import { useRouter } from 'vue-router'

const router = useRouter()

function filterByDepartment() {
  router.push({
    path: '/employees',
    query: {
      department: 'IT'
    }
  })
}
</script>

<template>
  <button @click="filterByDepartment">
    Show IT Employees
  </button>
</template>
```

## **Dynamic navigation to employee details**

File: `src/views/EmployeeList.vue`

```
<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()

const employees = ref([
  {
    id: 101,
    name: 'Rahul',
    department: 'IT'
  },
  {
    id: 102,
    name: 'Priya',
    department: 'HR'
  },
  {
    id: 103,
    name: 'Arun',
    department: 'Finance'
  }
])

function viewEmployee(id) {
  router.push({
    name: 'employee-details',
    params: {
      id: id
    }
  })
}
</script>

<template>
  <h2>Employee List</h2>

  <div
    v-for="employee in employees"
    :key="employee.id"
  >
    <p>
      {{ employee.name }} - {{ employee.department }}
    </p>

    <button @click="viewEmployee(employee.id)">
      View Details
    </button>
  </div>
</template>
```

When you click Rahul's button, Vue Router navigates to:

```
/employees/101
```

The employee ID comes from the clicked employee, not a hardcoded value.

## **Lazy loading**

Normal import:

```
import EmployeeDetails from '../views/EmployeeDetails.vue'
```

Lazy-loaded route:

```
{
  path: '/employees/:id',
  name: 'employee-details',
  component: () => import('../views/EmployeeDetails.vue')
}
```

Explanation:

- The component is loaded when the route is visited.
- Vite creates a separate JavaScript chunk for it.
- The browser does not need to download this route's component code as part of the initial application bundle.
- This helps reduce initial loading work in larger applications.

You do not need to install another package. Vite and Vue Router support this pattern.

## **404 page**

File: `src/views/NotFound.vue`

```
<template>
  <div>
    <h1>404</h1>

    <h2>Page Not Found</h2>

    <p>The requested page does not exist.</p>

    <RouterLink to="/">
      Go Home
    </RouterLink>
  </div>
</template>
```

Add this as the last route in `src/router/index.js`:

```
{
  path: '/:pathMatch(.*)*',
  name: 'not-found',
  component: () => import('../views/NotFound.vue')
}
```

Test:

```
http://localhost:5173/random-page
```

Expected result:

```
404

Page Not Found

The requested page does not exist.
```

The catch-all route handles URLs that do not match your other routes.

## **Navigation guards**

File: `src/router/index.js`

Here is a complete example with login, dashboard, employee list, and authentication checks.

```
import { createRouter, createWebHistory } from 'vue-router'

const routes = [
  {
    path: '/login',
    name: 'login',
    component: () => import('../views/Login.vue')
  },
  {
    path: '/dashboard',
    name: 'dashboard',
    component: () => import('../views/Dashboard.vue'),
    meta: {
      requiresAuth: true
    }
  },
  {
    path: '/employees',
    name: 'employees',
    component: () => import('../views/EmployeeList.vue'),
    meta: {
      requiresAuth: true
    }
  },
  {
    path: '/:pathMatch(.*)*',
    name: 'not-found',
    component: () => import('../views/NotFound.vue')
  }
]

const router = createRouter({
  history: createWebHistory(),
  routes
})

router.beforeEach((to, from) => {
  const token = localStorage.getItem('token')

  const isLoggedIn = Boolean(token)

  if (to.meta.requiresAuth && !isLoggedIn) {
    return {
      name: 'login'
    }
  }

  if (to.name === 'login' && isLoggedIn) {
    return {
      name: 'dashboard'
    }
  }
})

export default router
```

Explanation:

- `beforeEach()` runs before every navigation.
- `to` is the destination route.
- `from` is the current route.
- `meta.requiresAuth` identifies protected pages.
- `localStorage` checks whether a token exists.
- Returning a route redirects the user.
- Returning nothing allows navigation to continue.

Important: This is a frontend demonstration. A stored token does not prove that a user is authenticated. Real applications must validate authentication with the backend. Backend APIs must enforce authorization independently.

## **Day 18 interview answers**

### **What are nested routes?**

Nested routes allow child pages to render inside a parent route.

Example: Employee list, details, and edit pages inside an Employee Management layout.

### **What is the purpose of&#x20;**`RouterView`**?**

`RouterView` is the location where Vue Router renders the component matching the current route.

For nested routes, the parent component contains a `RouterView` for its children.

### **What is the difference between route parameters and query parameters?**

| Route parameters          | Query parameters               |
| ------------------------- | ------------------------------ |
| Identify a resource       | Control filtering or searching |
| `/employees/101`          | `/employees?department=IT`     |
| Read using `route.params` | Read using `route.query`       |

### **What is the difference between&#x20;**`useRoute()`**&#x20;and&#x20;**`useRouter()`**?**

- `useRoute()` provides information about the current route.
- `useRouter()` provides navigation methods such as `push()`, `replace()`, and `go()`.

### **What is lazy loading?**

Lazy loading loads a component only when the application needs it.

It reduces the amount of JavaScript required during the initial page load.

### **What is route-level code splitting?**

It divides application JavaScript into separate chunks based on routes.

The browser loads the relevant chunk when the user visits that route.

### **How do you implement a 404 page?**

Create a `NotFound.vue` component and register a catch-all route:

```
{
  path: '/:pathMatch(.*)*',
  component: NotFound
}
```

Place it after your normal routes.

### **What is a navigation guard?**

A navigation guard controls whether navigation should proceed, redirect, or stop.

Common uses:

- Authentication checks.
- Permission checks.
- Preventing navigation when a form has unsaved changes.
- Redirecting users based on their role.

### **What is the difference between&#x20;**`router.push()`**&#x20;and&#x20;**`RouterLink`**?**

| `router.push()`              | `RouterLink`               |
| ---------------------------- | -------------------------- |
| Programmatic navigation      | Template-based navigation  |
| Called inside JavaScript     | Used inside templates      |
| Useful after form submission | Useful for menus and links |

Example:

```
router.push('/dashboard')
```

```
<RouterLink to="/dashboard">
  Dashboard
</RouterLink>
```

### **Why are frontend navigation guards not enough for security?**

Frontend code runs in the user's browser. Users can modify or bypass it.

The backend must independently verify:

- Authentication.
- User identity.
- Permissions.
- Access to protected data.

# **Vue Performance Optimization**

Today, we'll learn how to make your Employee Management System faster and more efficient.

In real projects, performance matters when:

- A page contains hundreds or thousands of employees.
- Components repeatedly render.
- Users navigate between pages frequently.
- API responses take time.
- Large components increase initial loading time.

Let's learn the techniques used to handle these situations.

## **Why performance optimization matters**

Consider an Employee List containing 1,000 employees.

Every time a reactive value changes, Vue checks which parts of the component need updating.

If your code causes unnecessary work, the application becomes slower.

Vue already performs many optimizations. Your job is to avoid unnecessary rendering, loading, and computation.

## **KeepAlive**

### **What is KeepAlive?**

`KeepAlive` caches component instances when you switch between components.

Without caching:

1. Open Employee List.
2. Search for an employee.
3. Navigate to Dashboard.
4. Return to Employee List.
5. The Employee List component is created again. Its local state is reset unless preserved elsewhere.

With `KeepAlive`, Vue caches the component instance.

When you return, its previous component state is preserved.

### **Example**

File: `src/App.vue`

```
<script setup>
import { ref } from 'vue'

import EmployeeList from './views/EmployeeList.vue'
import Dashboard from './views/Dashboard.vue'

const currentPage = ref('employees')
</script>

<template>
  <button @click="currentPage = 'employees'">
    Employees
  </button>

  <button @click="currentPage = 'dashboard'">
    Dashboard
  </button>

  <KeepAlive>
    <component
      :is="currentPage === 'employees'
        ? EmployeeList
        : Dashboard"
    />
  </KeepAlive>
</template>
```

Explanation:

- `currentPage` decides which component to display.
- `<component :is="...">` dynamically selects a component.
- `<KeepAlive>` caches the inactive component.
- Returning to a cached component preserves its state.

### **KeepAlive with Vue Router**

You can also cache routed components.

```
<template>
  <RouterView v-slot="{ Component }">
    <KeepAlive>
      <component :is="Component" />
    </KeepAlive>
  </RouterView>
</template>
```

This caches the route components rendered through this `RouterView`.

Do not cache every page automatically. Use caching where preserving component state improves the experience.

### **KeepAlive lifecycle hooks**

Cached components are not destroyed when they become inactive.

Vue provides two special lifecycle hooks:

- `onActivated()`: Runs when a cached component becomes active.
- `onDeactivated()`: Runs when a cached component becomes inactive.

Example:

```
<script setup>
import {
  onActivated,
  onDeactivated
} from 'vue'

onActivated(() => {
  console.log('Employee List activated')
})

onDeactivated(() => {
  console.log('Employee List deactivated')
})
</script>

<template>
  <h2>Employee List</h2>
</template>
```

These hooks are useful when you need to refresh data or pause background activity when a component becomes inactive.

## **defineAsyncComponent**

### **What is it?**

`defineAsyncComponent()` loads a component asynchronously.

This helps when a component is large or rarely needed.

Suppose your application has:

- Employee List
- Dashboard
- Reports
- Analytics

The Reports page might contain large charts and tables. You don't need to load all its code immediately.

### **Normal component import**

```
import Reports from './views/Reports.vue'
```

### **Async component import**

```
import { defineAsyncComponent } from 'vue'

const Reports = defineAsyncComponent(() =>
  import('./views/Reports.vue')
)
```

Use it in your template:

```
<script setup>
import { defineAsyncComponent } from 'vue'

const Reports = defineAsyncComponent(() =>
  import('./views/Reports.vue')
)
</script>

<template>
  <Reports />
</template>
```

Vue loads the component when it is first rendered.

### **Add loading and error components**

```
<script setup>
import { defineAsyncComponent } from 'vue'

const Reports = defineAsyncComponent({
  loader: () => import('./views/Reports.vue'),

  loadingComponent: {
    template: '<p>Loading reports...</p>'
  },

  errorComponent: {
    template: '<p>Unable to load reports.</p>'
  },

  delay: 200,

  timeout: 10000
})
</script>

<template>
  <Reports />
</template>
```

Important options:

| Option             | Purpose                         |
| ------------------ | ------------------------------- |
| `loader`           | Loads the component             |
| `loadingComponent` | Displays loading UI             |
| `errorComponent`   | Displays error UI               |
| `delay`            | Waits before showing loading UI |
| `timeout`          | Sets the loading timeout        |

Difference:

- `defineAsyncComponent()` loads components asynchronously.
- Vue Router lazy loading loads route components when their routes are visited.

Both use dynamic imports and help split JavaScript into smaller chunks.

## **v-once**

### **What is it?**

`v-once` renders an element or component once.

Vue does not update that part of the template in response to later reactive changes.

Example:

```
<script setup>
import { ref } from 'vue'

const companyName = ref('ABC Technologies')

function changeCompany() {
  companyName.value = 'XYZ Technologies'
}
</script>

<template>
  <h2 v-once>
    Company: {{ companyName }}
  </h2>

  <button @click="changeCompany">
    Change Company
  </button>
</template>
```

Initially:

```
Company: ABC Technologies
```

After clicking the button, the displayed company name remains unchanged.

Why?

Because `v-once` tells Vue to render this content only once.

Use it for content that never needs to change after its first render.

Do not use it for employee names, salaries, or other dynamic data.

## **v-memo**

### **What is it?**

`v-memo` skips updates for a portion of the template when its specified dependencies have not changed.

Suppose you display 1,000 employees.

Each employee has:

- ID
- Name
- Department
- Salary
- Active status

You want to avoid updating an employee row when its relevant values remain unchanged.

### **Example**

```
<script setup>
import { ref } from 'vue'

const employees = ref([
  {
    id: 101,
    name: 'Rahul',
    department: 'IT',
    salary: 50000
  },
  {
    id: 102,
    name: 'Priya',
    department: 'HR',
    salary: 45000
  }
])

const selectedEmployeeId = ref(101)
</script>

<template>
  <div
    v-for="employee in employees"
    :key="employee.id"
    v-memo="[
      employee.name,
      employee.department,
      employee.salary,
      selectedEmployeeId === employee.id
    ]"
  >
    <h3>{{ employee.name }}</h3>

    <p>{{ employee.department }}</p>

    <p>{{ employee.salary }}</p>

    <p v-if="selectedEmployeeId === employee.id">
      Selected Employee
    </p>
  </div>
</template>
```

Explanation:

- Vue checks the values inside the `v-memo` array.
- If none of those values change, Vue skips updating that subtree.
- If one changes, Vue updates it.

Important:

- Include every reactive value used by the memoized content.
- Missing a dependency can leave the displayed content stale.
- `v-memo` is an advanced optimization. Use it only after measuring a real performance problem.
- Vue already optimizes many updates, so you won't need `v-memo` in most components.

## **Computed caching**

You learned `computed()` earlier. Now let's understand why it improves performance.

Consider:

```
const totalSalary = computed(() => {
  console.log('Calculating total salary')

  return employees.value.reduce(
    (total, employee) => total + employee.salary,
    0
  )
})
```

Vue caches the computed result.

If an unrelated reactive value changes, Vue does not recalculate `totalSalary`.

It recalculates only when one of its reactive dependencies changes.

Compare this with a normal function:

```
function calculateTotalSalary() {
  return employees.value.reduce(
    (total, employee) => total + employee.salary,
    0
  )
}
```

A function called from the template runs whenever the component renders.

A computed property returns its cached result until its dependencies change.

Use `computed()` for derived values such as:

- Total salary.
- Employee count.
- Filtered employee list.
- Average salary.

## **Large list performance**

Rendering thousands of rows creates a lot of DOM elements.

For large employee lists, consider pagination or virtual scrolling.

### **Pagination example**

```
<script setup>
import { ref, computed } from 'vue'

const employees = ref(
  Array.from({ length: 100 }, (_, index) => ({
    id: index + 1,
    name: `Employee ${index + 1}`
  }))
)

const currentPage = ref(1)

const pageSize = 10

const totalPages = computed(() =>
  Math.ceil(employees.value.length / pageSize)
)

const paginatedEmployees = computed(() => {
  const start = (currentPage.value - 1) * pageSize

  return employees.value.slice(
    start,
    start + pageSize
  )
})
</script>

<template>
  <h2>Employee List</h2>

  <div
    v-for="employee in paginatedEmployees"
    :key="employee.id"
  >
    {{ employee.name }}
  </div>

  <button
    :disabled="currentPage === 1"
    @click="currentPage--"
  >
    Previous
  </button>

  <span>
    Page {{ currentPage }} of {{ totalPages }}
  </span>

  <button
    :disabled="currentPage === totalPages"
    @click="currentPage++"
  >
    Next
  </button>
</template>
```

This example displays 10 employees per page instead of rendering all 100 simultaneously.

For thousands of rows, virtual scrolling is another option. It renders only the visible rows and a small buffer around them.

## **Performance debugging**

Before optimizing, identify where the application is slow.

Useful tools:

- Vue Devtools: Inspect component state and component updates.
- Chrome DevTools Performance panel: Record and analyze browser activity.
- Chrome DevTools Network panel: Inspect API requests and loading time.
- Lighthouse: Audit page performance and loading behavior.

A practical debugging workflow:

1. Identify the slow page or component.
2. Reproduce the problem.
3. Inspect component updates.
4. Check expensive computations and API requests.
5. Apply a targeted optimization.
6. Measure performance again.

Never add performance optimizations without understanding the problem first.

## **Practice tasks**

Try these in your Employee Management System.

### **KeepAlive**

- Create EmployeeList and Dashboard components.
- Add a button to switch between them.
- Store a search value in EmployeeList.
- Wrap the dynamic component with `KeepAlive`.
- Verify that the search value remains when you return.

### **Async components**

- Create a Reports component.
- Load it using `defineAsyncComponent()`.
- Add a loading component.
- Add an error component.

### **v-once**

- Display a company name.
- Add a button to change it.
- Apply `v-once`.
- Observe the displayed value.

### **v-memo**

- Display multiple employees using `v-for`.
- Use `v-memo` with employee name and salary.
- Change an employee's salary.
- Observe the update.

### **Computed caching**

- Create a total salary computed property.
- Add an unrelated counter.
- Change the counter.
- Use `console.log()` inside the computed getter to observe when it recalculates.

### **Pagination**

- Generate 100 employee records.
- Display 10 employees per page.
- Add Previous and Next buttons.
- Disable Previous on the first page and Next on the last page.

### **Performance debugging**

- Open Chrome DevTools.
- Inspect the Network and Performance panels.
- Identify one way to measure page loading or rendering performance.

## **Interview questions**

- What is component caching in Vue?
- What is the purpose of `KeepAlive`?
- What are `onActivated()` and `onDeactivated()`?
- What is `defineAsyncComponent()`?
- What is the difference between async components and lazy-loaded routes?
- What does `v-once` do?
- What is `v-memo`?
- Why is `computed()` more efficient than repeatedly calling a function for derived data?
- How do you optimize a large employee list?
- How do you identify unnecessary component updates?

# **Complete Practice Answers**

Here are all seven solutions with complete code.

## **KeepAlive: Preserve Employee List state**

File: `src/views/EmployeeList.vue`

```
<script setup>
import { ref } from 'vue'

const searchQuery = ref('')

const employees = ref([
  { id: 101, name: 'Rahul' },
  { id: 102, name: 'Priya' },
  { id: 103, name: 'Arun' }
])
</script>

<template>
  <h2>Employee List</h2>

  <input
    v-model="searchQuery"
    placeholder="Search employees"
  >

  <p>Search: {{ searchQuery }}</p>

  <ul>
    <li
      v-for="employee in employees.filter(
        emp => emp.name.toLowerCase().includes(searchQuery.toLowerCase())
      )"
      :key="employee.id"
    >
      {{ employee.name }}
    </li>
  </ul>
</template>
```

File: `src/views/Dashboard.vue`

```
<template>
  <h2>Employee Dashboard</h2>
  <p>Welcome to the dashboard.</p>
</template>
```

File: `src/App.vue`

```
<script setup>
import { ref } from 'vue'

import EmployeeList from './views/EmployeeList.vue'
import Dashboard from './views/Dashboard.vue'

const currentPage = ref('employees')
</script>

<template>
  <button @click="currentPage = 'employees'">
    Employees
  </button>

  <button @click="currentPage = 'dashboard'">
    Dashboard
  </button>

  <KeepAlive>
    <component
      :is="currentPage === 'employees'
        ? EmployeeList
        : Dashboard"
    />
  </KeepAlive>
</template>
```

Expected behavior:

- Enter `Rahul` in the search input.
- Navigate to Dashboard.
- Return to Employee List.
- The search value remains `Rahul`.

Without `KeepAlive`, switching away destroys the inactive component. With `KeepAlive`, Vue caches its instance.

## **Async components with loading and error components**

Create three files.

File: `src/views/Reports.vue`

```
<template>
  <h2>Employee Reports</h2>
  <p>Monthly employee performance report.</p>
</template>
```

File: `src/components/ReportsLoading.vue`

```
<template>
  <p>Loading reports...</p>
</template>
```

File: `src/components/ReportsError.vue`

```
<template>
  <p>Unable to load reports. Please try again.</p>
</template>
```

File: `src/App.vue`

```
<script setup>
import { defineAsyncComponent } from 'vue'

import ReportsLoading from './components/ReportsLoading.vue'
import ReportsError from './components/ReportsError.vue'

const Reports = defineAsyncComponent({
  loader: () => import('./views/Reports.vue'),

  loadingComponent: ReportsLoading,

  errorComponent: ReportsError,

  delay: 200,

  timeout: 10000
})
</script>

<template>
  <h1>Employee Management</h1>

  <Reports />
</template>
```

Explanation:

- `loader` dynamically imports the Reports component.
- `loadingComponent` displays while loading.
- `errorComponent` displays if loading fails.
- `delay` controls when the loading component appears.
- `timeout` sets the loading timeout.

## **v-once: Render content only once**

File: `src/components/CompanyInfo.vue`

```
<script setup>
import { ref } from 'vue'

const companyName = ref('ABC Technologies')

function changeCompany() {
  companyName.value = 'XYZ Technologies'
}
</script>

<template>
  <h2 v-once>
    Company: {{ companyName }}
  </h2>

  <button @click="changeCompany">
    Change Company
  </button>
</template>
```

Expected behavior:

- Initially displays ABC Technologies.
- Clicking the button changes the reactive variable.
- The displayed company name remains ABC Technologies.

This happens because `v-once` prevents subsequent updates to that rendered content.

## **v-memo: Skip unnecessary updates**

File: `src/components/EmployeeList.vue`

```
<script setup>
import { ref } from 'vue'

const employees = ref([
  {
    id: 101,
    name: 'Rahul',
    salary: 50000
  },
  {
    id: 102,
    name: 'Priya',
    salary: 45000
  },
  {
    id: 103,
    name: 'Arun',
    salary: 40000
  }
])

function increaseSalary(employee) {
  employee.salary += 5000
}
</script>

<template>
  <h2>Employee List</h2>

  <div
    v-for="employee in employees"
    :key="employee.id"
    v-memo="[employee.name, employee.salary]"
  >
    <p>Name: {{ employee.name }}</p>

    <p>Salary: {{ employee.salary }}</p>

    <button @click="increaseSalary(employee)">
      Increase Salary
    </button>
  </div>
</template>
```

Explanation:

- Vue checks the memo dependencies for each employee.
- If the employee's name and salary remain unchanged, Vue skips updating that subtree.
- If the salary changes, Vue updates the relevant employee row.

Remember: `v-memo` is an advanced optimization. For most employee lists, normal Vue rendering already works efficiently.

## **Computed caching**

File: `src/components/SalaryDashboard.vue`

```
<script setup>
import { ref, computed } from 'vue'

const employees = ref([
  { id: 101, name: 'Rahul', salary: 50000 },
  { id: 102, name: 'Priya', salary: 45000 },
  { id: 103, name: 'Arun', salary: 40000 }
])

const counter = ref(0)

const totalSalary = computed(() => {
  console.log('Calculating total salary')

  return employees.value.reduce(
    (total, employee) => total + employee.salary,
    0
  )
})

function increaseCounter() {
  counter.value++
}

function increaseSalary() {
  employees.value[0].salary += 5000
}
</script>

<template>
  <h2>Salary Dashboard</h2>

  <p>Total Salary: ₹{{ totalSalary }}</p>

  <p>Counter: {{ counter }}</p>

  <button @click="increaseCounter">
    Increase Counter
  </button>

  <button @click="increaseSalary">
    Increase Rahul's Salary
  </button>
</template>
```

Test it:

| Action                                  | Computed recalculates? |
| --------------------------------------- | ---------------------- |
| Initial display                         | Yes                    |
| Increase counter                        | No                     |
| Increase Rahul's salary                 | Yes                    |
| Read total salary again without changes | No                     |

Why?

`totalSalary` depends on `employees`. It does not depend on `counter`.

Vue caches the computed result until one of its reactive dependencies changes.

## **Pagination: Display 10 employees per page**

File: `src/components/EmployeePagination.vue`

```
<script setup>
import { ref, computed } from 'vue'

const employees = ref(
  Array.from({ length: 100 }, (_, index) => ({
    id: index + 1,
    name: `Employee ${index + 1}`,
    department: index % 2 === 0 ? 'IT' : 'HR'
  }))
)

const currentPage = ref(1)

const pageSize = 10

const totalPages = computed(() => {
  return Math.ceil(employees.value.length / pageSize)
})

const paginatedEmployees = computed(() => {
  const start = (currentPage.value - 1) * pageSize

  const end = start + pageSize

  return employees.value.slice(start, end)
})

function nextPage() {
  if (currentPage.value < totalPages.value) {
    currentPage.value++
  }
}

function previousPage() {
  if (currentPage.value > 1) {
    currentPage.value--
  }
}
</script>

<template>
  <h2>Employee List</h2>

  <div
    v-for="employee in paginatedEmployees"
    :key="employee.id"
  >
    <p>
      {{ employee.id }}.
      {{ employee.name }} -
      {{ employee.department }}
    </p>
  </div>

  <button
    :disabled="currentPage === 1"
    @click="previousPage"
  >
    Previous
  </button>

  <span>
    Page {{ currentPage }} of {{ totalPages }}
  </span>

  <button
    :disabled="currentPage === totalPages"
    @click="nextPage"
  >
    Next
  </button>
</template>
```

Explanation:

- `Array.from()` generates 100 employee records.
- `pageSize` limits the displayed employees to 10.
- `totalPages` calculates the number of pages.
- `slice()` selects employees for the current page.
- `nextPage()` and `previousPage()` control navigation.
- `disabled` prevents navigation beyond the first and last pages.

Expected result:

## **Employee Pagination**

Example output

Employee 1 through Employee 10

Previous disabled

Page 1 of 10

Next enabled

## **Performance debugging using Chrome DevTools**

Follow these steps in your Vite project.

### **Network panel**

1. Open your application in Chrome.
2. Press `F12`.
3. Select Network.
4. Refresh the page.
5. Inspect API requests and JavaScript files.

Check:

- Request duration.
- Response size.
- Failed requests.
- Duplicate API calls.
- Large JavaScript files.

### **Performance panel**

1. Open Chrome DevTools.
2. Select Performance.
3. Click Record.
4. Perform an action, such as opening Employee List.
5. Stop recording.

Inspect:

- Long-running JavaScript tasks.
- Expensive rendering.
- Repeated component updates.
- Slow event handlers.

### **Lighthouse**

1. Open Chrome DevTools.
2. Select Lighthouse.
3. Run a performance audit.
4. Review the report.

Lighthouse provides performance measurements and improvement suggestions.

## **Interview answers**

| Question                                        | Answer                                                                                    |
| ----------------------------------------------- | ----------------------------------------------------------------------------------------- |
| What is component caching?                      | Preserving a component instance instead of destroying it when it becomes inactive.        |
| What is KeepAlive?                              | A Vue built-in component used to cache dynamic component instances.                       |
| What are `onActivated()` and `onDeactivated()`? | Lifecycle hooks for components entering and leaving the active state inside KeepAlive.    |
| What is `defineAsyncComponent()`?               | An API for loading components asynchronously.                                             |
| Async components vs lazy-loaded routes?         | Async components load when rendered. Lazy-loaded routes load when their route is visited. |
| What does `v-once` do?                          | Renders content once and skips future updates.                                            |
| What does `v-memo` do?                          | Skips updates to a subtree when specified dependencies have not changed.                  |
| Why use computed properties?                    | They cache derived values until their reactive dependencies change.                       |
| How do you optimize large lists?                | Use pagination, virtual scrolling, stable keys, and efficient computed filtering.         |
| How do you identify unnecessary updates?        | Use Vue Devtools and Chrome DevTools Performance recordings.                              |

## **Revision**

You should understand these differences:

| Feature                  | Purpose                                      |
| ------------------------ | -------------------------------------------- |
| `KeepAlive`              | Cache component instances                    |
| `defineAsyncComponent()` | Load components asynchronously               |
| `v-once`                 | Render once                                  |
| `v-memo`                 | Skip updates when dependencies are unchanged |
| `computed()`             | Cache derived values                         |
| Pagination               | Display a limited number of records          |
| Virtual scrolling        | Render only visible list items               |

# **Vue Testing**

Today, we'll learn how to test your Employee Management System.

In professional projects, developers don't rely only on manually checking whether the application works. They write automated tests to catch bugs and prevent existing features from breaking.

We'll use:

- Vitest for running tests.
- Vue Test Utils for testing Vue components.
- Mocking for testing API calls without depending on a real backend.

## **Why do we need testing?**

Suppose you have an employee registration form.

It should:

- Accept a valid employee name.
- Reject an empty name.
- Accept a valid email.
- Reject an invalid email.
- Add an employee after successful submission.

You manually test it today. Later, another developer changes the form logic and accidentally breaks email validation.

Automated tests help detect this problem.

## **Types of testing**

**Unit testing**

Smallest scope

Tests individual functions or small units.\
Example: Check whether a salary calculation returns the correct result.

**Component testing**

Vue component

Tests a component's rendering, inputs, events, and behavior.\
Example: Check whether EmployeeForm emits an event after submission.

**Integration testing**

Multiple units

Tests how different parts work together.\
Example: Check whether submitting EmployeeForm updates EmployeeList.

**End-to-end testing**

Full application

Tests a complete user workflow in a browser.\
Example: Login, add an employee, and verify the employee appears in the list.

## **Install Vitest and Vue Test Utils**

Open your terminal inside:

```
vue/employee-management
```

Install the packages:

```
npm install -D vitest @vue/test-utils jsdom
```

What each package does:

| Package           | Purpose                                  |
| ----------------- | ---------------------------------------- |
| `vitest`          | Runs automated tests                     |
| `@vue/test-utils` | Mounts and interacts with Vue components |
| `jsdom`           | Provides a simulated browser environment |

You already have Vue and Vite installed.

## **Configure Vitest**

Open `vite.config.js`.

Add the test configuration:

```
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [vue()],

  test: {
    environment: 'jsdom',
    globals: true
  }
})
```

If your editor reports that `test` is not a recognized property, import `defineConfig` from `vitest/config` instead:

```
import { defineConfig } from 'vitest/config'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [vue()],

  test: {
    environment: 'jsdom',
    globals: true
  }
})
```

Use the second version for this setup.

### **Add a test command**

Open `package.json`.

Your scripts should include:

```
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "test": "vitest",
    "test:run": "vitest run"
  }
}
```

- `npm run test` starts Vitest in watch mode.
- `npm run test:run` runs tests once and exits.

## **Understand the basic test structure**

Let's test a simple JavaScript function.

Create:

`src/utils/salary.js`

```
export function calculateAnnualSalary(monthlySalary) {
  return monthlySalary * 12
}
```

This function converts monthly salary into annual salary.

Now create:

`src/utils/salary.test.js`

```
import { describe, it, expect } from 'vitest'

import { calculateAnnualSalary } from './salary'

describe('calculateAnnualSalary', () => {

  it('should calculate annual salary correctly', () => {

    const result = calculateAnnualSalary(50000)

    expect(result).toBe(600000)

  })

})
```

Run:

```
npm run test:run
```

Expected result:

**Test passed**

salary.test.js

`calculateAnnualSalary` should calculate annual salary correctly

1 passed

### **Understand the testing methods**

| Method         | Meaning                                            |
| -------------- | -------------------------------------------------- |
| `describe()`   | Groups related tests                               |
| `it()`         | Defines one test case                              |
| `expect()`     | Checks the actual result                           |
| `toBe()`       | Checks strict equality                             |
| `toEqual()`    | Checks deep equality for objects and arrays        |
| `toBeTruthy()` | Checks whether a value is truthy                   |
| `toContain()`  | Checks whether an array or string contains a value |

Example:

```
expect(600000).toBe(600000)

expect({ name: 'Rahul' }).toEqual({
  name: 'Rahul'
})

expect(true).toBeTruthy()

expect(['IT', 'HR']).toContain('IT')
```

## **Component testing with Vue Test Utils**

Now let's test a real Vue component.

Create:

`src/components/EmployeeCard.vue`

```
<script setup>
defineProps({
  employee: {
    type: Object,
    required: true
  }
})

const emit = defineEmits(['delete'])
</script>

<template>
  <div>
    <h2>{{ employee.name }}</h2>

    <p>{{ employee.department }}</p>

    <button @click="emit('delete', employee.id)">
      Delete
    </button>
  </div>
</template>
```

This component:

- Receives employee information through props.
- Displays the employee name and department.
- Emits a delete event when the button is clicked.

### **Write the component test**

Create:

`src/components/EmployeeCard.test.js`

```
import { describe, it, expect } from 'vitest'
import { mount } from '@vue/test-utils'

import EmployeeCard from './EmployeeCard.vue'

describe('EmployeeCard', () => {

  const employee = {
    id: 101,
    name: 'Rahul',
    department: 'IT'
  }

  it('should display employee information', () => {

    const wrapper = mount(EmployeeCard, {
      props: {
        employee
      }
    })

    expect(wrapper.text()).toContain('Rahul')

    expect(wrapper.text()).toContain('IT')

  })

  it('should emit delete event when button is clicked', async () => {

    const wrapper = mount(EmployeeCard, {
      props: {
        employee
      }
    })

    await wrapper.find('button').trigger('click')

    expect(wrapper.emitted('delete')).toBeTruthy()

    expect(wrapper.emitted('delete')[0]).toEqual([101])

  })

})
```

### **Understand what happens**

`mount()` creates a Vue component instance for testing.

```
const wrapper = mount(EmployeeCard, {
  props: {
    employee
  }
})
```

You pass employee data through props.

Check rendered content:

```
expect(wrapper.text()).toContain('Rahul')
```

This verifies that Rahul appears in the component.

Find the button:

```
wrapper.find('button')
```

Trigger a click:

```
await wrapper.find('button').trigger('click')
```

Check the emitted event:

```
expect(wrapper.emitted('delete')[0]).toEqual([101])
```

This verifies that the component emitted the correct employee ID.

Important: Use `await` for interactions such as `trigger()` because Vue updates the component asynchronously.

## **Testing form input and validation**

Create:

`src/components/EmployeeForm.vue`

```
<script setup>
import { ref } from 'vue'

const emit = defineEmits(['add-employee'])

const name = ref('')
const email = ref('')
const error = ref('')

function submitForm() {
  if (!name.value.trim()) {
    error.value = 'Name is required'
    return
  }

  if (!email.value.includes('@')) {
    error.value = 'Enter a valid email'
    return
  }

  error.value = ''

  emit('add-employee', {
    name: name.value,
    email: email.value
  })

  name.value = ''
  email.value = ''
}
</script>

<template>
  <form @submit.prevent="submitForm">

    <input
      v-model="name"
      placeholder="Employee Name"
    >

    <input
      v-model="email"
      placeholder="Employee Email"
    >

    <p v-if="error">{{ error }}</p>

    <button type="submit">
      Add Employee
    </button>

  </form>
</template>
```

### **Write the form tests**

Create:

`src/components/EmployeeForm.test.js`

```
import { describe, it, expect } from 'vitest'
import { mount } from '@vue/test-utils'

import EmployeeForm from './EmployeeForm.vue'

describe('EmployeeForm', () => {

  it('should show error when name is empty', async () => {

    const wrapper = mount(EmployeeForm)

    await wrapper.find('form').trigger('submit')

    expect(wrapper.text()).toContain('Name is required')

  })

  it('should show error when email is invalid', async () => {

    const wrapper = mount(EmployeeForm)

    await wrapper.find('input').setValue('Rahul')

    await wrapper.findAll('input')[1].setValue('invalid-email')

    await wrapper.find('form').trigger('submit')

    expect(wrapper.text()).toContain('Enter a valid email')

  })

  it('should emit employee data when form is valid', async () => {

    const wrapper = mount(EmployeeForm)

    await wrapper.findAll('input')[0].setValue('Rahul')

    await wrapper.findAll('input')[1].setValue('rahul@gmail.com')

    await wrapper.find('form').trigger('submit')

    expect(wrapper.emitted('add-employee')).toBeTruthy()

    expect(wrapper.emitted('add-employee')[0][0]).toEqual({
      name: 'Rahul',
      email: 'rahul@gmail.com'
    })

  })

})
```

These tests check three important situations:

- Empty name.
- Invalid email.
- Valid employee registration.

In production, use a proper email validation rule. This simple example checks only for `@` to demonstrate component testing.

## **Testing API calls with mocking**

### **What is mocking?**

Mocking means replacing a real dependency with a controlled fake version during testing.

Suppose your component calls an API to fetch employees.

You don't want every test to depend on:

- Internet availability.
- Backend server availability.
- Real database data.
- API response time.

Instead, you mock the API response.

Create:

`src/services/employeeApi.js`

```
import axios from 'axios'

export function getEmployees() {
  return axios.get('/api/employees')
}
```

Create:

`src/components/EmployeeList.vue`

```
<script setup>
import { ref, onMounted } from 'vue'

import { getEmployees } from '../services/employeeApi'

const employees = ref([])
const loading = ref(false)
const error = ref('')

onMounted(async () => {
  loading.value = true

  try {
    const response = await getEmployees()

    employees.value = response.data
  } catch (err) {
    error.value = 'Unable to fetch employees'
  } finally {
    loading.value = false
  }
})
</script>

<template>
  <h2>Employees</h2>

  <p v-if="loading">Loading...</p>

  <p v-else-if="error">{{ error }}</p>

  <ul v-else>
    <li
      v-for="employee in employees"
      :key="employee.id"
    >
      {{ employee.name }}
    </li>
  </ul>
</template>
```

### **Write the API test**

Create:

`src/components/EmployeeList.test.js`

```
import { describe, it, expect, vi } from 'vitest'
import { mount, flushPromises } from '@vue/test-utils'

import EmployeeList from './EmployeeList.vue'
import { getEmployees } from '../services/employeeApi'

vi.mock('../services/employeeApi', () => ({
  getEmployees: vi.fn()
}))

describe('EmployeeList', () => {

  it('should display employees returned by API', async () => {

    getEmployees.mockResolvedValue({
      data: [
        {
          id: 101,
          name: 'Rahul'
        },
        {
          id: 102,
          name: 'Priya'
        }
      ]
    })

    const wrapper = mount(EmployeeList)

    await flushPromises()

    expect(wrapper.text()).toContain('Rahul')

    expect(wrapper.text()).toContain('Priya')

  })

  it('should display error when API request fails', async () => {

    getEmployees.mockRejectedValue(
      new Error('API failed')
    )

    const wrapper = mount(EmployeeList)

    await flushPromises()

    expect(wrapper.text()).toContain(
      'Unable to fetch employees'
    )

  })

})
```

### **Understand the mocking methods**

`vi.mock()` replaces the service module with a mocked version.

```
vi.mock('../services/employeeApi', () => ({
  getEmployees: vi.fn()
}))
```

`vi.fn()` creates a mock function.

Successful API response:

```
getEmployees.mockResolvedValue({
  data: [
    { id: 101, name: 'Rahul' }
  ]
})
```

Failed API response:

```
getEmployees.mockRejectedValue(
  new Error('API failed')
)
```

`flushPromises()` waits for pending promise callbacks to complete.

This allows the test to check the UI after the API request finishes.

## **Run all your tests**

Run:

```
npm run test:run
```

Run a specific test file:

```
npx vitest run src/components/EmployeeCard.test.js
```

Run tests in watch mode:

```
npm run test
```

Your project structure now includes:

```
src/
├── components/
│   ├── EmployeeCard.vue
│   ├── EmployeeCard.test.js
│   ├── EmployeeForm.vue
│   ├── EmployeeForm.test.js
│   ├── EmployeeList.vue
│   └── EmployeeList.test.js
├── services/
│   └── employeeApi.js
├── utils/
│   ├── salary.js
│   └── salary.test.js
└── ...
```

## **Practice tasks**

Try these exercises using the examples above.

### **Unit testing**

- Write a function to calculate employee monthly salary after a 10% deduction.
- Write tests for the correct result.
- Test the function with zero salary.

### **Component testing**

- Test whether EmployeeCard displays employee name.
- Test whether the department is displayed.
- Test whether clicking Delete emits the correct ID.

### **Form testing**

- Test empty employee name.
- Test invalid email.
- Test successful employee registration.
- Test whether the fields reset after successful submission.

### **API testing**

- Mock a successful employee API response.
- Verify that employee names appear.
- Mock an API failure.
- Verify that the error message appears.

### **Integration testing**

- Create EmployeeForm and EmployeeList.
- Add an employee through the form.
- Verify that the employee appears in the list.

### **Test debugging**

- Intentionally change an expected salary result to an incorrect value.
- Run the test.
- Read the failure message.
- Correct the expectation.

## **Interview questions**

- What is unit testing?
- What is component testing?
- What is integration testing?
- What is end-to-end testing?
- What is Vitest?
- What is Vue Test Utils?
- What is the purpose of `mount()`?
- What is the difference between `toBe()` and `toEqual()`?
- How do you test emitted events?
- What is mocking?
- Why do we mock API calls?
- What is `vi.fn()`?
- What is `vi.mock()`?
- What is `flushPromises()`?
- How do you test a component's loading and error states?

# **Complete Practice Answers**

Here are all six practice solutions with complete code.

## **Unit testing: Employee salary after 10% deduction**

File: `src/utils/salary.js`

```
export function calculateNetSalary(monthlySalary) {
  return monthlySalary - (monthlySalary * 10 / 100)
}
```

File: `src/utils/salary.test.js`

```
import { describe, it, expect } from 'vitest'

import { calculateNetSalary } from './salary'

describe('calculateNetSalary', () => {

  it('should calculate salary after 10% deduction', () => {
    const result = calculateNetSalary(50000)

    expect(result).toBe(45000)
  })

  it('should return zero when salary is zero', () => {
    const result = calculateNetSalary(0)

    expect(result).toBe(0)
  })

})
```

Explanation:

- Monthly salary: ₹50,000.
- Deduction: ₹5,000.
- Net salary: ₹45,000.

The second test checks the zero-salary case.

For a production application, you should also decide how to handle negative or invalid salary inputs.

## **Component testing: EmployeeCard**

File: `src/components/EmployeeCard.test.js`

```
import { describe, it, expect } from 'vitest'
import { mount } from '@vue/test-utils'

import EmployeeCard from './EmployeeCard.vue'

describe('EmployeeCard', () => {

  const employee = {
    id: 101,
    name: 'Rahul',
    department: 'IT'
  }

  it('should display employee name', () => {

    const wrapper = mount(EmployeeCard, {
      props: {
        employee
      }
    })

    expect(wrapper.text()).toContain('Rahul')

  })

  it('should display employee department', () => {

    const wrapper = mount(EmployeeCard, {
      props: {
        employee
      }
    })

    expect(wrapper.text()).toContain('IT')

  })

  it('should emit delete event with employee ID', async () => {

    const wrapper = mount(EmployeeCard, {
      props: {
        employee
      }
    })

    await wrapper.find('button').trigger('click')

    expect(wrapper.emitted('delete')[0]).toEqual([101])

  })

})
```

These tests verify the component's displayed information and its emitted event.

## **Form testing: Validation, submission, and reset**

File: `src/components/EmployeeForm.test.js`

```
import { describe, it, expect } from 'vitest'
import { mount } from '@vue/test-utils'

import EmployeeForm from './EmployeeForm.vue'

describe('EmployeeForm', () => {

  it('should show error when name is empty', async () => {

    const wrapper = mount(EmployeeForm)

    await wrapper.find('form').trigger('submit')

    expect(wrapper.text()).toContain('Name is required')

  })

  it('should show error when email is invalid', async () => {

    const wrapper = mount(EmployeeForm)

    await wrapper.findAll('input')[0].setValue('Rahul')

    await wrapper.findAll('input')[1].setValue('invalid-email')

    await wrapper.find('form').trigger('submit')

    expect(wrapper.text()).toContain('Enter a valid email')

  })

  it('should emit employee data for valid input', async () => {

    const wrapper = mount(EmployeeForm)

    await wrapper.findAll('input')[0].setValue('Rahul')

    await wrapper.findAll('input')[1].setValue('rahul@gmail.com')

    await wrapper.find('form').trigger('submit')

    expect(wrapper.emitted('add-employee')).toBeTruthy()

    expect(wrapper.emitted('add-employee')[0][0]).toEqual({
      name: 'Rahul',
      email: 'rahul@gmail.com'
    })

  })

  it('should reset fields after successful submission', async () => {

    const wrapper = mount(EmployeeForm)

    const inputs = wrapper.findAll('input')

    await inputs[0].setValue('Rahul')

    await inputs[1].setValue('rahul@gmail.com')

    await wrapper.find('form').trigger('submit')

    expect(inputs[0].element.value).toBe('')

    expect(inputs[1].element.value).toBe('')

  })

})
```

These tests assume you are using the `EmployeeForm.vue` implementation from today's lesson.

Important: The `inputs` collection remains connected to the mounted component. After submission, Vue updates the input values through `v-model`.

## **API testing: Successful response and failure**

File: `src/components/EmployeeList.test.js`

```
import { describe, it, expect, vi, beforeEach } from 'vitest'

import { mount, flushPromises } from '@vue/test-utils'

import EmployeeList from './EmployeeList.vue'

import { getEmployees } from '../services/employeeApi'

vi.mock('../services/employeeApi', () => ({
  getEmployees: vi.fn()
}))

describe('EmployeeList', () => {

  beforeEach(() => {
    vi.clearAllMocks()
  })

  it('should display employees returned by API', async () => {

    getEmployees.mockResolvedValue({
      data: [
        {
          id: 101,
          name: 'Rahul'
        },
        {
          id: 102,
          name: 'Priya'
        }
      ]
    })

    const wrapper = mount(EmployeeList)

    await flushPromises()

    expect(wrapper.text()).toContain('Rahul')

    expect(wrapper.text()).toContain('Priya')

  })

  it('should display error when API fails', async () => {

    getEmployees.mockRejectedValue(
      new Error('API failed')
    )

    const wrapper = mount(EmployeeList)

    await flushPromises()

    expect(wrapper.text()).toContain(
      'Unable to fetch employees'
    )

  })

})
```

Explanation:

- `vi.mock()` replaces the real API service.
- `mockResolvedValue()` simulates a successful response.
- `mockRejectedValue()` simulates a failed response.
- `beforeEach()` resets mock call history before each test.
- `flushPromises()` waits for the asynchronous API operation.

## **Integration testing: EmployeeForm and EmployeeList**

Here, we'll test two components working together.

File: `src/components/EmployeeManagement.vue`

```
<script setup>
import { ref } from 'vue'

import EmployeeForm from './EmployeeForm.vue'

const employees = ref([
  {
    id: 101,
    name: 'Rahul',
    email: 'rahul@gmail.com'
  }
])

function addEmployee(employee) {
  employees.value.push({
    id: Date.now(),
    ...employee
  })
}
</script>

<template>
  <h2>Employee Management</h2>

  <EmployeeForm @add-employee="addEmployee" />

  <h3>Employee List</h3>

  <ul>
    <li
      v-for="employee in employees"
      :key="employee.id"
    >
      {{ employee.name }} - {{ employee.email }}
    </li>
  </ul>
</template>
```

File: `src/components/EmployeeManagement.test.js`

```
import { describe, it, expect } from 'vitest'

import { mount } from '@vue/test-utils'

import EmployeeManagement from './EmployeeManagement.vue'

describe('EmployeeManagement', () => {

  it('should add employee through the form', async () => {

    const wrapper = mount(EmployeeManagement)

    const inputs = wrapper.findAll('input')

    await inputs[0].setValue('Priya')

    await inputs[1].setValue('priya@gmail.com')

    await wrapper.find('form').trigger('submit')

    expect(wrapper.text()).toContain('Priya')

    expect(wrapper.text()).toContain('priya@gmail.com')

  })

})
```

What does this test verify?

1. EmployeeManagement renders EmployeeForm.
2. The user enters employee details.
3. EmployeeForm emits `add-employee`.
4. EmployeeManagement receives the event.
5. The parent updates its employee array.
6. The new employee appears in the list.

This is an integration test because it checks communication between components.

## **Test debugging: Intentionally create a failure**

File: `src/utils/salary.test.js`

```
import { describe, it, expect } from 'vitest'

import { calculateNetSalary } from './salary'

describe('Salary calculation', () => {

  it('should calculate net salary', () => {

    const result = calculateNetSalary(50000)

    expect(result).toBe(40000)

  })

})
```

Run:

```
npm run test:run
```

The test fails.

Why?

The actual result is ₹45,000, but the expected result is ₹40,000.

Correct it:

```
expect(result).toBe(45000)
```

Run the test again. It should pass.

This is a simple example of how automated tests catch incorrect assumptions.

## **Interview answers**

| Question                                  | Answer                                                                                   |
| ----------------------------------------- | ---------------------------------------------------------------------------------------- |
| What is unit testing?                     | Testing an individual function or small piece of logic independently.                    |
| What is component testing?                | Testing a Vue component's rendering, props, events, and behavior.                        |
| What is integration testing?              | Testing how multiple components or modules work together.                                |
| What is end-to-end testing?               | Testing a complete user workflow through the application.                                |
| What is Vitest?                           | A JavaScript testing framework designed to work well with Vite.                          |
| What is Vue Test Utils?                   | The official utility library for testing Vue components.                                 |
| What is `mount()`?                        | Creates and mounts a component instance for testing.                                     |
| `toBe()` vs `toEqual()`?                  | `toBe()` checks strict equality. `toEqual()` checks deep equality of objects and arrays. |
| How do you test emitted events?           | Trigger the relevant action and inspect `wrapper.emitted()`.                             |
| What is mocking?                          | Replacing a real dependency with a controlled fake implementation during testing.        |
| Why mock API calls?                       | To test predictable responses without depending on a real server or network.             |
| What is `vi.fn()`?                        | Creates a mock function that tracks calls and supports controlled return values.         |
| What is `vi.mock()`?                      | Mocks a module and its exported dependencies.                                            |
| What is `flushPromises()`?                | Waits for pending promise callbacks to settle so asynchronous UI changes can be tested.  |
| How do you test loading and error states? | Mock delayed or failed API responses and assert the displayed UI.                        |

# **TypeScript with Vue 3**

We’ll start TypeScript from zero. You do not need prior TypeScript knowledge.

By the end of this day, you’ll understand the basic TypeScript syntax and write simple typed code. We’ll apply it to Vue in the next lessons.

## **What is TypeScript?**

TypeScript is JavaScript with a type system.

It helps you catch certain coding mistakes before your application runs.

Consider this JavaScript:

```
let employeeName = "Rahul";

employeeName = 100;
```

JavaScript allows this assignment. The variable changes from a string to a number.

Now consider TypeScript:

```
let employeeName: string = "Rahul";

employeeName = 100; // Type error
```

TypeScript reports an error because `employeeName` is expected to contain a string.

## **JavaScript vs TypeScript**

| JavaScript                           | TypeScript                                       |
| ------------------------------------ | ------------------------------------------------ |
| Dynamically typed                    | Statically checked types                         |
| No type annotations required         | Supports type annotations                        |
| Runs directly in the browser         | Compiles to JavaScript                           |
| Some type mistakes appear at runtime | Many type mistakes are caught during development |

Important: Browsers do not execute TypeScript directly. TypeScript is converted into JavaScript first.

## **Type annotations**

A type annotation tells TypeScript what kind of value a variable should hold.

Syntax:

```
let variableName: type = value;
```

Examples:

```
let employeeName: string = "Rahul";

let employeeAge: number = 25;

let isActive: boolean = true;
```

Here:

- `string` means text.
- `number` means numeric values.
- `boolean` means `true` or `false`.

If you assign an incompatible value, TypeScript reports an error.

```
let employeeAge: number = 25;

employeeAge = "Twenty five"; // Type error
```

## **Type inference**

You do not always need to write the type explicitly.

TypeScript often identifies the type from the initial value.

```
let department = "IT";
let salary = 45000;
let isPermanent = true;
```

TypeScript infers:

- `department` is a string.
- `salary` is a number.
- `isPermanent` is a boolean.

This is called type inference.

Once inferred, TypeScript checks later assignments against the inferred type.

```
let salary = 45000;

salary = 50000;  // Valid
salary = "50000"; // Type error
```

## **Arrays in TypeScript**

You can specify the type of values an array contains.

```
let employeeNames: string[] = ["Rahul", "Priya", "Amit"];

let employeeAges: number[] = [25, 28, 30];

let employeeStatus: boolean[] = [true, false, true];
```

The array must contain values of the declared type.

```
let employeeNames: string[] = ["Rahul", "Priya"];

employeeNames.push("Amit"); // Valid

employeeNames.push(100); // Type error
```

## **Objects in TypeScript**

You can define the expected structure of an object.

```
let employee: {
    id: number;
    name: string;
    department: string;
    salary: number;
    isActive: boolean;
} = {
    id: 101,
    name: "Rahul",
    department: "IT",
    salary: 45000,
    isActive: true
};
```

Each property has a defined type.

For example:

```
employee.salary = 50000; // Valid

employee.salary = "50000"; // Type error
```

You also need to provide all required properties when creating an object.

## **Your Employee Management System example**

Consider this employee data:

```
let employees: {
    id: number;
    name: string;
    department: string;
    salary: number;
}[] = [
    {
        id: 1,
        name: "Rahul",
        department: "IT",
        salary: 45000
    },
    {
        id: 2,
        name: "Priya",
        department: "HR",
        salary: 40000
    }
];
```

This means:

- `employees` is an array.
- Each array item must be an object.
- Each employee must have an ID, name, department, and salary.
- Each property must contain the declared type.

You can add another employee:

```
employees.push({
    id: 3,
    name: "Amit",
    department: "Finance",
    salary: 42000
});
```

TypeScript checks the new employee's structure too.

## **Try these exercises**

Create a file named `typescript-basics.ts` in your project and try these tasks.

1. Declare a variable `employeeName` with the type `string`.
2. Declare `employeeAge` with the type `number`.
3. Declare `isActive` with the type `boolean`.
4. Create a string array containing three department names.
5. Create an employee object with `id`, `name`, `department`, and `salary`.
6. Create an array containing two employee objects.
7. Try assigning a string to the employee's salary. Observe the TypeScript error.

## **Check your understanding**

**1. What does \`let salary: number = 45000\` mean?**

Salary accepts only numeric values

Salary accepts any value

Salary is converted into a string

**2. What is type inference?**

Manually declaring every variable type

TypeScript identifying a type from the assigned value

Converting TypeScript into HTML

**3. Which declaration represents an array of strings?**

string[]

number[]

boolean

# **Exercise answers**

Here are the complete solutions with explanations.

## **Create&#x20;**`typescript-basics.ts`

**Task: Declare basic variables.**

```
let employeeName: string = "Rahul";

let employeeAge: number = 25;

let isActive: boolean = true;
```

Explanation:

- `employeeName` stores text.
- `employeeAge` stores a number.
- `isActive` stores a Boolean value.

**Task: Create an array of department names.**

```
let departments: string[] = [
    "IT",
    "HR",
    "Finance"
];
```

`string[]` means an array containing strings.

**Task: Create an employee object.**

```
let employee: {
    id: number;
    name: string;
    department: string;
    salary: number;
} = {
    id: 101,
    name: "Rahul",
    department: "IT",
    salary: 45000
};
```

Explanation:

- `id` must be a number.
- `name` must be a string.
- `department` must be a string.
- `salary` must be a number.

**Task: Create an array of employee objects.**

```
let employees: {
    id: number;
    name: string;
    department: string;
    salary: number;
}[] = [
    {
        id: 101,
        name: "Rahul",
        department: "IT",
        salary: 45000
    },
    {
        id: 102,
        name: "Priya",
        department: "HR",
        salary: 40000
    }
];
```

You can add another employee:

```
employees.push({
    id: 103,
    name: "Amit",
    department: "Finance",
    salary: 42000
});
```

**Task: Assign a string to salary.**

```
employee.salary = "50000";
```

Type error

TypeScript reports an error because `salary` expects a number, not a string.

Correct version:

```
employee.salary = 50000;
```

## **Complete working example**

You can put everything together in `typescript-basics.ts`.

```
let employeeName: string = "Rahul";
let employeeAge: number = 25;
let isActive: boolean = true;

let departments: string[] = [
    "IT",
    "HR",
    "Finance"
];

let employees: {
    id: number;
    name: string;
    department: string;
    salary: number;
}[] = [
    {
        id: 101,
        name: employeeName,
        department: departments[0],
        salary: 45000
    },
    {
        id: 102,
        name: "Priya",
        department: departments[1],
        salary: 40000
    }
];

employees.push({
    id: 103,
    name: "Amit",
    department: "Finance",
    salary: 42000
});

console.log(employees);
```

## **How to check TypeScript in your project**

Since your project uses Vite, install TypeScript from the VS Code terminal:

```
npm install -D typescript
```

Then check your TypeScript file:

```
npx tsc --noEmit typescript-basics.ts
```

This checks for type errors without generating JavaScript files.

Note: TypeScript checks types during development. It does not automatically validate data received from an API at runtime.

# **TypeScript intermediate fundamentals**

Today, we'll learn how to define flexible data structures. These concepts are important when working with employee records, API responses, and Vue components.

## **Optional properties**

Sometimes an object does not contain every property.

For example, an employee might not have a phone number registered yet.

You can mark a property as optional using `?`.

```
let employee: {
    id: number;
    name: string;
    department: string;
    phone?: string;
} = {
    id: 101,
    name: "Rahul",
    department: "IT"
};
```

Here, `phone?` means the phone property is optional.

Both examples are valid:

```
let employee1 = {
    id: 101,
    name: "Rahul",
    department: "IT"
};

let employee2 = {
    id: 102,
    name: "Priya",
    department: "HR",
    phone: "9876543210"
};
```

In real projects, optional properties are useful when employee records contain incomplete information.

## **Union types**

Sometimes a variable needs to accept more than one type.

For example, an employee ID might come from an API as either a number or a string.

Use the pipe symbol `|` to define a union type.

```
let employeeId: number | string;

employeeId = 101;       // Valid
employeeId = "EMP101";  // Valid

employeeId = true;      // Type error
```

Another example:

```
let employeeStatus: string | boolean;

employeeStatus = "Active";
employeeStatus = false;
```

Union types restrict a variable to the specified types.

You can also define specific allowed string values:

```
let department: "IT" | "HR" | "Finance";

department = "IT";       // Valid
department = "HR";       // Valid
department = "Sales";    // Type error
```

This is useful when a field should accept only predefined values.

## **The&#x20;**`any`**&#x20;type**

`any` disables TypeScript's type checking for that variable.

```
let employeeData: any = "Rahul";

employeeData = 25;
employeeData = true;
employeeData = {
    name: "Rahul"
};
```

All these assignments are allowed.

You can also call methods without TypeScript checking whether they exist:

```
let value: any = "Hello";

value.toUpperCase();
value.calculateSalary();
```

The second call might fail at runtime because the method does not exist.

Avoid `any` unless you have a specific reason to use it. It removes much of TypeScript's protection.

## **The&#x20;**`unknown`**&#x20;type**

`unknown` also accepts values of different types.

However, TypeScript requires you to check the value before using it in a type-specific way.

```
let employeeData: unknown = "Rahul";
```

This is not allowed:

```
employeeData.toUpperCase();
```

TypeScript reports an error because it does not know whether the value is a string.

First, check its type:

```
if (typeof employeeData === "string") {
    console.log(employeeData.toUpperCase());
}
```

Now TypeScript knows that `employeeData` is a string inside the `if` block.

**Difference between&#x20;**`any`**&#x20;and&#x20;**`unknown`**:**

| `any`                            | `unknown`                                            |
| -------------------------------- | ---------------------------------------------------- |
| Accepts any value                | Accepts any value                                    |
| Allows operations without checks | Requires type checks before type-specific operations |
| Weak type safety                 | Better type safety                                   |

Remember: Prefer `unknown` when the incoming type is not known.

## **Type aliases**

You have already written object types directly:

```
let employee: {
    id: number;
    name: string;
    salary: number;
};
```

What if several components need the same employee structure?

Writing the same structure repeatedly creates duplication.

A type alias lets you give a name to a type.

```
type Employee = {
    id: number;
    name: string;
    department: string;
    salary: number;
};
```

Now use it:

```
let employee1: Employee = {
    id: 101,
    name: "Rahul",
    department: "IT",
    salary: 45000
};

let employee2: Employee = {
    id: 102,
    name: "Priya",
    department: "HR",
    salary: 40000
};
```

You can also create an array:

```
let employees: Employee[] = [
    employee1,
    employee2
];
```

Optional properties work with type aliases too:

```
type Employee = {
    id: number;
    name: string;
    department: string;
    salary: number;
    phone?: string;
};
```

## **Interfaces**

An interface also defines the structure of an object.

```
interface Employee {
    id: number;
    name: string;
    department: string;
    salary: number;
}
```

Use it just like a type alias:

```
let employee: Employee = {
    id: 101,
    name: "Rahul",
    department: "IT",
    salary: 45000
};
```

You can add optional properties:

```
interface Employee {
    id: number;
    name: string;
    department: string;
    salary: number;
    phone?: string;
}
```

### **Interface vs type alias**

Both define reusable types. For ordinary object structures, both work well.

| Interface                    | Type alias                                    |
| ---------------------------- | --------------------------------------------- |
| Uses `interface`             | Uses `type`                                   |
| Defines object contracts     | Defines objects, unions, primitives, and more |
| Supports declaration merging | Does not support declaration merging          |
| Can extend another interface | Can combine types using intersections         |

Example of extending an interface:

```
interface Employee {
    id: number;
    name: string;
}

interface Manager extends Employee {
    teamSize: number;
}
```

A manager now has all three properties:

```
let manager: Manager = {
    id: 101,
    name: "Rahul",
    teamSize: 8
};
```

Example using a type alias:

```
type Employee = {
    id: number;
    name: string;
};

type Manager = Employee & {
    teamSize: number;
};
```

The `&` combines the two object types.

## **Complete Employee Management example**

Create a file named `employee-types.ts`.

```
type Department = "IT" | "HR" | "Finance";

interface Employee {
    id: number | string;
    name: string;
    department: Department;
    salary: number;
    phone?: string;
    isActive: boolean;
}

let employees: Employee[] = [
    {
        id: 101,
        name: "Rahul",
        department: "IT",
        salary: 45000,
        isActive: true
    },
    {
        id: "EMP102",
        name: "Priya",
        department: "HR",
        salary: 40000,
        phone: "9876543210",
        isActive: true
    }
];

function displayEmployee(employee: Employee): void {
    console.log(employee.name);
    console.log(employee.department);
    console.log(employee.salary);
}

employees.forEach(displayEmployee);
```

A few new details in this example:

- `Department` is a type alias containing three allowed department values.
- `Employee` is an interface.
- `id` accepts a number or string.
- `phone` is optional.
- `void` means the function does not return a value.

We'll study functions and return types in more detail next.

## **Practice tasks**

Try these in `employee-types.ts`.

- Create a type alias named `EmployeeStatus` that accepts only `"Active"`, `"Inactive"`, or `"On Leave"`.
- Create an interface named `Employee` with `id`, `name`, `salary`, `department`, and optional `email`.
- Make `id` accept both numbers and strings.
- Make `department` accept only `"IT"`, `"HR"`, or `"Finance"`.
- Create an array containing three employees.
- Create a variable named `employeeInfo` with type `unknown`. Assign a string to it. Check its type before calling `toUpperCase()`.
- Create an employee object with an invalid department and observe the TypeScript error.
- Create a `Manager` interface that extends `Employee` and adds a `teamSize` property.

## **Check your understanding**

**1. Which symbol makes an object property optional?**

!

?

&



**2. Which type requires a type check before using type-specific methods?**

any

unknown

string



**3. Which syntax combines two object types?**

Employee | Manager

Employee & Manager

Employee + Manager



**4. Which type supports values limited to IT, HR, and Finance?**

string

number

"IT" | "HR" | "Finance"

# **Exercise answers**

Here are the complete solutions with explanations.

## **Create&#x20;**`employee-types.ts`

### **Define employee status**

```
type EmployeeStatus = "Active" | "Inactive" | "On Leave";

let status: EmployeeStatus = "Active";

status = "Inactive"; // Valid
status = "On Leave"; // Valid

status = "Resigned"; // Type error
```

Only the three specified values are accepted.

### **Create the Employee interface**

```
type Department = "IT" | "HR" | "Finance";

interface Employee {
    id: number | string;
    name: string;
    salary: number;
    department: Department;
    email?: string;
    status: EmployeeStatus;
}
```

Explanation:

- `id` accepts numbers or strings.
- `name` must be a string.
- `salary` must be a number.
- `department` accepts only three department names.
- `email?` is optional.
- `status` uses the `EmployeeStatus` type alias.

### **Create an array of three employees**

```
let employees: Employee[] = [
    {
        id: 101,
        name: "Rahul",
        salary: 45000,
        department: "IT",
        status: "Active"
    },
    {
        id: "EMP102",
        name: "Priya",
        salary: 40000,
        department: "HR",
        email: "priya@example.com",
        status: "Active"
    },
    {
        id: 103,
        name: "Amit",
        salary: 42000,
        department: "Finance",
        status: "On Leave"
    }
];
```

Notice that the first and third employees have numeric IDs, while the second has a string ID.

The email property is missing from two employees. This is valid because it is optional.

### **Use&#x20;**`unknown`**&#x20;and check its type**

```
let employeeInfo: unknown = "Rahul";

if (typeof employeeInfo === "string") {
    console.log(employeeInfo.toUpperCase());
}
```

Output:

```
RAHUL
```

The `typeof` check tells TypeScript that the value is a string inside the `if` block.

Without this check, TypeScript does not allow you to call `toUpperCase()` on an `unknown` value.

### **Test an invalid department**

```
let employee: Employee = {
    id: 104,
    name: "Sneha",
    salary: 50000,
    department: "Sales",
    status: "Active"
};
```

Type error

`Sales` is not included in the `Department` type.

Correct it:

```
department: "IT"
```

### **Extend Employee to create Manager**

```
interface Manager extends Employee {
    teamSize: number;
}
```

Create a manager:

```
let manager: Manager = {
    id: 201,
    name: "Kiran",
    salary: 80000,
    department: "IT",
    status: "Active",
    teamSize: 8
};
```

Because `Manager` extends `Employee`, it inherits all the Employee properties and adds `teamSize`.

## **Complete combined solution**

Here is the full file with everything together.

```
type EmployeeStatus = "Active" | "Inactive" | "On Leave";

type Department = "IT" | "HR" | "Finance";

interface Employee {
    id: number | string;
    name: string;
    salary: number;
    department: Department;
    email?: string;
    status: EmployeeStatus;
}

interface Manager extends Employee {
    teamSize: number;
}

let employees: Employee[] = [
    {
        id: 101,
        name: "Rahul",
        salary: 45000,
        department: "IT",
        status: "Active"
    },
    {
        id: "EMP102",
        name: "Priya",
        salary: 40000,
        department: "HR",
        email: "priya@example.com",
        status: "Active"
    },
    {
        id: 103,
        name: "Amit",
        salary: 42000,
        department: "Finance",
        status: "On Leave"
    }
];

let manager: Manager = {
    id: 201,
    name: "Kiran",
    salary: 80000,
    department: "IT",
    status: "Active",
    teamSize: 8
};

let employeeInfo: unknown = "Rahul";

if (typeof employeeInfo === "string") {
    console.log(employeeInfo.toUpperCase());
}

console.log(employees);
console.log(manager);
```

# **TypeScript functions**

Today, we'll learn how to write functions with TypeScript. We'll use Employee Management System examples throughout.

## **Function parameter types**

In JavaScript, you write a function like this:

```
function addNumbers(a, b) {
    return a + b;
}
```

TypeScript lets you specify the types of the parameters.

```
function addNumbers(a: number, b: number) {
    return a + b;
}
```

Here:

- `a` must be a number.
- `b` must be a number.
- TypeScript infers the return type as `number`.

Usage:

```
addNumbers(10, 20);    // Valid
addNumbers(10, "20");  // Type error
```

This prevents you from passing unexpected values.

## **Function return types**

You can explicitly declare what type a function returns.

Syntax:

```
function functionName(parameters): returnType {
    // Function body
}
```

Example:

```
function calculateSalary(basicSalary: number, bonus: number): number {
    return basicSalary + bonus;
}
```

Both parameters and the return value are numbers.

Another example:

```
function getEmployeeName(id: number): string {
    return "Rahul";
}
```

The function must return a string.

This is invalid:

```
function getEmployeeName(id: number): string {
    return 100;
}
```

TypeScript reports a return type error.

## **Functions that return nothing:&#x20;**`void`

Some functions perform an action but do not return a value.

For example:

```
function displayEmployee(name: string): void {
    console.log(name);
}
```

Here:

- The parameter must be a string.
- The function logs the name.
- It does not return a meaningful value.

Another example:

```
function deleteEmployee(id: number): void {
    console.log("Deleted employee:", id);
}
```

Use `void` when a function is not intended to return a value.

## **Optional parameters**

Sometimes a function parameter is not mandatory.

Use `?` after the parameter name.

```
function displayEmployee(name: string, department?: string): void {
    console.log("Name:", name);

    if (department) {
        console.log("Department:", department);
    }
}
```

Both calls are valid:

```
displayEmployee("Rahul");

displayEmployee("Priya", "HR");
```

The second parameter is optional.

Important: Optional parameters must come after required parameters.

This is valid:

```
function createEmployee(name: string, department?: string): void {
    console.log(name, department);
}
```

This is invalid:

```
function createEmployee(department?: string, name: string): void {
    console.log(name, department);
}
```

## **Default parameters**

You can provide a default value for a parameter.

```
function calculateBonus(salary: number, bonusPercentage: number = 10): number {
    return salary * bonusPercentage / 100;
}
```

Usage:

```
console.log(calculateBonus(50000));
console.log(calculateBonus(50000, 15));
```

Output:

```
5000
7500
```

When you omit `bonusPercentage`, TypeScript uses the default value of `10`.

A default parameter does not need `?`. It is optional when calling the function.

## **Arrow functions with TypeScript**

You already know JavaScript arrow functions.

JavaScript:

```
const multiply = (a, b) => {
    return a * b;
};
```

TypeScript:

```
const multiply = (a: number, b: number): number => {
    return a * b;
};
```

You can also write a shorter version:

```
const multiply = (a: number, b: number): number => a * b;
```

Both versions return a number.

Another Employee Management example:

```
const getEmployeeSalary = (salary: number): number => {
    return salary;
};
```

## **Function types**

You can define the expected structure of a function and assign functions to it.

```
type Calculator = (a: number, b: number) => number;
```

This means a `Calculator` function:

- Accepts two number parameters.
- Returns a number.

Use it:

```
const add: Calculator = (a, b) => {
    return a + b;
};

const subtract: Calculator = (a, b) => {
    return a - b;
};
```

Both functions follow the `Calculator` structure.

This is invalid:

```
const add: Calculator = (a, b) => {
    return "Hello";
};
```

The return value must be a number.

## **Typed callbacks**

A callback is a function passed into another function.

JavaScript example:

```
employees.forEach(function(employee) {
    console.log(employee.name);
});
```

TypeScript example:

```
interface Employee {
    id: number;
    name: string;
    salary: number;
}

const employees: Employee[] = [
    { id: 1, name: "Rahul", salary: 45000 },
    { id: 2, name: "Priya", salary: 40000 }
];

employees.forEach((employee: Employee): void => {
    console.log(employee.name);
});
```

Here:

- `employee: Employee` defines the callback parameter type.
- `: void` means the callback returns no value.

TypeScript can often infer the callback parameter type from `employees`, so you can also write:

```
employees.forEach((employee) => {
    console.log(employee.name);
});
```

This is called contextual type inference.

## **The&#x20;**`never`**&#x20;type**

`never` represents a value that never occurs.

One common example is a function that always throws an error.

```
function throwError(message: string): never {
    throw new Error(message);
}
```

Another example is an infinite loop:

```
function runForever(): never {
    while (true) {
        // Keeps running
    }
}
```

Difference:

| `void`                                      | `never`                                      |
| ------------------------------------------- | -------------------------------------------- |
| Function finishes without returning a value | Function never completes normally            |
| Common for logging or deleting actions      | Common for throwing errors or infinite loops |

## **Practical Employee Management functions**

Let's combine what you've learned.

```
interface Employee {
    id: number;
    name: string;
    department: string;
    salary: number;
}

const employees: Employee[] = [
    { id: 1, name: "Rahul", department: "IT", salary: 45000 },
    { id: 2, name: "Priya", department: "HR", salary: 40000 },
    { id: 3, name: "Amit", department: "IT", salary: 50000 }
];
```

Find an employee by ID:

```
function findEmployee(id: number): Employee | undefined {
    return employees.find((employee) => employee.id === id);
}
```

Why `Employee | undefined`?

- If an employee exists, `find()` returns an employee object.
- If no employee matches, `find()` returns `undefined`.

Calculate total salary:

```
function calculateTotalSalary(employees: Employee[]): number {
    return employees.reduce((total, employee) => {
        return total + employee.salary;
    }, 0);
}
```

Filter employees by department:

```
function filterEmployees(department: string): Employee[] {
    return employees.filter((employee) => {
        return employee.department === department;
    });
}
```

Get employee count:

```
function getEmployeeCount(): number {
    return employees.length;
}
```

These are examples of typed functions used in normal application development.

## **Practice tasks**

Create a file named `employee-functions.ts`.

Use this interface and data:

```
interface Employee {
    id: number;
    name: string;
    department: string;
    salary: number;
}

const employees: Employee[] = [
    { id: 1, name: "Rahul", department: "IT", salary: 45000 },
    { id: 2, name: "Priya", department: "HR", salary: 40000 },
    { id: 3, name: "Amit", department: "IT", salary: 50000 },
    { id: 4, name: "Sneha", department: "Finance", salary: 55000 }
];
```

Write these functions:

- `getEmployeeName`: Accept an employee ID and return the employee's name or `undefined`.
- `calculateAnnualSalary`: Accept a monthly salary and return the annual salary.
- `getEmployeesByDepartment`: Accept a department and return matching employees.
- `calculateAverageSalary`: Accept an employee array and return its average salary. Return `0` when the array is empty.
- `displayEmployee`: Accept an employee object and print the employee's details. It should return nothing.
- `calculateBonus`: Accept a salary and an optional bonus percentage. Use `10` as the default percentage.
- Create a `SalaryCalculator` function type that accepts two numbers and returns a number. Use it to create an arrow function that adds two salaries.

## **Check your understanding**

**1. What does \`: void\` mean on a function?**

It returns a string

It does not return a meaningful value

It always throws an error



**2. What is the return type of \`employees.find(...)\` when employees is an Employee array?**

Employee

Employee[]

Employee | undefined



**3. How do you define an optional function parameter?**

name: string?

name?: string

?name: string



**4. Which type represents a function that never completes normally?**

void

unknown

never

# **Exercise answers**

Here are all seven solutions with explanations.

## **Starting employee data**

Create `employee-functions.ts`.

```
interface Employee {
    id: number;
    name: string;
    department: string;
    salary: number;
}

const employees: Employee[] = [
    { id: 1, name: "Rahul", department: "IT", salary: 45000 },
    { id: 2, name: "Priya", department: "HR", salary: 40000 },
    { id: 3, name: "Amit", department: "IT", salary: 50000 },
    { id: 4, name: "Sneha", department: "Finance", salary: 55000 }
];
```

## **Find employee name by ID**

```
function getEmployeeName(id: number): string | undefined {
    const employee = employees.find((emp) => emp.id === id);

    return employee?.name;
}
```

Explanation:

- Accepts an employee ID.
- `find()` searches for the matching employee.
- `employee?.name` returns the name if an employee exists.
- Otherwise, it returns `undefined`.

Example:

```
console.log(getEmployeeName(2));   // Priya
console.log(getEmployeeName(10));  // undefined
```

The return type is `string | undefined` because the employee might not exist.

## **Calculate annual salary**

```
function calculateAnnualSalary(monthlySalary: number): number {
    return monthlySalary * 12;
}
```

Example:

```
console.log(calculateAnnualSalary(45000)); // 540000
```

The function accepts a monthly salary and returns the yearly salary.

## **Filter employees by department**

```
function getEmployeesByDepartment(department: string): Employee[] {
    return employees.filter((employee) => {
        return employee.department === department;
    });
}
```

Example:

```
console.log(getEmployeesByDepartment("IT"));
```

Output:

```
[
    { id: 1, name: "Rahul", department: "IT", salary: 45000 },
    { id: 3, name: "Amit", department: "IT", salary: 50000 }
]
```

The return type is `Employee[]` because `filter()` returns an array.

## **Calculate average salary**

```
function calculateAverageSalary(employeeList: Employee[]): number {
    if (employeeList.length === 0) {
        return 0;
    }

    const totalSalary = employeeList.reduce((total, employee) => {
        return total + employee.salary;
    }, 0);

    return totalSalary / employeeList.length;
}
```

Example:

```
console.log(calculateAverageSalary(employees)); // 47500

console.log(calculateAverageSalary([])); // 0
```

Explanation:

- `Employee[]` means the function accepts an employee array.
- `reduce()` calculates the total salary.
- We divide the total by the employee count.
- The empty-array check prevents division by zero.

## **Display employee details**

```
function displayEmployee(employee: Employee): void {
    console.log("Employee ID:", employee.id);
    console.log("Employee Name:", employee.name);
    console.log("Department:", employee.department);
    console.log("Salary:", employee.salary);
}
```

Usage:

```
displayEmployee(employees[0]);
```

The function accepts an `Employee` object and returns nothing meaningful, so its return type is `void`.

## **Calculate bonus with a default parameter**

```
function calculateBonus(
    salary: number,
    bonusPercentage: number = 10
): number {
    return salary * bonusPercentage / 100;
}
```

Usage:

```
console.log(calculateBonus(50000));     // 5000

console.log(calculateBonus(50000, 15)); // 7500
```

If you omit the bonus percentage, TypeScript uses the default value of `10`.

## **Create a function type and arrow function**

First, define the function type:

```
type SalaryCalculator = (salary1: number, salary2: number) => number;
```

Now create an arrow function using that type:

```
const addSalaries: SalaryCalculator = (salary1, salary2) => {
    return salary1 + salary2;
};
```

Usage:

```
console.log(addSalaries(45000, 50000)); // 95000
```

The function must:

- Accept two numbers.
- Return a number.

TypeScript checks these requirements automatically.

## **Complete combined solution**

```
interface Employee {
    id: number;
    name: string;
    department: string;
    salary: number;
}

const employees: Employee[] = [
    { id: 1, name: "Rahul", department: "IT", salary: 45000 },
    { id: 2, name: "Priya", department: "HR", salary: 40000 },
    { id: 3, name: "Amit", department: "IT", salary: 50000 },
    { id: 4, name: "Sneha", department: "Finance", salary: 55000 }
];

function getEmployeeName(id: number): string | undefined {
    const employee = employees.find((emp) => emp.id === id);
    return employee?.name;
}

function calculateAnnualSalary(monthlySalary: number): number {
    return monthlySalary * 12;
}

function getEmployeesByDepartment(department: string): Employee[] {
    return employees.filter((employee) => {
        return employee.department === department;
    });
}

function calculateAverageSalary(employeeList: Employee[]): number {
    if (employeeList.length === 0) {
        return 0;
    }

    const totalSalary = employeeList.reduce((total, employee) => {
        return total + employee.salary;
    }, 0);

    return totalSalary / employeeList.length;
}

function displayEmployee(employee: Employee): void {
    console.log("ID:", employee.id);
    console.log("Name:", employee.name);
    console.log("Department:", employee.department);
    console.log("Salary:", employee.salary);
}

function calculateBonus(
    salary: number,
    bonusPercentage: number = 10
): number {
    return salary * bonusPercentage / 100;
}

type SalaryCalculator = (salary1: number, salary2: number) => number;

const addSalaries: SalaryCalculator = (salary1, salary2) => {
    return salary1 + salary2;
};

console.log(getEmployeeName(2));
console.log(calculateAnnualSalary(45000));
console.log(getEmployeesByDepartment("IT"));
console.log(calculateAverageSalary(employees));
displayEmployee(employees[0]);
console.log(calculateBonus(50000));
console.log(addSalaries(45000, 50000));
```

# **TypeScript with Vue 3**

Today, we'll connect the TypeScript fundamentals you've learned to your existing Vue 3 Employee Management System.

We'll start with the project setup, then learn how to use TypeScript inside Vue components.

## **Why use TypeScript in Vue?**

Consider this Vue component:

```
<script setup>
import { ref } from "vue";

const employeeName = ref("Rahul");

employeeName.value = 100;
</script>
```

JavaScript allows the value to change from a string to a number.

Now add TypeScript:

```
<script setup lang="ts">
import { ref } from "vue";

const employeeName = ref<string>("Rahul");

employeeName.value = 100; // Type error
</script>
```

TypeScript catches the mistake during development.

The important change is:

```
<script setup lang="ts">
```

The `lang="ts"` attribute tells Vue to treat the script as TypeScript.

## **Configure TypeScript in your Vite project**

Open your existing project:

```
cd vue/employee-management
```

Install TypeScript and Vue's TypeScript tooling:

```
npm install -D typescript vue-tsc
```

Create a TypeScript configuration file named `tsconfig.json` in your project root:

```
{
  "extends": "@vue/tsconfig/tsconfig.dom.json",
  "compilerOptions": {
    "strict": true,
    "noEmit": true,
    "tsBuildInfoFile": "./node_modules/.tmp/tsconfig.app.tsbuildinfo"
  },
  "include": [
    "src/**/*.ts",
    "src/**/*.tsx",
    "src/**/*.vue"
  ]
}
```

Install the Vue TypeScript configuration package:

```
npm install -D @vue/tsconfig
```

Add a type-checking script to `package.json`:

```
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "type-check": "vue-tsc --noEmit"
  }
}
```

Keep your existing dependencies and other scripts. Add only the new script if you already have more entries.

Run:

```
npm run type-check
```

This checks your Vue components and TypeScript files for type errors.

## **JavaScript files vs TypeScript files**

| File                                | Purpose                                            |
| ----------------------------------- | -------------------------------------------------- |
| `main.js`                           | JavaScript application entry point                 |
| `main.ts`                           | TypeScript application entry point                 |
| `EmployeeForm.vue`                  | Vue component, possibly using JavaScript           |
| `EmployeeForm.vue` with `lang="ts"` | Vue component using TypeScript                     |
| `employee.ts`                       | TypeScript file containing employee types or logic |

You do not need to convert every file immediately. You can migrate components gradually.

## **Typed&#x20;**`ref()`

You already know how Vue's `ref()` works.

Let's add TypeScript.

Without an explicit type:

```
import { ref } from "vue";

const employeeName = ref("Rahul");
```

TypeScript infers the value as a string.

With an explicit type:

```
const employeeName = ref<string>("Rahul");
```

Now only strings are accepted.

```
employeeName.value = "Priya"; // Valid

employeeName.value = 100; // Type error
```

Another example:

```
const salary = ref<number>(45000);

salary.value = 50000; // Valid

salary.value = "50000"; // Type error
```

Boolean example:

```
const isActive = ref<boolean>(true);
```

### **Important: Ref with object types**

Create an interface first:

```
interface Employee {
    id: number;
    name: string;
    department: string;
    salary: number;
}
```

Now use it with `ref()`:

```
const employee = ref<Employee>({
    id: 101,
    name: "Rahul",
    department: "IT",
    salary: 45000
});
```

You can access and update properties:

```
employee.value.name = "Priya";

employee.value.salary = 50000;
```

TypeScript checks each property.

### **Typed employee arrays**

```
const employees = ref<Employee[]>([
    {
        id: 101,
        name: "Rahul",
        department: "IT",
        salary: 45000
    },
    {
        id: 102,
        name: "Priya",
        department: "HR",
        salary: 40000
    }
]);
```

This means `employees` is a ref containing an array of Employee objects.

Add an employee:

```
employees.value.push({
    id: 103,
    name: "Amit",
    department: "Finance",
    salary: 42000
});
```

Try adding a string instead of a number for `salary`. TypeScript reports an error.

## **Typed&#x20;**`reactive()`

You can also use TypeScript with `reactive()`.

```
import { reactive } from "vue";

interface Employee {
    id: number;
    name: string;
    salary: number;
}

const employee = reactive<Employee>({
    id: 101,
    name: "Rahul",
    salary: 45000
});
```

Unlike `ref()`, you access reactive object properties directly:

```
employee.name = "Priya";

employee.salary = 50000;
```

There is no `.value`.

## **Typed&#x20;**`computed()`

You already know that `computed()` creates a value derived from other reactive data.

Let's calculate the total salary.

```
import { ref, computed } from "vue";

interface Employee {
    id: number;
    name: string;
    salary: number;
}

const employees = ref<Employee[]>([
    { id: 1, name: "Rahul", salary: 45000 },
    { id: 2, name: "Priya", salary: 40000 },
    { id: 3, name: "Amit", salary: 50000 }
]);

const totalSalary = computed(() => {
    return employees.value.reduce((total, employee) => {
        return total + employee.salary;
    }, 0);
});
```

TypeScript infers that `totalSalary` is a computed number.

You can also specify the type:

```
const totalSalary = computed<number>(() => {
    return employees.value.reduce((total, employee) => {
        return total + employee.salary;
    }, 0);
});
```

Both approaches work.

In your Vue template:

```
<template>
    <h2>Total Salary: {{ totalSalary }}</h2>
</template>
```

Notice that you do not write `.value` in the template. Vue automatically unwraps the top-level ref and computed binding.

## **Complete Vue component example**

Create `EmployeeDashboard.vue`.

```
<script setup lang="ts">
import { ref, computed } from "vue";

interface Employee {
    id: number;
    name: string;
    department: string;
    salary: number;
}

const employees = ref<Employee[]>([
    {
        id: 1,
        name: "Rahul",
        department: "IT",
        salary: 45000
    },
    {
        id: 2,
        name: "Priya",
        department: "HR",
        salary: 40000
    },
    {
        id: 3,
        name: "Amit",
        department: "IT",
        salary: 50000
    }
]);

const searchQuery = ref<string>("");

const totalSalary = computed<number>(() => {
    return employees.value.reduce((total, employee) => {
        return total + employee.salary;
    }, 0);
});

const filteredEmployees = computed<Employee[]>(() => {
    return employees.value.filter((employee) => {
        return employee.name
            .toLowerCase()
            .includes(searchQuery.value.toLowerCase());
    });
});
</script>

<template>
    <div>
        <h2>Employee Dashboard</h2>

        <input
            v-model="searchQuery"
            placeholder="Search employee"
        />

        <h3>Total Salary: {{ totalSalary }}</h3>

        <div
            v-for="employee in filteredEmployees"
            :key="employee.id"
        >
            <p>{{ employee.name }}</p>
            <p>{{ employee.department }}</p>
            <p>{{ employee.salary }}</p>
        </div>
    </div>
</template>
```

What TypeScript checks here:

- Every employee must follow the `Employee` interface.
- `searchQuery` must contain a string.
- `totalSalary` must return a number.
- `filteredEmployees` must return an employee array.
- The callback receives a correctly typed employee.

## **Practice tasks**

Create `EmployeeDashboard.vue` or a separate practice component.

Use the following tasks:

- Create an `Employee` interface with `id`, `name`, `department`, and `salary`.
- Create a typed employee array using `ref<Employee[]>()`.
- Create a typed string ref named `searchQuery`.
- Create a typed number ref named `newSalary`.
- Create a computed property that returns the total employee count.
- Create a computed property that returns the average salary.
- Create a computed property that filters employees by department.
- Try assigning a string to `newSalary` and observe the TypeScript error.

## **Check your understanding**

**1. How do you enable TypeScript inside a Vue Single File Component?**

\<script lang="javascript">

\<script setup lang="ts">

\<typescript>



**2. What does ref\<Employee[]>([]) represent?**

A ref containing an array of Employee objects

A single Employee object

A string array



**3. How do you access a ref in the script?**

employee.name

employee.value

employee.data



**4. What does computed\<number>() indicate?**

The computed value must be a number

The computed value must be an array

The computed value is a string

# **Exercise answers**

Here are the complete solutions with explanations.

## **Employee interface**

Create `EmployeeDashboard.vue`.

```
<script setup lang="ts">
import { ref, computed } from "vue";

interface Employee {
    id: number;
    name: string;
    department: string;
    salary: number;
}
</script>
```

The `Employee` interface defines the structure every employee object must follow.

## **Typed employee array**

```
const employees = ref<Employee[]>([
    {
        id: 1,
        name: "Rahul",
        department: "IT",
        salary: 45000
    },
    {
        id: 2,
        name: "Priya",
        department: "HR",
        salary: 40000
    },
    {
        id: 3,
        name: "Amit",
        department: "IT",
        salary: 50000
    },
    {
        id: 4,
        name: "Sneha",
        department: "Finance",
        salary: 55000
    }
]);
```

`ref<Employee[]>` means:

- The variable is a Vue ref.
- Its value is an array.
- Every array item must follow the Employee interface.

## **Typed search and salary refs**

```
const searchQuery = ref<string>("");

const newSalary = ref<number>(0);
```

Examples:

```
searchQuery.value = "Rahul"; // Valid

newSalary.value = 50000; // Valid

newSalary.value = "50000"; // Type error
```

## **Computed employee count**

```
const totalEmployees = computed<number>(() => {
    return employees.value.length;
});
```

Output:

```
4
```

Whenever employees are added or deleted, the computed value updates automatically.

## **Computed average salary**

```
const averageSalary = computed<number>(() => {
    if (employees.value.length === 0) {
        return 0;
    }

    const total = employees.value.reduce((sum, employee) => {
        return sum + employee.salary;
    }, 0);

    return total / employees.value.length;
});
```

Output:

```
47500
```

Calculation:

(45000+40000+50000+55000)/4 = 47500

## **Filter employees by department**

```
const selectedDepartment = ref<string>("IT");

const filteredEmployees = computed<Employee[]>(() => {
    return employees.value.filter((employee) => {
        return employee.department === selectedDepartment.value;
    });
});
```

Output for IT:

```
Rahul
Amit
```

`computed<Employee[]>` means the computed property must return an array of Employee objects.

## **Test TypeScript error**

```
newSalary.value = "60000";
```

Type error

The variable expects a number.

Correct:

```
newSalary.value = 60000;
```

## **Complete EmployeeDashboard.vue**

Here is the complete working component.

```

<script setup lang="ts">
import { ref, computed } from "vue";

interface Employee {
    id: number;
    name: string;
    department: string;
    salary: number;
}

const employees = ref<Employee[]>([
    {
        id: 1,
        name: "Rahul",
        department: "IT",
        salary: 45000
    },
    {
        id: 2,
        name: "Priya",
        department: "HR",
        salary: 40000
    },
    {
        id: 3,
        name: "Amit",
        department: "IT",
        salary: 50000
    },
    {
        id: 4,
        name: "Sneha",
        department: "Finance",
        salary: 55000
    }
]);

const searchQuery = ref<string>("");
const newSalary = ref<number>(0);
const selectedDepartment = ref<string>("IT");

const totalEmployees = computed<number>(() => {
    return employees.value.length;
});

const averageSalary = computed<number>(() => {
    if (employees.value.length === 0) {
        return 0;
    }

    const total = employees.value.reduce((sum, employee) => {
        return sum + employee.salary;
    }, 0);

    return total / employees.value.length;
});

const filteredEmployees = computed<Employee[]>(() => {
    return employees.value.filter((employee) => {
        return (
            employee.department === selectedDepartment.value &&
            employee.name.toLowerCase().includes(searchQuery.value.toLowerCase())
        );
    });
});
</script>

<template>
    <div>
        <h2>Employee Dashboard</h2>

        <p>Total Employees: {{ totalEmployees }}</p>
        <p>Average Salary: {{ averageSalary }}</p>

        <input
            v-model="searchQuery"
            placeholder="Search employee"
        />

        <select v-model="selectedDepartment">
            <option value="IT">IT</option>
            <option value="HR">HR</option>
            <option value="Finance">Finance</option>
        </select>

        <div
            v-for="employee in filteredEmployees"
            :key="employee.id"
        >
            <p>Name: {{ employee.name }}</p>
            <p>Department: {{ employee.department }}</p>
            <p>Salary: {{ employee.salary }}</p>
        </div>
    </div>
</template>

```

Notice that we combined department filtering and employee search in one computed property.

This is a common pattern in Vue applications.

## **Run and check your project**

In your VS Code terminal:

```
npm run type-check
```

Then start your development server:

```
npm run dev
```

If your project uses a different entry point or existing component structure, import `EmployeeDashboard.vue` into the appropriate parent component to display it.

# **TypeScript with Vue Props and Emits**

Today, we'll learn how to use TypeScript when components communicate with each other.

This is important because real Vue applications contain multiple components that exchange data and events.

We'll continue with your Employee Management System.

## **Typed props using&#x20;**`defineProps()`

First, remember the parent-child relationship.

- Parent component sends data to a child.
- Child component receives that data through props.

Suppose `App.vue` contains employee information and passes it to `EmployeeCard.vue`.

**Parent: App.vue**

```
<script setup lang="ts">
import EmployeeCard from "./components/EmployeeCard.vue";

const employee = {
    id: 101,
    name: "Rahul",
    department: "IT",
    salary: 45000
};
</script>

<template>
    <EmployeeCard :employee="employee" />
</template>
```

The parent passes the employee object using:

```
<EmployeeCard :employee="employee" />
```

Now let's receive this data using TypeScript.

**Child: EmployeeCard.vue**

```
<script setup lang="ts">
interface Employee {
    id: number;
    name: string;
    department: string;
    salary: number;
}

const props = defineProps<{
    employee: Employee;
}>();
</script>

<template>
    <div>
        <h3>{{ props.employee.name }}</h3>
        <p>{{ props.employee.department }}</p>
        <p>{{ props.employee.salary }}</p>
    </div>
</template>
```

Understand this syntax:

```
const props = defineProps<{
    employee: Employee;
}>();
```

- `defineProps()` declares the component's props.
- `employee` is the prop name.
- `Employee` is the interface defining its structure.
- `props.employee` accesses the received object.

TypeScript checks the employee object passed by the parent.

## **Multiple typed props**

You can pass multiple props.

**Parent component:**

```
<EmployeeCard
    :employee="employee"
    :show-salary="true"
    title="Employee Details"
/>
```

**Child component:**

```
<script setup lang="ts">
interface Employee {
    id: number;
    name: string;
    department: string;
    salary: number;
}

const props = defineProps<{
    employee: Employee;
    showSalary: boolean;
    title: string;
}>();
</script>

<template>
    <div>
        <h3>{{ props.title }}</h3>
        <p>{{ props.employee.name }}</p>
        <p>{{ props.employee.department }}</p>

        <p v-if="props.showSalary">
            Salary: {{ props.employee.salary }}
        </p>
    </div>
</template>
```

Notice the naming difference:

- Parent uses `show-salary`.
- Child uses `showSalary`.

Vue automatically maps kebab-case attributes to camelCase prop names.

## **Optional props**

Sometimes the parent does not need to pass every prop.

Use `?` to mark a prop as optional.

```
const props = defineProps<{
    employee: Employee;
    showSalary?: boolean;
}>();
```

Now both are valid:

```
<EmployeeCard :employee="employee" />
```

```
<EmployeeCard
    :employee="employee"
    :show-salary="true"
/>
```

TypeScript understands that `showSalary` might be undefined.

You can handle this in the template:

```
<p v-if="props.showSalary">
    Salary: {{ props.employee.salary }}
</p>
```

## **Default prop values using&#x20;**`withDefaults()`

What if you want an optional prop to have a default value?

Use `withDefaults()`.

```
const props = withDefaults(
    defineProps<{
        employee: Employee;
        showSalary?: boolean;
        title?: string;
    }>(),
    {
        showSalary: true,
        title: "Employee Details"
    }
);
```

Now:

- If the parent does not pass `showSalary`, it defaults to `true`.
- If the parent does not pass `title`, it defaults to `"Employee Details"`.

This is a common way to define defaults with type-based props.

## **Runtime prop validation vs TypeScript props**

Vue supports two main ways to declare props.

**Type-based declaration:**

```
const props = defineProps<{
    name: string;
    age: number;
}>();
```

**Runtime declaration:**

```
const props = defineProps({
    name: {
        type: String,
        required: true
    },
    age: {
        type: Number,
        default: 25
    }
});
```

Both approaches are valid.

Use type-based declarations when you want TypeScript to check your component's prop types. Runtime declarations are useful when you need Vue runtime prop options such as custom validators.

Important: TypeScript checks are compile-time checks. They do not validate arbitrary API data at runtime.

## **Typed emits using&#x20;**`defineEmits()`

Now let's understand child-to-parent communication.

Suppose an employee card has a Delete button.

When the user clicks Delete:

1. Child component emits a delete event.
2. Parent component listens for that event.
3. Parent removes the employee from its array.

**Child: EmployeeCard.vue**

```
<script setup lang="ts">
interface Employee {
    id: number;
    name: string;
    department: string;
    salary: number;
}

const props = defineProps<{
    employee: Employee;
}>();

const emit = defineEmits<{
    delete: [employeeId: number];
}>();

function deleteEmployee() {
    emit("delete", props.employee.id);
}
</script>

<template>
    <div>
        <h3>{{ props.employee.name }}</h3>

        <button @click="deleteEmployee">
            Delete
        </button>
    </div>
</template>
```

Understand the typed emit:

```
const emit = defineEmits<{
    delete: [employeeId: number];
}>();
```

- `delete` is the event name.
- `employeeId` is the event payload.
- The payload must be a number.

This is valid:

```
emit("delete", 101);
```

This produces a TypeScript error:

```
emit("delete", "101");
```

## **Receive the emitted event in the parent**

**Parent: App.vue**

```
<script setup lang="ts">
import { ref } from "vue";
import EmployeeCard from "./components/EmployeeCard.vue";

interface Employee {
    id: number;
    name: string;
    department: string;
    salary: number;
}

const employees = ref<Employee[]>([
    {
        id: 101,
        name: "Rahul",
        department: "IT",
        salary: 45000
    },
    {
        id: 102,
        name: "Priya",
        department: "HR",
        salary: 40000
    }
]);

function deleteEmployee(employeeId: number): void {
    employees.value = employees.value.filter(
        employee => employee.id !== employeeId
    );
}
</script>

<template>
    <div>
        <h2>Employee Management</h2>

        <EmployeeCard
            v-for="employee in employees"
            :key="employee.id"
            :employee="employee"
            @delete="deleteEmployee"
        />
    </div>
</template>
```

The parent listens using:

```
@delete="deleteEmployee"
```

Vue passes the emitted employee ID to the parent handler.

The parent filters the employee array and removes the matching record.

## **Typed emits with multiple events**

A component can emit multiple events.

```
const emit = defineEmits<{
    delete: [employeeId: number];
    update: [employee: Employee];
    statusChange: [employeeId: number, isActive: boolean];
}>();
```

You can emit each event:

```
emit("delete", 101);

emit("update", {
    id: 101,
    name: "Rahul",
    department: "IT",
    salary: 50000
});

emit("statusChange", 101, false);
```

TypeScript checks both event names and their payloads.

## **Typed event handlers**

You can also type native DOM events in Vue.

Example: Employee search.

```
<script setup lang="ts">
import { ref } from "vue";

const searchQuery = ref<string>("");

function handleSearch(event: Event): void {
    const target = event.target as HTMLInputElement;

    searchQuery.value = target.value;
}
</script>

<template>
    <input
        :value="searchQuery"
        @input="handleSearch"
        placeholder="Search employee"
    />

    <p>{{ searchQuery }}</p>
</template>
```

Understand these parts:

- `Event` represents the DOM event.
- `event.target` identifies the element that triggered the event.
- `as HTMLInputElement` tells TypeScript to treat the target as an input element.
- `target.value` retrieves the entered text.

This is called type assertion.

The assertion does not convert the element. It tells TypeScript which type you expect. Use it when you know the target is an input.

## **Complete component structure**

Your project could now have this structure:

```
src/
 ├── components/
 │    └── EmployeeCard.vue
 │
 ├── types/
 │    └── employee.ts
 │
 ├── App.vue
 └── main.ts
```

Create `src/types/employee.ts`:

```
export interface Employee {
    id: number;
    name: string;
    department: string;
    salary: number;
}
```

Now import the same interface in both components:

```
import type { Employee } from "../types/employee";
```

Why `import type`?

It imports a TypeScript type rather than a runtime JavaScript value. This keeps your type imports clear.

You can reuse this interface in your forms, employee cards, API services, and Pinia store.

## **Practice tasks**

Use your Employee Management System.

**EmployeeCard.vue**

- Create an `Employee` interface in a separate `employee.ts` file.
- Import the interface using `import type`.
- Receive an employee object using typed `defineProps()`.
- Add an optional `showSalary` prop.
- Set its default value to `true`.
- Display employee name, department, and salary conditionally.

**App.vue**

- Create an employee array using `ref<Employee[]>()`.
- Pass each employee to `EmployeeCard.vue`.
- Listen for a delete event.
- Remove the employee when the child emits its ID.

**Additional practice**

- Add a typed `update` event that sends an updated employee object.
- Add a typed `statusChange` event that sends an employee ID and Boolean status.
- Create a search input and type its native input event handler.

## **Check your understanding**

**1. Which syntax defines TypeScript props in Vue?**

defineProps\<Employee>()

defineProps<{ employee: Employee }>()

defineEmits\<Employee>()



**2. What does \`withDefaults()\` do?**

Sets default values for props

Deletes optional props

Emits component events



**3. How do you declare a typed delete event carrying a number?**

delete: [id: number]

delete: number

delete(number)



**4. Who should normally remove an employee from the shared employee array?**

The child component

The parent component

The browser

# **Exercise answers**

Here are the complete solutions for all tasks, including the parent-child communication and typed events.

## **Create the shared Employee interface**

Create `src/types/employee.ts`.

```
export interface Employee {
    id: number;
    name: string;
    department: string;
    salary: number;
    isActive: boolean;
}
```

We added `isActive` because we'll also implement the status-change event.

Using a shared interface prevents duplication across components.

## **EmployeeCard.vue**

Create `src/components/EmployeeCard.vue`.

```

<script setup lang="ts">
import type { Employee } from "../types/employee";

const props = withDefaults(
    defineProps<{
        employee: Employee;
        showSalary?: boolean;
    }>(),
    {
        showSalary: true
    }
);

const emit = defineEmits<{
    delete: [employeeId: number];
    update: [employee: Employee];
    statusChange: [employeeId: number, isActive: boolean];
}>();

function deleteEmployee(): void {
    emit("delete", props.employee.id);
}

function updateEmployee(): void {
    const updatedEmployee: Employee = {
        ...props.employee,
        salary: props.employee.salary + 5000
    };

    emit("update", updatedEmployee);
}

function toggleStatus(): void {
    emit(
        "statusChange",
        props.employee.id,
        !props.employee.isActive
    );
}
</script>

<template>
    <div class="employee-card">
        <h3>{{ props.employee.name }}</h3>

        <p>Department: {{ props.employee.department }}</p>

        <p v-if="props.showSalary">
            Salary: {{ props.employee.salary }}
        </p>

        <p>
            Status: {{ props.employee.isActive ? "Active" : "Inactive" }}
        </p>

        <button @click="updateEmployee">
            Increase Salary
        </button>

        <button @click="toggleStatus">
            Change Status
        </button>

        <button @click="deleteEmployee">
            Delete Employee
        </button>
    </div>
</template>

<style scoped>
.employee-card {
    padding: 16px;
    margin-bottom: 12px;
    border: 1px solid #ccc;
    border-radius: 8px;
}

button {
    margin-right: 8px;
    margin-top: 8px;
}
</style>

```

### **Understand the important code**

**Default props**

```
const props = withDefaults(
    defineProps<{
        employee: Employee;
        showSalary?: boolean;
    }>(),
    {
        showSalary: true
    }
);
```

- `employee` is required.
- `showSalary` is optional.
- Its default value is `true`.

**Typed events**

```
const emit = defineEmits<{
    delete: [employeeId: number];
    update: [employee: Employee];
    statusChange: [employeeId: number, isActive: boolean];
}>();
```

This defines three events and their expected payloads.

**Update employee**

```
const updatedEmployee: Employee = {
    ...props.employee,
    salary: props.employee.salary + 5000
};
```

The spread operator copies the existing employee properties. We then replace the salary.

The child emits the updated object. It does not directly modify the parent's employee array.

## **App.vue**

Now create the parent component.

```

<script setup lang="ts">
import { ref } from "vue";

import EmployeeCard from "./components/EmployeeCard.vue";
import type { Employee } from "./types/employee";

const employees = ref<Employee[]>([
    {
        id: 1,
        name: "Rahul",
        department: "IT",
        salary: 45000,
        isActive: true
    },
    {
        id: 2,
        name: "Priya",
        department: "HR",
        salary: 40000,
        isActive: true
    },
    {
        id: 3,
        name: "Amit",
        department: "Finance",
        salary: 50000,
        isActive: false
    }
]);

function deleteEmployee(employeeId: number): void {
    employees.value = employees.value.filter(
        employee => employee.id !== employeeId
    );
}

function updateEmployee(updatedEmployee: Employee): void {
    const index = employees.value.findIndex(
        employee => employee.id === updatedEmployee.id
    );

    if (index !== -1) {
        employees.value[index] = updatedEmployee;
    }
}

function changeEmployeeStatus(
    employeeId: number,
    isActive: boolean
): void {
    const employee = employees.value.find(
        employee => employee.id === employeeId
    );

    if (employee) {
        employee.isActive = isActive;
    }
}
</script>

<template>
    <div>
        <h2>Employee Management System</h2>

        <p>Total Employees: {{ employees.length }}</p>

        <EmployeeCard
            v-for="employee in employees"
            :key="employee.id"
            :employee="employee"
            @delete="deleteEmployee"
            @update="updateEmployee"
            @status-change="changeEmployeeStatus"
        />
    </div>
</template>

```

### **Understand the parent event handlers**

**Delete employee**

```
function deleteEmployee(employeeId: number): void {
    employees.value = employees.value.filter(
        employee => employee.id !== employeeId
    );
}
```

This removes the employee whose ID matches the emitted ID.

**Update employee**

```
function updateEmployee(updatedEmployee: Employee): void {
    const index = employees.value.findIndex(
        employee => employee.id === updatedEmployee.id
    );

    if (index !== -1) {
        employees.value[index] = updatedEmployee;
    }
}
```

This finds the employee and replaces the existing object with the updated object.

**Change employee status**

```
function changeEmployeeStatus(
    employeeId: number,
    isActive: boolean
): void {
    const employee = employees.value.find(
        employee => employee.id === employeeId
    );

    if (employee) {
        employee.isActive = isActive;
    }
}
```

This finds the employee and updates the status.

## **Typed search input event**

Create a separate component or add this to your existing dashboard.

```
<script setup lang="ts">
import { ref } from "vue";

const searchQuery = ref<string>("");

function handleSearch(event: Event): void {
    const target = event.target as HTMLInputElement;

    searchQuery.value = target.value;
}
</script>

<template>
    <input
        :value="searchQuery"
        @input="handleSearch"
        placeholder="Search employee"
    />

    <p>Search: {{ searchQuery }}</p>
</template>
```

Remember:

- `Event` describes the event.
- `HTMLInputElement` describes the input element.
- `as HTMLInputElement` is a type assertion.
- `target.value` gives the entered text.

## **Expected application behavior**

**Employee Management System**

Initial employees

3 employees

**Rahul**

Active

IT · ₹45,000

**Priya**

Active

HR · ₹40,000

**Amit**

Inactive

Finance · ₹50,000

**Try the component actions**

These are examples of the events your Vue components implement.

Increase Salary: emits the updated Employee object.

Change Status: emits the employee ID and Boolean status.

Delete Employee: emits the employee ID.

## **Check your project**

Run this command in the VS Code terminal:

```
npm run type-check
```

Then run:

```
npm run dev
```

If TypeScript reports errors, check your import paths, interface properties, event names, and payload types.

# **TypeScript with Vue Forms and User Input**

Today you'll build a typed employee registration form for your Employee Management System.

You'll learn how to handle form data, validate inputs, and submit typed employee objects.

## **What you'll learn**

- Typed form objects using `interface`.
- `reactive()` with TypeScript.
- `ref()` for form errors.
- Typed input events.
- Form validation.
- Optional and nullable properties.
- Typed form submission.
- Parent-child communication through emitted events.

## **Typed form data**

In TypeScript, define the structure of your form data before using it.

Create `src/types/employeeForm.ts`.

```
export interface EmployeeFormData {
    name: string;
    email: string;
    department: string;
    salary: number | null;
}
```

Notice this property:

```
salary: number | null;
```

It means salary accepts either:

- A number, such as `45000`.
- `null`, meaning no salary has been entered.

Why use `null`?

An empty number input often starts without a numeric value. We use `null` to represent the missing value explicitly.

## **Create the EmployeeForm component**

Create `src/components/EmployeeForm.vue`.

```

<script setup lang="ts">
import { reactive, ref } from "vue";
import type { EmployeeFormData } from "../types/employeeForm";

const emit = defineEmits<{
    addEmployee: [employee: EmployeeFormData];
}>();

const form = reactive<EmployeeFormData>({
    name: "",
    email: "",
    department: "",
    salary: null
});

const errors = ref<Record<string, string>>({});

function validateForm(): boolean {
    errors.value = {};

    if (!form.name.trim()) {
        errors.value.name = "Name is required";
    }

    if (!form.email.trim()) {
        errors.value.email = "Email is required";
    } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email)) {
        errors.value.email = "Enter a valid email";
    }

    if (!form.department) {
        errors.value.department = "Select a department";
    }

    if (form.salary === null || form.salary <= 0) {
        errors.value.salary = "Enter a valid salary";
    }

    return Object.keys(errors.value).length === 0;
}

function submitForm(): void {
    if (!validateForm()) {
        return;
    }

    const newEmployee: EmployeeFormData = {
        name: form.name.trim(),
        email: form.email.trim(),
        department: form.department,
        salary: form.salary
    };

    emit("addEmployee", newEmployee);

    resetForm();
}

function resetForm(): void {
    form.name = "";
    form.email = "";
    form.department = "";
    form.salary = null;

    errors.value = {};
}
</script>

<template>
    <form @submit.prevent="submitForm">
        <h2>Add Employee</h2>

        <div>
            <label>Name</label>
            <input
                v-model="form.name"
                type="text"
                placeholder="Enter employee name"
            />
            <p v-if="errors.name">{{ errors.name }}</p>
        </div>

        <div>
            <label>Email</label>
            <input
                v-model="form.email"
                type="email"
                placeholder="Enter email"
            />
            <p v-if="errors.email">{{ errors.email }}</p>
        </div>

        <div>
            <label>Department</label>
            <select v-model="form.department">
                <option value="">Select department</option>
                <option value="IT">IT</option>
                <option value="HR">HR</option>
                <option value="Finance">Finance</option>
            </select>
            <p v-if="errors.department">{{ errors.department }}</p>
        </div>

        <div>
            <label>Salary</label>
            <input
                v-model.number="form.salary"
                type="number"
                placeholder="Enter salary"
            />
            <p v-if="errors.salary">{{ errors.salary }}</p>
        </div>

        <button type="submit">Add Employee</button>
        <button type="button" @click="resetForm">Reset</button>
    </form>
</template>

```

## **Understand the important concepts**

### `reactive()`**&#x20;with an interface**

```
const form = reactive<EmployeeFormData>({
    name: "",
    email: "",
    department: "",
    salary: null
});
```

- `EmployeeFormData` defines the expected properties and types.
- `reactive()` makes the object reactive.
- TypeScript checks the initial values and later assignments.
- Access properties directly using `form.name`, not `form.value.name`.

### **Typing validation errors**

```
const errors = ref<Record<string, string>>({});
```

`Record<string, string>` means an object with string keys and string values.

Example:

```
{
    name: "Name is required",
    email: "Enter a valid email"
}
```

### **Email validation**

```
/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email)
```

This checks for a basic email format.

It is a client-side format check, not proof that the email address exists.

### **Form validation**

```
return Object.keys(errors.value).length === 0;
```

- `Object.keys()` returns the error property names.
- `length` counts them.
- Zero errors means validation passed.

### **Prevent invalid submission**

```
if (!validateForm()) {
    return;
}
```

If validation fails, the function stops before emitting the employee.

### **Reset after submission**

```
form.salary = null;
```

Salary returns to `null`, not `0`, because the user has not entered a salary yet.

## **Connect EmployeeForm to App.vue**

The parent receives the form data and creates a complete employee object.

For this example, use your existing `Employee` interface from `src/types/employee.ts`.

Update `App.vue`:

```

<script setup lang="ts">
import { ref } from "vue";

import EmployeeForm from "./components/EmployeeForm.vue";

import type { Employee } from "./types/employee";
import type { EmployeeFormData } from "./types/employeeForm";

const employees = ref<Employee[]>([]);

let nextId = 1;

function addEmployee(formData: EmployeeFormData): void {
    if (formData.salary === null) {
        return;
    }

    const newEmployee: Employee = {
        id: nextId++,
        name: formData.name,
        email: formData.email,
        department: formData.department,
        salary: formData.salary,
        isActive: true
    };

    employees.value.push(newEmployee);
}
</script>

<template>
    <div>
        <h1>Employee Management System</h1>

        <EmployeeForm @add-employee="addEmployee" />

        <h2>Employee List</h2>

        <p v-if="employees.length === 0">
            No employees added yet.
        </p>

        <div
            v-for="employee in employees"
            :key="employee.id"
        >
            <h3>{{ employee.name }}</h3>
            <p>{{ employee.email }}</p>
            <p>{{ employee.department }}</p>
            <p>Salary: {{ employee.salary }}</p>
        </div>
    </div>
</template>

```

Important: Update your `Employee` interface to include the `email` property.

```
export interface Employee {
    id: number;
    name: string;
    email: string;
    department: string;
    salary: number;
    isActive: boolean;
}
```

The parent owns the employee array. The child only submits form data through an event.

## **Practice tasks**

Try these tasks in your project.

**Add a phone number field**

Add phone to EmployeeFormData and the form. Make it required.

**Add minimum salary validation**

Reject salaries below ₹10,000.

**Prevent duplicate emails**

Check the existing employee array before adding a new employee.

**Add an optional designation**

Use designation?: string in the form interface.

**Improve error typing**

Replace Record\<string, string> with a dedicated EmployeeFormErrors interface.

**Disable submission while invalid**

Add a computed property that checks whether the form has valid required values.

## **Interview questions**

**Why do we use&#x20;**`reactive()`**&#x20;for form objects?**

It makes an object reactive. Vue tracks property changes and updates the template.

**What is the difference between&#x20;**`number | null`**&#x20;and&#x20;**`number | undefined`**?**

- `number | null` explicitly allows a number or `null`.
- `number | undefined` allows a number or `undefined`.

**Why do we validate forms on the frontend?**

To give users immediate feedback and prevent invalid data from being submitted. Backend validation is still required.

**Why should the child emit form data instead of directly updating the parent array?**

It keeps ownership of employee data in the parent and makes the child reusable.

# **Complete exercise answers**

We'll improve the Employee Registration Form with all six tasks.

The final version will include:

- Phone number validation.
- Minimum salary validation of ₹10,000.
- Duplicate email prevention.
- Optional designation.
- A dedicated form errors interface.
- Computed form validity.

## **Update the TypeScript interfaces**

`src/types/employeeForm.ts`

```

export interface EmployeeFormData {
    name: string;
    email: string;
    phone: string;
    department: string;
    salary: number | null;
    designation?: string;
}

export interface EmployeeFormErrors {
    name?: string;
    email?: string;
    phone?: string;
    department?: string;
    salary?: string;
    designation?: string;
}

```

`designation?` means the property is optional.

`EmployeeFormErrors` uses optional properties because an error only exists when validation fails.

Update `src/types/employee.ts` too:

```

export interface Employee {
    id: number;
    name: string;
    email: string;
    phone: string;
    department: string;
    salary: number;
    designation?: string;
    isActive: boolean;
}

```

## **Complete EmployeeForm.vue**

This combines the six exercises.

`src/components/EmployeeForm.vue`

```

<script setup lang="ts">
import { computed, reactive, ref } from "vue";

import type {
    EmployeeFormData,
    EmployeeFormErrors
} from "../types/employeeForm";

const props = defineProps<{
    existingEmails: string[];
}>();

const emit = defineEmits<{
    addEmployee: [employee: EmployeeFormData];
}>();

const form = reactive<EmployeeFormData>({
    name: "",
    email: "",
    phone: "",
    department: "",
    salary: null,
    designation: ""
});

const errors = ref<EmployeeFormErrors>({});

const isDuplicateEmail = computed(() => {
    const enteredEmail = form.email.trim().toLowerCase();

    return props.existingEmails.some(
        email => email.toLowerCase() === enteredEmail
    );
});

const isFormValid = computed(() => {
    return (
        form.name.trim().length > 0 &&
        /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email.trim()) &&
        /^\d{10}$/.test(form.phone) &&
        form.department !== "" &&
        form.salary !== null &&
        form.salary >= 10000 &&
        !isDuplicateEmail.value
    );
});

function validateForm(): boolean {
    errors.value = {};

    if (!form.name.trim()) {
        errors.value.name = "Name is required";
    }

    if (!form.email.trim()) {
        errors.value.email = "Email is required";
    } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email)) {
        errors.value.email = "Enter a valid email";
    } else if (isDuplicateEmail.value) {
        errors.value.email = "This email already exists";
    }

    if (!form.phone.trim()) {
        errors.value.phone = "Phone number is required";
    } else if (!/^\d{10}$/.test(form.phone)) {
        errors.value.phone = "Enter a valid 10-digit phone number";
    }

    if (!form.department) {
        errors.value.department = "Select a department";
    }

    if (form.salary === null || form.salary <= 0) {
        errors.value.salary = "Enter a valid salary";
    } else if (form.salary < 10000) {
        errors.value.salary = "Salary must be at least 10000";
    }

    return Object.keys(errors.value).length === 0;
}

function submitForm(): void {
    if (!validateForm()) {
        return;
    }

    if (form.salary === null) {
        return;
    }

    const newEmployee: EmployeeFormData = {
        name: form.name.trim(),
        email: form.email.trim(),
        phone: form.phone.trim(),
        department: form.department,
        salary: form.salary,
        designation: form.designation?.trim() || undefined
    };

    emit("addEmployee", newEmployee);

    resetForm();
}

function resetForm(): void {
    form.name = "";
    form.email = "";
    form.phone = "";
    form.department = "";
    form.salary = null;
    form.designation = "";

    errors.value = {};
}
</script>

<template>
    <form @submit.prevent="submitForm">
        <h2>Add Employee</h2>

        <div>
            <label>Name</label>
            <input
                v-model.trim="form.name"
                type="text"
                @blur="validateForm"
            />
            <p v-if="errors.name">{{ errors.name }}</p>
        </div>

        <div>
            <label>Email</label>
            <input
                v-model.trim="form.email"
                type="email"
                @blur="validateForm"
            />
            <p v-if="errors.email">{{ errors.email }}</p>
        </div>

        <div>
            <label>Phone</label>
            <input
                v-model.trim="form.phone"
                type="tel"
                maxlength="10"
                @blur="validateForm"
            />
            <p v-if="errors.phone">{{ errors.phone }}</p>
        </div>

        <div>
            <label>Department</label>
            <select
                v-model="form.department"
                @change="validateForm"
            >
                <option value="">Select department</option>
                <option value="IT">IT</option>
                <option value="HR">HR</option>
                <option value="Finance">Finance</option>
            </select>
            <p v-if="errors.department">
                {{ errors.department }}
            </p>
        </div>

        <div>
            <label>Salary</label>
            <input
                v-model.number="form.salary"
                type="number"
                min="10000"
                @blur="validateForm"
            />
            <p v-if="errors.salary">{{ errors.salary }}</p>
        </div>

        <div>
            <label>Designation (Optional)</label>
            <input
                v-model.trim="form.designation"
                type="text"
                placeholder="Enter designation"
            />
        </div>

        <button type="submit" :disabled="!isFormValid">
            Add Employee
        </button>

        <button type="button" @click="resetForm">
            Reset
        </button>
    </form>
</template>

```

### **Understand the key improvements**

**Duplicate email check**

```
const isDuplicateEmail = computed(() => {
    const enteredEmail = form.email.trim().toLowerCase();

    return props.existingEmails.some(
        email => email.toLowerCase() === enteredEmail
    );
});
```

- `some()` checks whether at least one matching email exists.
- `toLowerCase()` makes the comparison case-insensitive.
- `computed()` recalculates when the entered email or existing email list changes.

**Minimum salary validation**

```
if (form.salary < 10000) {
    errors.value.salary = "Salary must be at least 10000";
}
```

This rejects salaries below ₹10,000.

**Optional designation**

```
designation?: string;
```

The user can submit the form without entering a designation.

**Dedicated error interface**

```
const errors = ref<EmployeeFormErrors>({});
```

This gives each error property a defined type. It is safer than allowing any string key.

**Computed form validity**

```
const isFormValid = computed(() => {
    return (
        form.name.trim().length > 0 &&
        form.salary !== null &&
        form.salary >= 10000 &&
        !isDuplicateEmail.value
    );
});
```

The complete version also checks email format, phone number and department.

The submit button remains disabled until the required fields are valid. The blur handlers run validation when the user leaves a field, so error messages appear during form completion.

## **Update App.vue**

The parent passes existing email addresses to the form and receives new employee data.

`src/App.vue`

```

<script setup lang="ts">
import { ref } from "vue";

import EmployeeForm from "./components/EmployeeForm.vue";

import type { Employee } from "./types/employee";
import type { EmployeeFormData } from "./types/employeeForm";

const employees = ref<Employee[]>([
    {
        id: 1,
        name: "Rahul",
        email: "rahul@example.com",
        phone: "9876543210",
        department: "IT",
        salary: 45000,
        designation: "Developer",
        isActive: true
    }
]);

let nextId = 2;

function addEmployee(formData: EmployeeFormData): void {
    if (formData.salary === null) {
        return;
    }

    const duplicate = employees.value.some(
        employee =>
            employee.email.toLowerCase() ===
            formData.email.trim().toLowerCase()
    );

    if (duplicate) {
        return;
    }

    const newEmployee: Employee = {
        id: nextId++,
        name: formData.name,
        email: formData.email,
        phone: formData.phone,
        department: formData.department,
        salary: formData.salary,
        designation: formData.designation,
        isActive: true
    };

    employees.value.push(newEmployee);
}
</script>

<template>
    <div>
        <h1>Employee Management System</h1>

        <EmployeeForm
            :existing-emails="employees.map(employee => employee.email)"
            @add-employee="addEmployee"
        />

        <h2>Employee List</h2>

        <p>Total Employees: {{ employees.length }}</p>

        <div
            v-for="employee in employees"
            :key="employee.id"
        >
            <h3>{{ employee.name }}</h3>
            <p>Email: {{ employee.email }}</p>
            <p>Phone: {{ employee.phone }}</p>
            <p>Department: {{ employee.department }}</p>
            <p>Salary: ₹{{ employee.salary }}</p>
            <p>Designation: {{ employee.designation || "Not provided" }}</p>
        </div>
    </div>
</template>

```

Notice that duplicate checking happens in both components:

- The child checks the email and displays an error.
- The parent checks again before adding the employee.

The parent check protects the employee data even if another component emits an invalid event.

## **Test the completed form**

Try these cases:

| Input               | Expected result |
| ------------------- | --------------- |
| Empty name          | Reject          |
| Invalid email       | Reject          |
| Existing email      | Reject          |
| Phone with 9 digits | Reject          |
| Salary ₹8,000       | Reject          |
| Salary ₹10,000      | Accept          |
| No designation      | Accept          |
| All valid fields    | Add employee    |

Run your project:

```
npm run type-check
npm run dev
```

If your `Employee` interface or imports differ from the examples, update them before running the checks.

# **TypeScript Generics**

Generics are an important TypeScript concept. You'll use them when building reusable functions, API services, composables, and shared components.

Today we'll learn generics from the beginning and apply them to your Employee Management System.

## **What are generics?**

Suppose you have a function that returns the value passed to it.

```
function getValue(value: any): any {
    return value;
}

const employeeName = getValue("Rahul");
const employeeSalary = getValue(45000);
```

This works, but `any` disables TypeScript's type checking.

For example:

```
employeeName.toFixed(2);
```

TypeScript won't catch the mistake because `employeeName` has type `any`.

Generics solve this problem.

A generic allows you to write reusable code while preserving the actual data type.

## **Your first generic function**

```
function getValue<T>(value: T): T {
    return value;
}

const employeeName = getValue<string>("Rahul");
const employeeSalary = getValue<number>(45000);
```

Understand each part:

- `<T>` declares a type parameter.
- `value: T` means the argument uses that type.
- `: T` means the function returns the same type.

Here, `T` is a placeholder for a type.

You can use another name, but `T` is a common convention.

### **How TypeScript understands it**

For this call:

```
getValue<string>("Rahul");
```

TypeScript treats the function as if it were:

```
function getValue(value: string): string {
    return value;
}
```

For this call:

```
getValue<number>(45000);
```

It treats the function as if it were:

```
function getValue(value: number): number {
    return value;
}
```

You don't need to write the type every time. TypeScript often infers it.

```
const employeeName = getValue("Rahul");
const employeeSalary = getValue(45000);
```

## **Generic functions with arrays**

Suppose you want a reusable function that returns the first item from an array.

Without generics:

```
function getFirstItem(items: any[]): any {
    return items[0];
}
```

With generics:

```
function getFirstItem<T>(items: T[]): T {
    return items[0];
}

const firstName = getFirstItem(["Rahul", "Priya"]);
const firstSalary = getFirstItem([45000, 50000]);
```

TypeScript infers:

- `firstName` as `string`.
- `firstSalary` as `number`.

This works with employee objects too.

```
interface Employee {
    id: number;
    name: string;
    salary: number;
}

const employees: Employee[] = [
    { id: 1, name: "Rahul", salary: 45000 },
    { id: 2, name: "Priya", salary: 50000 }
];

const firstEmployee = getFirstItem(employees);
```

`firstEmployee` has the type `Employee`.

One detail: the function's return type is `T`, but an empty array has no first item. We'll improve this later by returning `T | undefined`.

## **Generic functions with multiple types**

You can define more than one type parameter.

```
function combineValues<T, U>(
    first: T,
    second: U
): [T, U] {
    return [first, second];
}

const result = combineValues("Rahul", 45000);
```

Here:

- `T` represents the first argument's type.
- `U` represents the second argument's type.
- `[T, U]` represents a tuple containing both values.

The inferred result is:

```
[string, number]
```

## **Generic interfaces**

Generics also work with interfaces.

Suppose your application receives different kinds of API responses.

One API returns employees. Another returns departments.

Instead of creating separate response interfaces, create one reusable generic interface.

```
interface ApiResponse<T> {
    data: T;
    message: string;
    success: boolean;
}
```

Use it with employee data:

```
interface Employee {
    id: number;
    name: string;
}

const employeeResponse: ApiResponse<Employee> = {
    data: {
        id: 1,
        name: "Rahul"
    },
    message: "Employee fetched successfully",
    success: true
};
```

Use it with an employee array:

```
const employeesResponse: ApiResponse<Employee[]> = {
    data: [
        { id: 1, name: "Rahul" },
        { id: 2, name: "Priya" }
    ],
    message: "Employees fetched successfully",
    success: true
};
```

The same interface works with both.

## **Generic constraints using extends**

Sometimes you want a generic function to accept only certain types.

Consider this function:

```
function getId<T>(item: T): number {
    return item.id;
}
```

TypeScript reports an error.

Why?

Because `T` might be a string, number, or another object. TypeScript doesn't know whether `id` exists.

Use a constraint:

```
function getId<T extends { id: number }>(item: T): number {
    return item.id;
}
```

Now TypeScript requires the supplied type to contain a numeric `id`.

Example:

```
const employee = {
    id: 1,
    name: "Rahul",
    salary: 45000
};

const department = {
    id: 10,
    name: "IT"
};

getId(employee);
getId(department);
```

Both work because both objects have a numeric `id`.

This doesn't work:

```
getId("Rahul");
```

A string does not satisfy the constraint.

## **Generic types in API services**

Let's create a reusable API response type for your project.

Create `src/types/api.ts`.

```
export interface ApiResponse<T> {
    data: T;
    message: string;
    success: boolean;
}
```

Now create `src/services/employeeService.ts`.

```
import type { Employee } from "../types/employee";
import type { ApiResponse } from "../types/api";

async function getEmployees(): Promise<ApiResponse<Employee[]>> {
    const response = await fetch("/api/employees");

    if (!response.ok) {
        throw new Error("Failed to fetch employees");
    }

    const result: ApiResponse<Employee[]> = await response.json();

    return result;
}

export { getEmployees };
```

Understand the return type:

```
Promise<ApiResponse<Employee[]>>
```

- `Promise` means the function returns an asynchronous result.
- `ApiResponse<Employee[]>` means the response contains an employee array.
- The generic interface keeps the response structure reusable.

Important: TypeScript's type annotation does not validate the actual JSON returned by the server. Use runtime validation when API data is untrusted.

## **Generics in Vue composables**

You already learned composables in the earlier lessons.

Now we'll make a reusable composable that works with different data types.

Create `src/composables/useList.ts`.

```
import { ref } from "vue";

export function useList<T>() {
    const items = ref<T[]>([]);

    function addItem(item: T): void {
        items.value.push(item);
    }

    function removeItem(predicate: (item: T) => boolean): void {
        items.value = items.value.filter(
            item => !predicate(item)
        );
    }

    return {
        items,
        addItem,
        removeItem
    };
}
```

Use it with employees:

```
import { useList } from "../composables/useList";
import type { Employee } from "../types/employee";

const employeeList = useList<Employee>();

employeeList.addItem({
    id: 1,
    name: "Rahul",
    email: "rahul@example.com",
    phone: "9876543210",
    department: "IT",
    salary: 45000,
    isActive: true
});
```

Use the same composable with departments:

```
interface Department {
    id: number;
    name: string;
}

const departmentList = useList<Department>();

departmentList.addItem({
    id: 1,
    name: "IT"
});
```

One composable supports both data types.

## **Common mistakes**

| Mistake                                 | Correct approach                |
| --------------------------------------- | ------------------------------- |
| Using `any` everywhere                  | Use generics when types vary    |
| Forgetting `<T>`                        | Declare the type parameter      |
| Accessing unknown properties            | Add a constraint with `extends` |
| Assuming empty arrays have a first item | Return `T \\| undefined`        |
| Assuming API JSON is validated          | Perform runtime validation      |

## **Practice tasks**

Try these six exercises in your project.

**Create a generic identity function**

Write identity\<T>(value: T): T. Test it with a string, number, and Employee object.

**Create a generic array function**

Write getLastItem\<T>(items: T[]): T | undefined.

**Create a generic pair function**

Accept two different types and return them as a tuple.

**Create a generic interface**

Build ApiResult\<T> with data, success, and message properties. Test it with Employee and Employee[].

**Create a generic ID function**

Write getEmployeeId\<T extends { id: number }>(item: T): number.

**Improve useList**

Add an updateItem function that accepts an ID and an updated object. Keep it generic using T extends { id: number }.

## **Interview questions**

**What are generics in TypeScript?**

Generics allow reusable functions, interfaces, and classes to work with different data types while preserving type safety.

**What is the difference between&#x20;**`any`**&#x20;and&#x20;**`T`**?**

- `any` disables type checking.
- `T` represents a type determined when the generic is used. TypeScript checks operations against that type.

**What does&#x20;**`T extends { id: number }`**&#x20;mean?**

It restricts `T` to types containing a numeric `id` property.

**Why use generic API response interfaces?**

They let you reuse the same response structure for employees, departments, users, and other data.

**Where are generics useful in Vue projects?**

- API service functions.
- Reusable composables.
- Shared components.
- Data stores.
- Utility functions.

# **Complete exercise answers**

We'll solve all six exercises and then combine them into reusable TypeScript utilities.

## **Generic identity function**

Create `src/utils/genericUtils.ts`.

```
export function identity<T>(value: T): T {
    return value;
}

const employeeName = identity<string>("Rahul");

const employeeSalary = identity<number>(45000);

const isActive = identity<boolean>(true);
```

You can also let TypeScript infer the type:

```
const name = identity("Rahul");
const salary = identity(45000);
```

Explanation:

- `<T>` declares a generic type.
- `value: T` accepts a value of that type.
- `: T` returns the same type.
- TypeScript preserves the original type.

## **Generic array function**

Create a function that returns the last item in an array.

```
export function getLastItem<T>(items: T[]): T | undefined {
    return items[items.length - 1];
}
```

Test it:

```
const lastName = getLastItem(["Rahul", "Priya", "Amit"]);

const lastSalary = getLastItem([30000, 40000, 50000]);

const lastEmployee = getLastItem([
    { id: 1, name: "Rahul" },
    { id: 2, name: "Priya" }
]);
```

Explanation:

- `T[]` means an array containing values of type `T`.
- `T | undefined` means the function returns an item or `undefined`.
- An empty array has no last item, so `undefined` is possible.

## **Generic pair function**

Accept two different types and return them as a tuple.

```
export function createPair<T, U>(first: T, second: U): [T, U] {
    return [first, second];
}
```

Test it:

```
const employeePair = createPair("Rahul", 45000);

const departmentPair = createPair(101, "IT");

const result = createPair(true, { id: 1, name: "Priya" });
```

In the first example, TypeScript infers:

```
[string, number]
```

`T` represents the first value's type. `U` represents the second value's type.

## **Generic interface**

Create a reusable interface.

```
export interface ApiResult<T> {
    data: T;
    success: boolean;
    message: string;
}
```

Use it with a single employee:

```
interface Employee {
    id: number;
    name: string;
    salary: number;
}

const employeeResult: ApiResult<Employee> = {
    data: {
        id: 1,
        name: "Rahul",
        salary: 45000
    },
    success: true,
    message: "Employee fetched successfully"
};
```

Use it with an employee array:

```
const employeesResult: ApiResult<Employee[]> = {
    data: [
        { id: 1, name: "Rahul", salary: 45000 },
        { id: 2, name: "Priya", salary: 50000 }
    ],
    success: true,
    message: "Employees fetched successfully"
};
```

The same interface supports different response data types.

## **Generic ID function with constraints**

```
export function getEmployeeId<T extends { id: number }>(
    item: T
): number {
    return item.id;
}
```

Test it:

```
const employee = {
    id: 1,
    name: "Rahul",
    salary: 45000
};

const department = {
    id: 10,
    name: "IT"
};

console.log(getEmployeeId(employee));
console.log(getEmployeeId(department));
```

Both work because both objects contain a numeric `id`.

This fails:

```
getEmployeeId("Rahul");
```

A string does not have a numeric `id`.

The important concept is:

```
T extends { id: number }
```

It restricts the generic type to objects containing a numeric `id` property.

## **Improve the useList composable**

Now we'll build a reusable composable with add, remove, and update operations.

Create `src/composables/useList.ts`.

```

import { ref } from "vue";

export function useList<T extends { id: number }>() {
    const items = ref<T[]>([]);

    function addItem(item: T): void {
        items.value.push(item);
    }

    function removeItem(id: number): void {
        items.value = items.value.filter(
            item => item.id !== id
        );
    }

    function updateItem(id: number, updatedItem: T): void {
        const index = items.value.findIndex(
            item => item.id === id
        );

        if (index !== -1) {
            items.value[index] = updatedItem;
        }
    }

    return {
        items,
        addItem,
        removeItem,
        updateItem
    };
}

```

### **Understand the update function**

```
function updateItem(id: number, updatedItem: T): void {
    const index = items.value.findIndex(
        item => item.id === id
    );

    if (index !== -1) {
        items.value[index] = updatedItem;
    }
}
```

- `findIndex()` searches for the matching employee.
- It returns the array index if found.
- It returns `-1` if no matching employee exists.
- We replace the employee only when a match exists.

### **Use the composable with Employee**

```
import { useList } from "./composables/useList";
import type { Employee } from "./types/employee";

const employeeList = useList<Employee>();

employeeList.addItem({
    id: 1,
    name: "Rahul",
    email: "rahul@example.com",
    phone: "9876543210",
    department: "IT",
    salary: 45000,
    isActive: true
});

employeeList.updateItem(1, {
    id: 1,
    name: "Rahul",
    email: "rahul@example.com",
    phone: "9876543210",
    department: "IT",
    salary: 50000,
    isActive: true
});

employeeList.removeItem(1);
```

The composable also works with departments.

```
interface Department {
    id: number;
    name: string;
}

const departmentList = useList<Department>();

departmentList.addItem({
    id: 1,
    name: "IT"
});
```

One important limitation: this `updateItem()` replaces the complete object. It does not perform a partial update.

## **Combined generic utilities**

Here is the combined version of the first five exercises.

Create `src/utils/genericUtils.ts`.

```

export function identity<T>(value: T): T {
    return value;
}

export function getLastItem<T>(
    items: T[]
): T | undefined {
    return items[items.length - 1];
}

export function createPair<T, U>(
    first: T,
    second: U
): [T, U] {
    return [first, second];
}

export interface ApiResult<T> {
    data: T;
    success: boolean;
    message: string;
}

export function getEmployeeId<T extends { id: number }>(
    item: T
): number {
    return item.id;
}

```

Your project now has:

```
src/
├── composables/
│   └── useList.ts
├── types/
│   ├── employee.ts
│   ├── employeeForm.ts
│   └── api.ts
└── utils/
    └── genericUtils.ts
```

## **Interview revision**

| Question                   | Answer                                     |
| -------------------------- | ------------------------------------------ |
| What is `T`?               | A generic type parameter.                  |
| What is `T[]`?             | An array of type T.                        |
| What is `T \\| undefined`? | Either T or undefined.                     |
| What is `<T, U>`?          | Two generic type parameters.               |
| What does `extends` do?    | Restricts the types accepted by a generic. |
| Why use generics?          | Reusable code with type safety.            |

# **TypeScript Utility Types**

Utility types are built-in TypeScript tools. They help you create new types from existing types without rewriting the same properties.

You'll use them in real projects for:

- Updating employee details.
- Creating read-only data.
- Selecting specific employee properties.
- Removing unnecessary properties.
- Managing API responses.
- Handling different employee statuses.

We'll learn each utility type with examples.

For example, consider an employee:

```
interface Employee {
    id: number;
    name: string;
    email: string;
    department: string;
    salary: number;
    isActive: boolean;
}
```

Whenever you create an employee object, TypeScript expects all six properties.

```
const employee: Employee = {
    id: 101,
    name: "Rahul",
    email: "rahul@example.com",
    department: "IT",
    salary: 45000,
    isActive: true
};
```

But real applications have different requirements.

- When adding an employee, you might not have an ID yet.
- When updating an employee, you might change only the salary.
- When displaying an employee card, you might need only the name and department.
- When displaying employee details, you might want to prevent accidental changes.
- When managing department statistics, you might need an object with specific keys.

Should you create a separate interface for every situation?

You could, but it creates unnecessary repeated code.

TypeScript provides built-in types called Utility Types. They help you transform existing types into new types.

For example:

```
type EmployeeUpdate = Partial<Employee>;
```

Instead of manually writing another interface with six optional properties, `Partial` transforms the existing `Employee` type.

The original interface remains unchanged.

## **Understanding the eight Utility Types**

We'll study these individually.

| Utility type    | Main purpose               |
| --------------- | -------------------------- |
| `Partial<T>`    | Makes properties optional  |
| `Required<T>`   | Makes properties mandatory |
| `Readonly<T>`   | Makes properties readonly  |
| `Pick<T, K>`    | Selects properties         |
| `Omit<T, K>`    | Removes properties         |
| `Record<K, T>`  | Creates an object type     |
| `Exclude<T, U>` | Removes union members      |
| `Extract<T, U>` | Keeps union members        |

### 1. `Partial<T>`

Makes all properties in `T` optional (`?`). This is ideal for update functions (like `PATCH` API requests) where you only pass the fields that changed.

```typescript
// Syntax
type EmployeeUpdate = Partial<Employee>;

// Equivalent to:
// {
//     id?: number;
//     name?: string;
//     email?: string;
//     department?: string;
//     salary?: number;
//     isActive?: boolean;
// }

function updateEmployee(id: number, updates: Partial<Employee>) {
    console.log(`Updating employee ${id} with:`, updates);
}

// Valid: Only passing the fields we want to change
updateEmployee(101, { salary: 52000, department: "Engineering" });

```

### 2. `Required<T>`

The exact opposite of `Partial<T>`. It converts all optional properties in `T` into mandatory ones.

```typescript
interface EmployeeDraft {
    id?: number;
    name?: string;
    email?: string;
}

// Syntax: Forces every property to be present before saving to the database
type CompleteEmployeeDraft = Required<EmployeeDraft>;

const readyToSave: CompleteEmployeeDraft = {
    id: 102,
    name: "Priya",
    email: "priya@example.com" // Omitting any field here causes a TypeScript error
};

```

### 3. `Readonly<T>`

Prevents properties from being reassigned after the object is created. Useful for displaying sensitive employee records or passing state in UI components where mutations should be blocked.

```typescript
// Syntax
type LockedEmployee = Readonly<Employee>;

const archivedEmployee: LockedEmployee = {
    id: 101,
    name: "Rahul",
    email: "rahul@example.com",
    department: "IT",
    salary: 45000,
    isActive: false
};

// Error: Cannot assign to 'salary' because it is a read-only property.
// archivedEmployee.salary = 60000;

```

### 4. `Pick<T, K>`

Constructs a new type by selecting a specific set of properties (`K`) from `T`. Use this when building lightweight UI views, such as a directory card.

```typescript
// Syntax: Pick<Type, "prop1" | "prop2">
type EmployeeCard = Pick<Employee, "id" | "name" | "department">;

const cardData: EmployeeCard = {
    id: 101,
    name: "Rahul",
    department: "IT"
};

```

### 5. `Omit<T, K>`

Constructs a new type by taking all properties from `T` and removing the specified keys (`K`). Commonly used when creating a new record before the backend generates an `id`, or when stripping sensitive fields like `salary`.

```typescript
// Syntax: Omit<Type, "propToRemove1" | "propToRemove2">
type NewEmployeeInput = Omit<Employee, "id">;
type PublicEmployeeProfile = Omit<Employee, "salary" | "email">;

const newHire: NewEmployeeInput = {
    name: "Ananya",
    email: "ananya@example.com",
    department: "HR",
    salary: 40000,
    isActive: true
};

```

### 6. `Record<K, T>`

Creates an object type whose property keys are `K` and whose property values are `T`. Great for dictionaries, lookup maps, and department summaries.

```typescript
type Department = "IT" | "HR" | "Finance";

// Syntax: Record<KeyType, ValueType>
type DepartmentHeadcount = Record<Department, number>;

const headcount: DepartmentHeadcount = {
    IT: 24,
    HR: 5,
    Finance: 8
};

```

### 7. `Exclude<T, U>`

Works on **union types** (not object interfaces). It removes any member from union `T` that is assignable to `U`.

```typescript
type EmployeeRole = "Admin" | "Manager" | "Developer" | "Intern";

// Syntax: Exclude<UnionType, ExcludedMembers>
type FullTimeRole = Exclude<EmployeeRole, "Intern">; 
// Result: "Admin" | "Manager" | "Developer"

const role: FullTimeRole = "Developer"; // Valid
// const invalidRole: FullTimeRole = "Intern"; // Error

```

### 8. `Extract<T, U>`

Also works on **union types**. It keeps only the members in `T` that are also present in `U` (finding the overlap between two unions).

```typescript
type AllStatuses = "Active" | "OnLeave" | "Terminated" | "Suspended";
type PayrollEligibleStatuses = "Active" | "OnLeave" | "Retired";

// Syntax: Extract<UnionType, OverlappingMembers>
type PaidStatus = Extract<AllStatuses, PayrollEligibleStatuses>;
// Result: "Active" | "OnLeave"

const currentStatus: PaidStatus = "OnLeave"; // Valid

```


## **Connecting Everything: Employee Management System**

In a production app, you often combine utility types to model your service layer cleanly:

```typescript
// 1. Payload sent when registering a new employee (no ID yet)
export type CreateEmployeeDTO = Omit<Employee, "id">;

// 2. Payload sent when editing an employee (any field optional, except ID cannot be changed)
export type UpdateEmployeeDTO = Partial<Omit<Employee, "id">>;

// 3. Immutable response returned to the frontend UI
export type EmployeeResponse = Readonly<Employee>;

function saveEmployee(data: CreateEmployeeDTO): EmployeeResponse {
    return {
        id: Math.floor(Math.random() * 1000),
        ...data
    };
}

```

## **Common Interview Questions**

1. **What is the difference between `Pick`/`Omit` and `Extract`/`Exclude`?**
`Pick` and `Omit` operate on **object property keys** (interfaces/types). `Extract` and `Exclude` operate on **union members** (e.g., `"a" | "b" | "c"`).
2. **Does `Readonly<T>` make nested objects immutable?**
No. `Readonly<T>` is **shallow**. If `Employee` had a nested `address: { city: string }` property, `employee.address.city = "Mumbai"` would still be allowed unless you write a custom recursive `DeepReadonly<T>` type.
3. **How does `Partial<T>` work under the hood?**
It uses a **mapped type** that iterates over every key in `T` using `keyof T` and adds the `?` modifier:
```typescript
type MyPartial<T> = {
    [P in keyof T]?: T[P];
};
```

## **Exercises**

Try solving these four tasks using the `Employee` interface before checking the solutions below:

1. Create a type `EmployeeContact` that contains **only** `name` and `email`.
2. Create a type `SafeEmployee` that removes `salary` and makes all remaining fields **read-only**.
3. Given `type AccessLevel = "read" | "write" | "delete" | "admin"`, create a type `StandardAccess` that removes `"delete"` and `"admin"`.
4. Create a dictionary type `EmployeeDirectory` that maps an employee's numeric `id` (`number`) to an `Employee` object.


### **Solutions**

```typescript
// 1. Pick specific fields
type EmployeeContact = Pick<Employee, "name" | "email">;

// 2. Combine Readonly and Omit
type SafeEmployee = Readonly<Omit<Employee, "salary">>;

// 3. Exclude union members
type AccessLevel = "read" | "write" | "delete" | "admin";
type StandardAccess = Exclude<AccessLevel, "delete" | "admin">;

// 4. Record mapping number keys to Employee values
type EmployeeDirectory = Record<number, Employee>;
```

# **Practical exercises and solutions for TypeScript Utility Types**

We'll now apply all eight utility types in your Employee Management System.

You have already studied the definitions. This section focuses on writing code, choosing the correct utility type, understanding errors, and solving interview-style problems.

We'll work through each problem with:

- The requirement.
- How to identify the correct utility type.
- The complete solution.
- Why the solution works.
- Common mistakes.
- An interview connection.

## **Foundation: Employee type**

We'll use this interface throughout the exercises.

```
interface Employee {
    id: number;
    name: string;
    email: string;
    department: string;
    salary: number;
    isActive: boolean;
}
```

Example employee:

```
const employee: Employee = {
    id: 101,
    name: "Rahul",
    email: "rahul@example.com",
    department: "IT",
    salary: 45000,
    isActive: true
};
```

Keep this type in mind. Every exercise changes how we use this employee data.

## **Exercise: Update only selected employee properties**

Requirement:

Your Employee Management System has an Edit Employee feature.

When a user edits an employee, they might change only the salary. They should not have to send every employee property.

For example:

```
{
    salary: 50000
}
```

Or:

```
{
    name: "Rahul Kumar",
    salary: 50000
}
```

Which utility type should you use?

Think about the requirement:

- All original properties must remain available.
- Every property must become optional.
- The user should send only the properties they want to update.

The correct choice is `Partial<T>`.

### **Complete solution**

```
type EmployeeUpdate = Partial<Employee>;

function updateEmployee(
    id: number,
    updates: EmployeeUpdate
): void {
    console.log("Updating employee:", id);
    console.log("Changes:", updates);
}
```

Call the function:

```
updateEmployee(101, {
    salary: 50000
});

updateEmployee(101, {
    name: "Rahul Kumar",
    department: "Finance"
});
```

Both calls are valid.

This is invalid:

```
updateEmployee(101, {
    age: 30
});
```

Why? Because `age` does not exist in the original `Employee` interface.

### **How this works in a real Vue project**

Imagine your component receives an employee ID and the edited fields.

```
function saveEmployeeChanges(
    id: number,
    updates: Partial<Employee>
): void {
    const employeeIndex = employees.value.findIndex(
        employee => employee.id === id
    );

    if (employeeIndex === -1) {
        return;
    }

    Object.assign(
        employees.value[employeeIndex],
        updates
    );
}
```

Here:

- `findIndex()` finds the employee.
- `Partial<Employee>` allows incomplete updates.
- `Object.assign()` applies the changed properties.
- The original employee properties remain unless overwritten.

This example assumes `employees` is a Vue `ref<Employee[]>`.

Important: This is a local state update. In a real application, you would usually send the update to your API first and handle loading and error states.

## **Exercise: Make every employee form field mandatory**

Requirement:

Your employee registration form allows users to enter their name and email first. Department and salary are optional while they are filling in the form.

Before submitting the form, your application must ensure every field has a value.

Which utility type should you use?

The correct choice is `Required<T>`.

### **Complete solution**

```
interface EmployeeForm {
    name: string;
    email: string;
    department?: string;
    salary?: number;
}

type CompleteEmployeeForm = Required<EmployeeForm>;

function submitEmployee(
    employee: CompleteEmployeeForm
): void {
    console.log("Employee submitted:", employee);
}
```

Valid:

```
submitEmployee({
    name: "Priya",
    email: "priya@example.com",
    department: "HR",
    salary: 40000
});
```

Invalid:

```
submitEmployee({
    name: "Priya",
    email: "priya@example.com"
});
```

TypeScript reports that `department` and `salary` are missing.

### **Vue form example**

```
import { reactive } from "vue";

interface EmployeeForm {
    name: string;
    email: string;
    department?: string;
    salary?: number;
}

type CompleteEmployeeForm = Required<EmployeeForm>;

const form = reactive<EmployeeForm>({
    name: "",
    email: "",
    department: "",
    salary: undefined
});

function submitForm(): void {
    if (
        !form.name ||
        !form.email ||
        !form.department ||
        form.salary === undefined
    ) {
        console.log("Please complete all fields");
        return;
    }

    const completeData: CompleteEmployeeForm = {
        name: form.name,
        email: form.email,
        department: form.department,
        salary: form.salary
    };

    console.log(completeData);
}
```

Why do we check `salary === undefined` instead of `!form.salary`?

Because zero is a valid number in JavaScript, and `!0` evaluates to `true`. Checking for `undefined` avoids treating zero as a missing value.

Also remember: `Required<T>` changes the TypeScript type. It does not validate user input automatically. Your application still needs runtime validation.

### **Common mistake**

This does not work as an automatic conversion:

```
const completeData: Required<EmployeeForm> = form;
```

The compiler still sees optional properties in `form`. You must validate and construct data whose type satisfies the required properties.

### **Interview question**

Does `Required<T>` fill missing properties with default values?

Answer: No. It changes optional properties into required properties at compile time. You must supply the actual values yourself.

## **Exercise: Prevent accidental changes to employee data**

Requirement:

Your employee details component displays information received from the parent component.

The component should read employee information but must not change the employee's ID, name, salary, or department.

Which utility type should you use?

The correct choice is `Readonly<T>`.

### **Complete solution**

```
function displayEmployee(
    employee: Readonly<Employee>
): void {
    console.log("Name:", employee.name);
    console.log("Department:", employee.department);
    console.log("Salary:", employee.salary);
}
```

This is allowed:

```
displayEmployee(employee);
```

This is not allowed:

```
function changeEmployee(
    employee: Readonly<Employee>
): void {
    employee.salary = 60000;
}
```

TypeScript reports an error because `salary` is readonly.

### **Vue component example**

Suppose you create an employee details component.

```
<script setup lang="ts">
interface Employee {
    id: number;
    name: string;
    department: string;
    salary: number;
}

const props = defineProps<{
    employee: Readonly<Employee>;
}>();
</script>

<template>
    <h2>{{ props.employee.name }}</h2>
    <p>{{ props.employee.department }}</p>
    <p>{{ props.employee.salary }}</p>
</template>
```

The component reads employee details. It does not directly assign new values to those properties.

If the user wants to change the salary, the child should emit an event to the parent. The parent owns the employee data and performs the update.

### **Important difference**

`Readonly<T>` is a TypeScript restriction. It does not make the JavaScript object permanently immutable at runtime.

It is also shallow.

```
interface EmployeeWithAddress {
    id: number;
    address: {
        city: string;
    };
}

const data: Readonly<EmployeeWithAddress> = {
    id: 101,
    address: {
        city: "Hyderabad"
    }
};
```

This is invalid:

```
data.id = 102;
```

But this is allowed:

```
data.address.city = "Mumbai";
```

The nested `city` property is not automatically readonly.

### **Interview question**

Why should a Vue child component avoid modifying props?

Answer: Vue follows one-way data flow. The parent owns the data. The child should request changes through emitted events instead of directly modifying props.

## **Exercise: Display only selected employee details**

Requirement:

Your application has a dashboard card. It needs only the employee's ID, name, and department.

It does not need the email, salary, or active status.

Which utility type should you use?

The correct choice is `Pick<T, K>`.

### **Complete solution**

```
type EmployeeCard = Pick<
    Employee,
    "id" | "name" | "department"
>;
```

Use the new type:

```
const card: EmployeeCard = {
    id: 101,
    name: "Rahul",
    department: "IT"
};
```

This is invalid:

```
const card: EmployeeCard = {
    id: 101,
    name: "Rahul",
    department: "IT",
    salary: 45000
};
```

Why? The object literal contains a property that is not part of the selected type.

### **Vue component example**

```
<script setup lang="ts">
interface Employee {
    id: number;
    name: string;
    email: string;
    department: string;
    salary: number;
    isActive: boolean;
}

type EmployeeCard = Pick<
    Employee,
    "id" | "name" | "department"
>;

defineProps<{
    employee: EmployeeCard;
}>();
</script>

<template>
    <div>
        <h3>{{ employee.name }}</h3>
        <p>Employee ID: {{ employee.id }}</p>
        <p>Department: {{ employee.department }}</p>
    </div>
</template>
```

The component receives only the fields it needs.

### **Another workplace example**

A table might need only employee names and email addresses.

```
type EmployeeContact = Pick<
    Employee,
    "name" | "email"
>;
```

A salary report might need employee IDs and salaries.

```
type EmployeeSalary = Pick<
    Employee,
    "id" | "salary"
>;
```

### **Interview question**

Can `Pick<T, K>` select a property that does not exist in `T`?

Answer: No. The selected keys must belong to the original type.

## **Exercise: Create an employee type without the ID**

Requirement:

When adding an employee, the user should enter the name, email, department, salary, and active status.

The backend generates the employee ID.

You need a type for the form submission that excludes `id`.

Which utility type should you use?

The correct choice is `Omit<T, K>`.

### **Complete solution**

```
type NewEmployee = Omit<Employee, "id">;
```

Now create an employee:

```
const newEmployee: NewEmployee = {
    name: "Ananya",
    email: "ananya@example.com",
    department: "Finance",
    salary: 50000,
    isActive: true
};
```

Notice that you do not provide `id`.

### **Practical function**

```
function createEmployee(
    employeeData: NewEmployee
): Employee {
    return {
        id: Date.now(),
        ...employeeData
    };
}

const createdEmployee = createEmployee({
    name: "Ananya",
    email: "ananya@example.com",
    department: "Finance",
    salary: 50000,
    isActive: true
});

console.log(createdEmployee);
```

The function:

- Accepts employee data without an ID.
- Generates an ID.
- Combines the ID with the submitted data.
- Returns a complete `Employee`.

### **Exclude multiple properties**

Suppose your employee object also contains internal fields.

```
interface Employee {
    id: number;
    name: string;
    email: string;
    department: string;
    salary: number;
    isActive: boolean;
    internalNotes: string;
}
```

You want a public employee profile without salary or internal notes.

```
type PublicEmployee = Omit<
    Employee,
    "salary" | "internalNotes"
>;
```

Result:

```
type PublicEmployee = {
    id: number;
    name: string;
    email: string;
    department: string;
    isActive: boolean;
};
```

Important: `Omit` changes the type. It does not remove those properties from an existing JavaScript object. If you send data to an API, explicitly construct or filter the payload.

### **Interview question**

You need a create type without `id` and an update type where every property is optional except `id`. How would you write them?

Answer:

```
type EmployeeCreate = Omit<Employee, "id">;

type EmployeeUpdate = Partial<
    Omit<Employee, "id">
>;
```

The update type allows partial changes but does not allow changing the ID.

## **Exercise: Create a department statistics object**

Requirement:

Your dashboard displays the number of employees in each department.

Your departments are:

- IT
- HR
- Finance

Every department must have a numeric employee count.

Which utility type should you use?

The correct choice is `Record<K, T>`.

### **Complete solution**

```
type Department = "IT" | "HR" | "Finance";

type DepartmentCounts = Record<Department, number>;

const departmentCounts: DepartmentCounts = {
    IT: 15,
    HR: 8,
    Finance: 6
};
```

Here:

- `Department` defines the permitted keys.
- `number` defines the value type.
- `Record` creates the object structure.

This is invalid:

```
const departmentCounts: DepartmentCounts = {
    IT: 15,
    HR: 8
};
```

Finance is missing.

This is also invalid:

```
const departmentCounts: DepartmentCounts = {
    IT: 15,
    HR: "eight",
    Finance: 6
};
```

HR must have a number.

### **Calculate the counts from employee data**

```
const employees: Employee[] = [
    {
        id: 1,
        name: "Rahul",
        email: "rahul@example.com",
        department: "IT",
        salary: 45000,
        isActive: true
    },
    {
        id: 2,
        name: "Priya",
        email: "priya@example.com",
        department: "HR",
        salary: 40000,
        isActive: true
    },
    {
        id: 3,
        name: "Arjun",
        email: "arjun@example.com",
        department: "IT",
        salary: 50000,
        isActive: false
    }
];

type Department = "IT" | "HR" | "Finance";

const departmentCounts: Record<Department, number> = {
    IT: 0,
    HR: 0,
    Finance: 0
};

employees.forEach((employee) => {
    if (employee.department in departmentCounts) {
        departmentCounts[
            employee.department as Department
        ]++;
    }
});

console.log(departmentCounts);
```

Expected result:

```
{
    IT: 2,
    HR: 1,
    Finance: 0
}
```

The example uses a type assertion because `Employee.department` is currently a general `string`. In a stronger production model, define department as the `Department` union directly. Then the assertion is unnecessary.

### **Another example: Status messages**

```
type EmployeeStatus =
    "active" | "inactive" | "on-leave";

const statusMessages: Record<EmployeeStatus, string> = {
    active: "Currently working",
    inactive: "Not currently working",
    "on-leave": "On leave"
};
```

This is useful when you want a mapping for every permitted status.

### **Interview question**

What is the difference between `Record<string, number>` and `Record<Department, number>`?

Answer:

- `Record<string, number>` allows string keys with numeric values.
- `Record<Department, number>` restricts keys to the department union and requires every department key.

## **Exercise: Remove a status from the allowed values**

Requirement:

Your employee status type contains three values:

```
type EmployeeStatus =
    "active" | "inactive" | "on-leave";
```

Your employee search filter should allow only active and inactive.

You need to remove `"on-leave"` from the union.

Which utility type should you use?

The correct choice is `Exclude<T, U>`.

### **Complete solution**

```
type EditableStatus = Exclude<
    EmployeeStatus,
    "on-leave"
>;
```

Result:

```
type EditableStatus = "active" | "inactive";
```

Valid:

```
const status1: EditableStatus = "active";
const status2: EditableStatus = "inactive";
```

Invalid:

```
const status3: EditableStatus = "on-leave";
```

### **Exclude multiple values**

```
type EmployeeStatus =
    "active" | "inactive" | "on-leave" | "resigned";

type CurrentEmployees = Exclude<
    EmployeeStatus,
    "resigned" | "on-leave"
>;
```

Result:

```
type CurrentEmployees = "active" | "inactive";
```

### **Important: Exclude is not for object properties**

This is not how you remove an object property:

```
type EmployeeWithoutSalary = Exclude<
    Employee,
    "salary"
>;
```

`Exclude` operates on union members. `Employee` is an object type, not a union of its property names.

To remove a property, use:

```
type EmployeeWithoutSalary = Omit<
    Employee,
    "salary"
>;
```

### **Interview question**

You have `"admin" | "manager" | "employee"`. You want to remove `"admin"`. Which utility type do you use?

Answer:

```
type NonAdminRole = Exclude<
    "admin" | "manager" | "employee",
    "admin"
>;
```

Result: `"manager" | "employee"`.

## **Exercise: Keep only specific status values**

Requirement:

Your application has several employee statuses:

```
type EmployeeStatus =
    "active" | "inactive" | "on-leave" | "resigned";
```

A component displays only employees who are active or on leave.

You need to keep those two values and remove the others.

Which utility type should you use?

The correct choice is `Extract<T, U>`.

### **Complete solution**

```
type DisplayedStatus = Extract<
    EmployeeStatus,
    "active" | "on-leave"
>;
```

Result:

```
type DisplayedStatus = "active" | "on-leave";
```

Valid:

```
const status1: DisplayedStatus = "active";
const status2: DisplayedStatus = "on-leave";
```

Invalid:

```
const status3: DisplayedStatus = "resigned";
```

### **Another example**

Suppose you have:

```
type Value = string | number | boolean | null;
```

You want only numbers.

```
type NumberValue = Extract<Value, number>;
```

Result:

```
type NumberValue = number;
```

You want strings and numbers:

```
type TextOrNumber = Extract<
    Value,
    string | number
>;
```

Result:

```
type TextOrNumber = string | number;
```

### **Interview question**

You have:

```
type Role = "admin" | "manager" | "employee";
```

You want only `"manager"` and `"employee"`.

Answer:

```
type StaffRole = Extract<
    Role,
    "manager" | "employee"
>;
```

## **Combining utility types in real projects**

In professional TypeScript projects, you will often combine utility types rather than use only one.

Let's look at common Employee Management System requirements.

### **Employee creation**

The backend generates the ID. The user provides all other details.

```
type EmployeeCreate = Omit<Employee, "id">;
```

### **Employee update**

The user changes any number of fields, but cannot change the ID.

```
type EmployeeUpdate = Partial<
    Omit<Employee, "id">
>;
```

### **Employee summary**

The dashboard needs only the ID, name, and department.

```
type EmployeeSummary = Pick<
    Employee,
    "id" | "name" | "department"
>;
```

### **Read-only employee details**

A component needs to display employee information without assigning new values to its properties.

```
type EmployeeDetails = Readonly<Employee>;
```

### **Complete employee configuration**

Suppose some configuration fields are optional initially, but all must be present when the configuration is finalized.

```
interface EmployeeConfiguration {
    department?: string;
    currency?: string;
    notifications?: boolean;
}

type CompleteConfiguration =
    Required<EmployeeConfiguration>;
```

### **Department mapping**

Every department needs a numeric employee count.

```
type Department =
    "IT" | "HR" | "Finance";

type DepartmentCounts =
    Record<Department, number>;
```

### **Restrict employee statuses**

```
type EmployeeStatus =
    "active" | "inactive" | "on-leave" | "resigned";

type EditableStatus = Exclude<
    EmployeeStatus,
    "resigned"
>;

type CurrentEmployeeStatus = Extract<
    EmployeeStatus,
    "active" | "on-leave"
>;
```

## **Important interview traps**

These differences often appear in TypeScript interviews.

| Requirement                               | Correct utility |
| ----------------------------------------- | --------------- |
| Make every property optional              | `Partial<T>`    |
| Make every property required              | `Required<T>`   |
| Prevent property reassignment             | `Readonly<T>`   |
| Keep selected object properties           | `Pick<T, K>`    |
| Remove selected object properties         | `Omit<T, K>`    |
| Create an object from keys and value type | `Record<K, T>`  |
| Remove union members                      | `Exclude<T, U>` |
| Keep union members                        | `Extract<T, U>` |

### **Trap:&#x20;**`Partial`**&#x20;versus&#x20;**`Required`

```
type A = Partial<Employee>;
type B = Required<Employee>;
```

A allows incomplete objects. B requires every property.

### **Trap:&#x20;**`Pick`**&#x20;versus&#x20;**`Extract`

```
type A = Pick<Employee, "name" | "email">;

type B = Extract<
    "active" | "inactive" | "resigned",
    "active" | "inactive"
>;
```

`Pick` selects object properties. `Extract` selects union members.

### **Trap:&#x20;**`Omit`**&#x20;versus&#x20;**`Exclude`

```
type A = Omit<Employee, "salary">;

type B = Exclude<
    "active" | "inactive" | "resigned",
    "resigned"
>;
```

`Omit` removes an object property. `Exclude` removes a union member.

### **Trap:&#x20;**`Readonly`**&#x20;versus&#x20;**`const`

```
const employee = {
    name: "Rahul",
    salary: 45000
};

employee.salary = 50000;
```

This is allowed. `const` prevents reassignment of the variable, not modification of its object properties.

Compare:

```
const employee: Readonly<Employee> = {
    id: 101,
    name: "Rahul",
    email: "rahul@example.com",
    department: "IT",
    salary: 45000,
    isActive: true
};

employee.salary = 50000;
```

This is rejected by TypeScript because the property is readonly.

## **How to recognize the correct utility type in coding problems**

Don't memorize only the names. Identify what the problem asks you to change.

**Ask yourself these questions in order.**

**Does the problem ask you to make all fields optional?**

Partial

**Does it ask you to make all fields mandatory?**

Required

**Does it ask you to prevent property reassignment?**

Readonly

**Does it ask you to keep only certain object properties?**

Pick

**Does it ask you to remove certain object properties?**

Omit

**Does it ask you to create an object with specified keys and value types?**

Record

**Does it ask you to remove values from a union?**

Exclude

**Does it ask you to keep certain values from a union?**

Extract

## **Day 28: Final coding assessment**

**Question 1. An employee update API accepts only the properties the user changes. The ID must not be changed.**

Partial\<Employee>

Omit\<Employee, 'id'>

Partial\<Omit\<Employee, 'id'>>

Readonly\<Employee>

**Question 2. A dashboard card displays only employee name and salary.**

Omit\<Employee, 'id'>

Pick\<Employee, 'name' | 'salary'>

Extract\<Employee, 'name' | 'salary'>

Record\<Employee, string>

**Question 3. An employee registration form has optional fields, but the final submission requires every field.**

Partial\<EmployeeForm>

Readonly\<EmployeeForm>

Required\<EmployeeForm>

Exclude\<EmployeeForm, 'department'>

**Question 4. A department configuration must contain IT, HR, and Finance keys, each with a number.**

Record\<Department, number>

Pick\<Department, number>

Partial\<Department>

Extract\<Department, number>

**Question 5. Remove 'resigned' from the union 'active' | 'inactive' | 'resigned'.**

Extract

Omit

Pick

Exclude

**Question 6. Keep only 'active' and 'inactive' from a status union.**

Required

Extract

Readonly

Record

**Question 7. A function receives employee data but must not reassign its top-level properties.**

Partial\<Employee>

Readonly\<Employee>

Omit\<Employee, 'id'>

Record\<string, Employee>

# **Complete answers and explanations**

## **Answer 1: Employee update API**

Question: An employee update API accepts only the properties the user changes. The ID must not be changed.

Correct answer: C

```
type EmployeeUpdate = Partial<
    Omit<Employee, "id">
>;
```

Explanation:

- `Omit<Employee, "id">` removes the ID property.
- `Partial<...>` makes all remaining properties optional.

Usage:

```
const update1: EmployeeUpdate = {
    salary: 55000
};

const update2: EmployeeUpdate = {
    name: "Rahul Kumar",
    department: "Finance"
};
```

Both are valid.

Invalid:

```
const update3: EmployeeUpdate = {
    id: 102
};
```

The ID is not allowed.

Interview point: This combination is useful for PATCH API requests, where the client sends only the fields being changed.

## **Answer 2: Dashboard employee card**

Question: A dashboard card displays only employee name and salary.

Correct answer: B

```
type EmployeeCard = Pick<
    Employee,
    "name" | "salary"
>;
```

Explanation:

`Pick` selects only the requested properties from an existing type.

Usage:

```
const card: EmployeeCard = {
    name: "Priya",
    salary: 50000
};
```

You don't need to provide ID, email, department, or active status.

Interview point: Use `Pick` when a component needs only a subset of an existing object's properties.

## **Answer 3: Mandatory employee form fields**

Question: An employee registration form has optional fields, but the final submission requires every field.

Correct answer: C

```
interface EmployeeForm {
    name: string;
    email: string;
    department?: string;
    salary?: number;
}

type CompleteEmployeeForm = Required<EmployeeForm>;
```

Equivalent result:

```
type CompleteEmployeeForm = {
    name: string;
    email: string;
    department: string;
    salary: number;
};
```

Valid:

```
const form: CompleteEmployeeForm = {
    name: "Ananya",
    email: "ananya@example.com",
    department: "IT",
    salary: 45000
};
```

Invalid:

```
const form: CompleteEmployeeForm = {
    name: "Ananya",
    email: "ananya@example.com"
};
```

The department and salary are missing.

Interview point: `Required<T>` changes optional properties into mandatory properties. It does not automatically fill missing values.

## **Answer 4: Department configuration**

Question: A department configuration must contain IT, HR, and Finance keys, each with a number.

Correct answer: A

```
type Department = "IT" | "HR" | "Finance";

type DepartmentCounts = Record<Department, number>;
```

Usage:

```
const counts: DepartmentCounts = {
    IT: 15,
    HR: 8,
    Finance: 6
};
```

Invalid:

```
const counts: DepartmentCounts = {
    IT: 15,
    HR: 8
};
```

Finance is missing.

Explanation:

`Record<K, T>` creates an object type.

- `K` represents the allowed keys.
- `T` represents the value type.

Interview point: `Record` is useful for lookup objects, status mappings, and dashboard statistics.

## **Answer 5: Remove resigned status**

Question: Remove `"resigned"` from the union `"active" | "inactive" | "resigned"`.

Correct answer: D

```
type EmployeeStatus =
    "active" | "inactive" | "resigned";

type CurrentStatus = Exclude<
    EmployeeStatus,
    "resigned"
>;
```

Result:

```
type CurrentStatus = "active" | "inactive";
```

Valid:

```
const status1: CurrentStatus = "active";
const status2: CurrentStatus = "inactive";
```

Invalid:

```
const status3: CurrentStatus = "resigned";
```

Explanation:

`Exclude<T, U>` removes matching members from a union.

Interview point: Use `Exclude` when you want to eliminate particular values from an existing union type.

## **Answer 6: Keep active and inactive statuses**

Question: Keep only `"active"` and `"inactive"` from a status union.

Correct answer: B

```
type EmployeeStatus =
    "active" | "inactive" | "on-leave" | "resigned";

type CurrentStatus = Extract<
    EmployeeStatus,
    "active" | "inactive"
>;
```

Result:

```
type CurrentStatus = "active" | "inactive";
```

Valid:

```
const status1: CurrentStatus = "active";
const status2: CurrentStatus = "inactive";
```

Invalid:

```
const status3: CurrentStatus = "on-leave";
```

Explanation:

`Extract<T, U>` keeps matching members from a union.

Interview point: `Extract` is the opposite of `Exclude`.

## **Answer 7: Prevent property reassignment**

Question: A function receives employee data but must not reassign its top-level properties.

Correct answer: B

```
function displayEmployee(
    employee: Readonly<Employee>
): void {
    console.log(employee.name);
    console.log(employee.salary);
}
```

Allowed:

```
displayEmployee(employee);
```

Not allowed:

```
function updateSalary(
    employee: Readonly<Employee>
): void {
    employee.salary = 60000;
}
```

TypeScript reports an error because `salary` is readonly.

Explanation:

`Readonly<Employee>` prevents property reassignment through that type.

It does not recursively protect nested objects, and it does not freeze the object at runtime.

Interview point: `const` and `Readonly<T>` are different. `const` prevents reassignment of a variable. `Readonly<T>` prevents reassignment of its properties through the readonly type.

## **Final answer key**

| Question | Answer | Utility type       |
| -------- | ------ | ------------------ |
| 1        | C      | `Partial` + `Omit` |
| 2        | B      | `Pick`             |
| 3        | C      | `Required`         |
| 4        | A      | `Record`           |
| 5        | D      | `Exclude`          |
| 6        | B      | `Extract`          |
| 7        | B      | `Readonly`         |

## **Additional coding practice with solutions**

These are important variations you should also know.

### **Create an employee without ID**

```
type EmployeeCreate = Omit<Employee, "id">;
```

### **Update an employee without changing ID**

```
type EmployeeUpdate = Partial<
    Omit<Employee, "id">
>;
```

### **Create a read-only employee summary**

```
type EmployeeSummary = Readonly<
    Pick<Employee, "id" | "name" | "department">
>;
```

### **Make an employee form fully mandatory**

```
type CompleteEmployee = Required<Employee>;
```

### **Create department salary mappings**

```
type DepartmentSalary = Record<
    "IT" | "HR" | "Finance",
    number
>;

const salaries: DepartmentSalary = {
    IT: 60000,
    HR: 40000,
    Finance: 50000
};
```

### **Exclude inactive employees from a status union**

```
type Status =
    "active" | "inactive" | "on-leave";

type AllowedStatus = Exclude<Status, "inactive">;
```

Result: `"active" | "on-leave"`.

### **Extract only numeric types**

```
type Data = string | number | boolean | null;

type NumericData = Extract<Data, number>;
```

Result: `number`.

One important distinction:

- `Pick` and `Omit` work with object properties.
- `Extract` and `Exclude` work with union members.

This distinction is especially useful in TypeScript coding interviews.
