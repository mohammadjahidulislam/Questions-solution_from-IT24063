<div align="center">

# 🎓 Software Design

### Questions & Answers

**Software Engineering and Project Management (ICT-3107)**

![University](https://img.shields.io/badge/MBSTU-ICT-0A66C2?style=for-the-badge)
![Course](https://img.shields.io/badge/Course-ICT--3107-6F42C1?style=for-the-badge)
![Marks](https://img.shields.io/badge/Marks-40-2EA44F?style=for-the-badge)
![Time](https://img.shields.io/badge/Time-1%20Hour-F59E0B?style=for-the-badge)

*Mawlana Bhashani Science and Technology University*
*3rd Year 1st Semester B.Sc. (Engg.) Assessment - 2026*

</div>

---

## 👤 Student Information

| | |
|---|---|
| **Name** | Md Jahidul Islam |
| **Student ID** | IT24018 |
| **Department** | Information and Communication Technology (ICT) |
| **University** | Mawlana Bhashani Science and Technology University |
| **GitHub** | [@mohammadjahidulislam](https://github.com/mohammadjahidulislam) |

---

UML Diagram Website Link :https://mohammadjahidulislam.github.io/Software-Modelling-Studio/

## 📑 Table of Contents

| # | Topic | Marks |
|:-:|---|:-:|
| 1 | [Brief Answers](#-question-1-brief-answers) | 10 |
| 2 | [Coupling vs Cohesion, Abstraction & Encapsulation](#-question-2) | 10 |
| 3 | [MVC Architectural Pattern](#-question-3-mvc-architectural-pattern) | 5 |
| 4 | [Modularity & Cohesion](#-question-4) | 10 |
| 5 | [Online Shopping System Modules](#-question-5-online-shopping-system) | 5 |
| | **Total** | **40** |

---

## 📝 Question 1: Brief Answers

> **Answer the following questions briefly.** `[2 × 5 = 10]`

**a) Define software design.** `[2]`

Software design is the process of converting software requirements into a blueprint for construction. It defines the architecture, modules, interfaces, data structures, and algorithms of the system before coding begins.

**b) What is modularity in software design?** `[2]`

Modularity is the division of a large software system into smaller, independent modules. Each module performs a specific function and can be developed, tested, and maintained separately.

**c) Define coupling.** `[2]`

Coupling is the degree of interdependence between different modules. Low coupling is desirable because a change in one module has little effect on the others.

**d) Define cohesion.** `[2]`

Cohesion is the degree to which the elements within a module are related and work together for one well-defined purpose. High cohesion is desirable.

**e) What is a software design pattern?** `[2]`

A software design pattern is a reusable, proven solution to a commonly occurring problem in software design. Examples: Singleton, Factory, Observer, MVC.

---

## 🔍 Question 2

### a) Differentiate between coupling and cohesion in software design. `[5]`

| Basis | 🔗 Coupling | 🧩 Cohesion |
|---|---|---|
| **Definition** | Interdependence **between** modules | Relatedness of elements **within** a module |
| **Focus** | Inter-module relationship | Intra-module strength |
| **Desirable level** | ✅ Low (loose) | ✅ High (strong) |
| **Effect** | High coupling spreads changes and makes reuse hard | High cohesion makes a module easy to understand, test, and reuse |
| **Types** | Content, common, control, stamp, data | Coincidental, logical, procedural, communicational, sequential, functional |
| **Example** | One class directly changes another class's variables | A `Calculator` class with only math operations |

> 💡 A good design aims for **low coupling and high cohesion**.

### b) Explain abstraction and encapsulation with suitable examples. `[5]`

#### 🎭 Abstraction

Shows only the essential features and hides unnecessary implementation details. It focuses on *what* an object does, not *how*.

**Example:** An ATM user selects "Withdraw" and enters an amount, without seeing how the bank verifies the account or updates the balance. In Java, `abstract class Shape { abstract double area(); }` declares what is needed, while `Circle` and `Rectangle` provide the details.

#### 🔒 Encapsulation

Binds data and the methods that operate on it into a single unit (a class) and restricts direct access using access modifiers. It focuses on *protecting* data.

**Example:**

```java
class Account {
    private double balance;                 // hidden data

    public void deposit(double amt) {       // controlled access
        if (amt > 0) balance += amt;
    }

    public double getBalance() { return balance; }
}
```

Here `balance` cannot be changed directly, only through validated methods.

| | Abstraction | Encapsulation |
|---|---|---|
| **Works at** | Design level | Implementation level |
| **Purpose** | Hide complexity | Protect data |
| **Achieved by** | Abstract classes, interfaces | Private fields, getters/setters |

---

## 🏛️ Question 3: MVC Architectural Pattern

> **What is the Model-View-Controller (MVC) architectural pattern? Explain the responsibilities of the Model, View, and Controller.** `[5]`

MVC is an architectural pattern that divides an application into three interconnected components: **Model**, **View**, and **Controller**. It separates business logic from the user interface, making the system easier to develop, test, and maintain.

```mermaid
flowchart LR
    U([👤 User]) -->|input| C[🎮 Controller]
    C -->|update / fetch data| M[(🗄️ Model)]
    M -->|data| C
    C -->|select view| V[🖥️ View]
    V -->|output| U
```

| Component | Responsibility | Example |
|---|---|---|
| 🗄️ **Model** | Manages data, business logic, and rules. Communicates with the database and notifies the View when data changes. Has no knowledge of the UI. | `Student` class, database operations |
| 🖥️ **View** | Responsible for presentation. Displays the Model's data to the user and contains no business logic. | JSP/HTML page, JavaFX screen |
| 🎮 **Controller** | Intermediary. Receives user input, processes it, calls the Model to update or fetch data, and selects the View to show the result. | Servlet handling a form |

**Flow:** `User → Controller → Model → Controller → View → User`

**✅ Advantages:** Separation of concerns, parallel development, easy maintenance, and multiple views for the same model.

---

## 🧱 Question 4

### a) Modularity in a Student Management System `[5]`

> A Student Management System has separate modules for student registration, attendance management, and result processing. Explain how modularity improves the maintainability of this system.

```mermaid
flowchart TB
    S[🎓 Student Management System]
    S --> R[📋 Student Registration]
    S --> A[🗓️ Attendance Management]
    S --> P[📊 Result Processing]
```

Modularity improves maintainability because:

1. **Easy modification:** A change in result calculation affects only the Result module.
2. **Localized errors:** A bug stays inside one module, so it is easier to find and fix.
3. **Independent testing:** Each module can be unit-tested separately.
4. **Parallel development:** Team members can work on different modules at the same time.
5. **Reusability:** Student data from the Registration module can be reused by the other modules.
6. **Easy extension:** A new module (e.g., Fee Management) can be added without rewriting existing ones.

### b) Redesigning a class to improve cohesion `[5]`

> A software class performs several unrelated tasks. Explain how you would redesign it to improve its cohesion.

A class that performs several unrelated tasks has **low (coincidental) cohesion**. For example, a `Utility` class that handles file I/O, sends emails, calculates salary, and validates input.

**Redesign steps:**

1. Identify all the responsibilities of the class.
2. Apply the **Single Responsibility Principle**: each class should have only one reason to change.
3. Split it into focused classes.
4. Move related methods and data into the proper class.
5. Connect the classes through well-defined interfaces to keep coupling low.

```mermaid
flowchart LR
    U[❌ Utility<br/>low cohesion] ==> F[FileHandler]
    U ==> E[EmailService]
    U ==> S[SalaryCalculator]
    U ==> I[InputValidator]
```

| New class | Single responsibility |
|---|---|
| `FileHandler` | Reads and writes files |
| `EmailService` | Sends emails |
| `SalaryCalculator` | Computes salary |
| `InputValidator` | Validates data |

**✅ Result:** High (functional) cohesion. The classes become easier to understand, test, reuse, and maintain.

---

## 🛒 Question 5: Online Shopping System

> **Identify three essential software modules and briefly describe the responsibility of each module.** `[5]`

| # | Module | Responsibility |
|:-:|---|---|
| 1 | 👤 **User Management** | Customer registration, login/authentication, profile management, password recovery. Maintains user accounts and roles (customer/admin). |
| 2 | 📦 **Product Catalog** | Manages product information (name, description, price, category, stock). Supports browsing, searching, and filtering; admin can add, update, or delete products. |
| 3 | 💳 **Order & Payment** | Manages the shopping cart, checkout, and order placement. Processes payments, generates invoices, updates stock, and tracks order status (placed, shipped, delivered). |

---

<div align="center">

Made with ☕ by **Md Jahidul Islam** (IT24018)
Dept. of ICT, Mawlana Bhashani Science and Technology University

</div>
