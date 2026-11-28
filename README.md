# Software Design: Questions and Answers

**University:** Mawlana Bhashani Science and Technology University
**Department:** Information and Communication Technology (ICT)
**Program:** 3rd Year 1st Semester B.Sc. (Engg.) Assessment - 2026
**Course:** Software Engineering and Project Management (ICT-3107)
**Topic:** Software Design | **Marks:** 40 | **Time:** 1 Hour

**Student:** Md Jahidul Islam
**ID:** IT24018
**GitHub:** [mohammadjahidulislam](https://github.com/mohammadjahidulislam)

---

## Table of Contents

1. [Question 1: Brief answers](#question-1-brief-answers)
2. [Question 2: Coupling vs Cohesion, Abstraction and Encapsulation](#question-2)
3. [Question 3: MVC](#question-3-mvc)
4. [Question 4: Modularity and Cohesion](#question-4)
5. [Question 5: Online Shopping System](#question-5-online-shopping-system)

---

## Question 1: Brief answers

**a) Define software design. [2]**
Software design is the process of converting software requirements into a blueprint for construction. It defines the architecture, modules, interfaces, data structures, and algorithms of the system before coding begins.

**b) What is modularity in software design? [2]**
Modularity is the division of a large software system into smaller, independent modules. Each module performs a specific function and can be developed, tested, and maintained separately.

**c) Define coupling. [2]**
Coupling is the degree of interdependence between different modules. Low coupling is desirable because a change in one module has little effect on the others.

**d) Define cohesion. [2]**
Cohesion is the degree to which the elements within a module are related and work together for one well-defined purpose. High cohesion is desirable.

**e) What is a software design pattern? [2]**
A software design pattern is a reusable, proven solution to a commonly occurring problem in software design. Examples: Singleton, Factory, Observer, MVC.

---

## Question 2

### a) Differentiate between coupling and cohesion in software design. [5]

| Basis | Coupling | Cohesion |
|---|---|---|
| Definition | Interdependence **between** modules | Relatedness of elements **within** a module |
| Focus | Inter-module relationship | Intra-module strength |
| Desirable level | Low (loose) | High (strong) |
| Effect | High coupling spreads changes and makes reuse hard | High cohesion makes a module easy to understand, test, and reuse |
| Types | Content, common, control, stamp, data | Coincidental, logical, procedural, communicational, sequential, functional |
| Example | One class directly changes another class's variables | A `Calculator` class with only math operations |

A good design aims for **low coupling and high cohesion**.

### b) Explain abstraction and encapsulation with suitable examples. [5]

**Abstraction** shows only the essential features and hides unnecessary implementation details. It focuses on *what* an object does, not *how*.

*Example:* An ATM user selects "Withdraw" and enters an amount, without seeing how the bank verifies the account or updates the balance. In Java, `abstract class Shape { abstract double area(); }` declares what is needed, while `Circle` and `Rectangle` provide the details.

**Encapsulation** binds data and the methods that operate on it into a single unit (a class) and restricts direct access using access modifiers. It focuses on *protecting* data.

*Example:*

```java
class Account {
    private double balance;

    public void deposit(double amt) {
        if (amt > 0) balance += amt;
    }

    public double getBalance() { return balance; }
}
```

Here `balance` cannot be changed directly, only through validated methods.

---

## Question 3: MVC

**What is the Model-View-Controller (MVC) architectural pattern? Explain the responsibilities of the Model, View, and Controller. [5]**

MVC is an architectural pattern that divides an application into three interconnected components: Model, View, and Controller. It separates business logic from the user interface, making the system easier to develop, test, and maintain.

- **Model:** Manages the data, business logic, and rules. It communicates with the database and notifies the View when data changes. It has no knowledge of the UI.
- **View:** Responsible for presentation. It displays the Model's data to the user and contains no business logic. (e.g., JSP/HTML page, JavaFX screen)
- **Controller:** Acts as the intermediary. It receives user input, processes it, calls the Model to update or fetch data, and selects the View to show the result. (e.g., a Servlet)

**Flow:** User → Controller → Model → Controller → View → User

**Advantages:** Separation of concerns, parallel development, easy maintenance, and multiple views for the same model.

---

## Question 4

### a) How modularity improves the maintainability of a Student Management System. [5]

The system is divided into three independent modules: Student Registration, Attendance Management, and Result Processing. Modularity improves maintainability because:

1. **Easy modification:** A change in result calculation affects only the Result module.
2. **Localized errors:** A bug stays inside one module, so it is easier to find and fix.
3. **Independent testing:** Each module can be unit-tested separately.
4. **Parallel development:** Team members can work on different modules at the same time.
5. **Reusability:** Student data from the Registration module can be reused by the other modules.
6. **Easy extension:** A new module (e.g., Fee Management) can be added without rewriting existing ones.

### b) Redesigning a class with unrelated tasks to improve its cohesion. [5]

A class that performs several unrelated tasks has **low (coincidental) cohesion**. For example, a `Utility` class that handles file I/O, sends emails, calculates salary, and validates input.

**Redesign:**

1. Identify all the responsibilities of the class.
2. Apply the **Single Responsibility Principle**: each class should have only one reason to change.
3. Split it into focused classes:
   - `FileHandler`: reads and writes files
   - `EmailService`: sends emails
   - `SalaryCalculator`: computes salary
   - `InputValidator`: validates data
4. Move related methods and data into the proper class.
5. Connect the classes through well-defined interfaces to keep coupling low.

**Result:** High (functional) cohesion. The classes become easier to understand, test, reuse, and maintain.

---

## Question 5: Online Shopping System

**Identify three essential software modules and briefly describe the responsibility of each module. [5]**

1. **User Management Module:** Handles customer registration, login/authentication, profile management, and password recovery. It maintains user accounts and roles (customer/admin).
2. **Product Catalog Module:** Manages product information such as name, description, price, category, and stock. It supports browsing, searching, and filtering, and lets the admin add, update, or delete products.
3. **Order and Payment Module:** Manages the shopping cart, checkout, and order placement. It processes payments, generates invoices, updates stock, and tracks order status (placed, shipped, delivered).

---

*Prepared by Md Jahidul Islam (IT24018), ICT, Mawlana Bhashani Science and Technology University.*
